# 문제
이 서비스는 공공API로부터 주기적으로 날씨 데이터를 얻어와야 합니다. 그런데 공공API 서버에 문제가 있거나 간헐적으로 문제가 발생해 응답이 오지 않는 경우에 대비해야한다고 생각되었습니다. 그래서 특정 시간 동안 응답이 오지 않으면 재시도하는 로직과 최대 재시도 횟수를 정해야겠다고 생각했습니다. 

# 해결
메시지큐에서 메시지가 제대로 처리되지 않는 경우는 직접 예외를 던지고 실패 횟수를 직접 관리하며 처리했었지만, 스프링에서 제공하는 @Retryable 애너테이션을 활용하는 방법도 있어 적용해보았습니다. [재시도를 지원하는 RestTemplate]((https://github.com/leehyeonmin34/weather_reminder/blob/develop/src/main/java/com/leehyeonmin34/weather_reminder/global/config/RetryableRestTemplateConfiguration.java)) 을 Bean으로 만들고,  타임아웃 시간과 재시도 횟수, Recover 로직을 템플릿화해서, 모든 API 요청에 일관되게 사용되도록 했습니다.

🔗 [이슈에서 커밋 및 코드 확인하기](https://github.com/leehyeonmin34/weather_reminder/issues/4)

# 느낀 점
직접 구현했을 땐 꽤 번거로웠는데, @Retryable을 사용하니 훨씬 간단해지고 일관적이어서 편했습니다.