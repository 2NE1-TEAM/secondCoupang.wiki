## 카카오 API를 이용해서 실시간 거리 계산
```
public RouteDTO getDirections(double originLng, double originLat, double destinationLng, double destinationLat) {
        log.info("카카오 거리 찾기 API 호출 전 :: originLng = {}, originLat = {}, destinationLng = {}, destinationLat = {}", originLng, originLat, destinationLng, destinationLat);

        // yml에서 가져온 URL 사용
        String url = String.format(
                "%s?origin=%f,%f&destination=%f,%f",
                kakaoApiUrl, originLng, originLat, destinationLng, destinationLat
        );

        HttpHeaders headers = new HttpHeaders();
        headers.set("Authorization", "KakaoAK " + kakaoApiKey);

        HttpEntity<String> entity = new HttpEntity<>(headers);
        log.info("카카오 Request URL: {}", url);

        try {
            ResponseEntity<RouteDTO> response = restTemplate.exchange(url, HttpMethod.GET, entity, RouteDTO.class);
            return response.getBody();
        } catch (HttpClientErrorException | HttpServerErrorException e) {
            log.warn("카카오 API 호출 실패 - 상태 코드: {}, 응답 바디: {}", e.getStatusCode(), e.getResponseBodyAsString());
            throw new RuntimeException();
        } catch (Exception e) {
            log.error("카카오 API 호출 중 알 수 없는 예외 발생", e);
            throw new RuntimeException();
        }
    }
```
새로운 허브가 생성될 시 카카오API를 이용해서 새로운 허브와 기존 허브의 좌표를 이용해서 거리를 구해온 후 저장하는 로직을 구현했다.
이로 인해 허브가 새롭게 생성되더라도 유연하게 배송경로를 최적화 할 수 있도록 하였다.
