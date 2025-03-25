## Kafka 사용에 따른 스프링 이벤트 발행 사용
```
// 새 허브 저장
Hub savedHub = hubRepository.save(...);

// 카프카 메시지 전송
eventPublisher.publishEvent(
    new HubCreateMessage(
        savedHub.getId(),
        userContext.getUser().getSlackId(),
        userContext.getUser().getUserId(),
        userContext.getUser().getRole()
    )
);
```

`문제상황`: 허브 생성 시, 카카오 API를 호출하여 해당 허브와 기존 허브들 간의 거리 정보를 저장하는 로직이 필요했다.
이때 외부 API 호출로 인해 사용자 응답 지연이 예상되어, 해당 로직을 Kafka를 활용한 비동기 방식으로 처리하고자 했다.

우선 허브 엔티티를 save 한 뒤, Kafka로 메시지를 전송하여 Consumer 측에서 해당 허브의 ID를 이용해 DB에서 데이터를 조회하고 카카오 API를 호출하도록 구성하였다.
처음에는 save() 이후 메시지를 발행했기 때문에 허브 데이터가 DB에 저장되어 있을 것으로 기대했다. 하지만, Spring의 트랜잭션은 커밋이 완료되기 전까지는 다른 스레드에서 해당 데이터를 조회할 수 없다.
Kafka Producer가 별도 스레드에서 동작하면서, 메인 트랜잭션이 커밋되기 전에 Consumer 쪽 처리가 먼저 시작되어 허브가 아직 DB에 반영되지 않은 상태에서 조회를 시도한 것이 문제였다.

`해결방안`: Spring의 @TransactionalEventListener를 사용하여 트랜잭션 커밋 이후에 Kafka 메시지를 발행하도록 구조를 변경했다.
```
@Component
public class HubCreateEventHandler {

    private final KafkaProducerService kafkaProducerService;

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleHubCreatedEvent(HubCreateMessage hubCreateMessage) {
        log.info("트랜잭션 커밋 후 Kafka 메시지 전송 :: hubId={}, slackId={}", hubCreateMessage.getHubId(), hubCreateMessage.getSlackId());
        kafkaProducerService.createHub(hubCreateMessage);
    }
}
```
이렇게 변경함으로써, 실제 허브 저장 트랜잭션이 커밋된 이후에 Kafka 메시지가 발행되어 Consumer 측에서는 DB에 정상적으로 저장된 데이터를 조회할 수 있게 되어 문제를 해결할 수 있었다.
