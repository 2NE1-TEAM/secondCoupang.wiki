## Redis cachemanager 사용

`문제상황`: Redis 캐시를 도입하여 자주 요청되는 데이터를 캐싱하고 응답 속도를 개선하고자 했다.
허브 생성 후, 허브 단건 조회 API가 자주 호출되므로 허브 생성 직후 해당 데이터를 캐시에 등록하고 싶었다.

그러나 허브 생성 API의 응답(HubCreateResponseDto)과 허브 단건 조회 시 사용하는 응답(HubFindResponseDto)이 달라 스프링 캐시 어노테이션(@CachePut, @Cacheable)만으로는 동일한 캐시에 데이터를 주입할 수 없는 상황이었다.

```
// 허브 생성 시 단건 조회 허브에 저장을 위해 단건 조회 시 사용하는 DTO 생성 후 cacheManager 활용.
        HubFindResponseDto hubDto = new HubFindResponseDto(
                savedHub.getId(),
                savedHub.getHubName(),
                savedHub.getAddress(),
                savedHub.getLocation(),
                savedHub.getTelephone(),
                savedHub.getCreatedBy()
        );

        Objects.requireNonNull(cacheManager.getCache("hubFindOne")).put(savedHub.getId(), hubDto);
        return new HubCreateResponseDto(savedHub.getId());

```
`해결방안`: 스프링에서 제공하는 CacheManager를 이용해, 허브 생성 후 직접 단건 조회용 DTO를 생성하여 캐시에 수동으로 등록하는 방식으로 해결했다. 
