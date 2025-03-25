## kafka 롤백과 스프링 트랜잭션의 관계
```
@Transactional
    @KafkaListener(topics = "hub-create", groupId = "my-group1")
    public void consumeHubCreateMessage(HubCreateMessage hubCreateMessage) {
        try {
            log.info("허브간 거리 데이터 생성하는 리스너 :: KafkaConsumerService :: consumeHubCreateMessage :: {}", hubCreateMessage);
            routeService.addHubDistances(hubCreateMessage);
            kafkaProducerService.sendSuccessMessage(hubCreateMessage);
        } catch (Exception e) {
            log.info("허브간 거리 데이터 생성하는 리스너 에외 발생 :: KafkaConsumerService :: consumeHubCreateMessage", e);
            kafkaProducerService.sendFailureMessage(hubCreateMessage);
        }
    }
```

`문제상황`: Kafka Consumer 서비스 메서드에 @Transactional을 적용하고, 내부에서 호출하는 routeService.addHubDistances(hubCreateMessage)에도 @Transactional이 적용된 상태였다.
해당 메서드에서 예외가 발생하면 consumeHubCreateMessage 메서드에서 try-catch로 예외를 잡아 FailureMessage를 전송하도록 구성했지만, 실제로는 hub-create 메시지를 계속 재처리하며 FailureMessage도 반복 전송되는 무한 루프가 발생했다.


`해결방안`: Kafka의 롤백 및 재시도 동작을 의도대로 컨트롤하기 위해 다음과 같은 조치를 취했다:
	•	@KafkaListener가 선언된 consumeHubCreateMessage 메서드에서 @Transactional을 제거했다.
→ Kafka 메시지 소비 자체가 트랜잭션 경계로 묶이지 않게 되어, 내부 메서드에서 발생한 예외가 Kafka 레벨에서의 롤백으로 이어지지 않도록 조정.

이로 인해 Kafka의 자동 재시도 루프를 피할 수 있었고, 메시지 실패에 대한 처리는 catch 블록에서 실패 메시지를 보내는 방식으로 정상 작동하게 되었다.

`정리`: Kafka Consumer에서 예외를 직접 처리하고 싶을 때는 @Transactional을 남용하지 말 것.
내부 트랜잭션에서 예외가 발생해 롤백 마킹되면, try-catch로 잡아도 Kafka가 메시지를 재처리하므로 무한 루프가 발생할 수 있음. Kafka 리스너 자체는 트랜잭션 경계로 두지 않는 것이 안전한 경우가 많다.