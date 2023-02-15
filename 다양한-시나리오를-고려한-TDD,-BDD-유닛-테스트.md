모킹과 TDD, BDD로 유닛 테스트를 실행했음은 물론이고, @ParameterizedTest를 적극 활용해 다양한 시나리오의 테스트를 1개의 테스트 메서드로 테스트해 중복 코드를 줄이고 테스트 코드 관리를 쉽게 했습니다.

[🔗 다양한 조건별로 다르게 생성되는 비 알림](https://github.com/leehyeonmin34/weather_reminder/blob/main/src/test/java/com/leehyeonmin34/weather_reminder/domain/notification/service/weather/RainMessageGeneratorTest.java)

[🔗 메시지큐 컨슈머 테스트](https://github.com/leehyeonmin34/weather_reminder/blob/main/src/test/java/com/leehyeonmin34/weather_reminder/global/message_q/service/MessageQCustomerTest.java)