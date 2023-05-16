> ### 요약
> saveAll 메서드를 사용하니 N개의 Insert문이 발생했습니다. 이는 Id가 Auto Increment인 엔티티의 Insert를 수행할 때 발생하는 문제임을 인지했고, Id가 Auto Increment가 아닌 엔티티에서라도 Batch Insert가 나가도록 설정했습니다. 이렇게 실행되는 쿼리문을 직접 보면서 이유를 알아가고 내부 작동방식을 알아보고 하나씩 수정해나가는 게 재미있었습니다.

# 문제
saveAll 메서드를 사용할 때 Iterable의 모든 원소에 대해 Insert문이 1개씩 나가는 문제가 있었습니다. DB 통신이 잦아지면 시간도 오래걸리고 병목이 될 가능성이 있기 때문에, 이걸 배치 인서트로 바꿔야 했습니다.

# 원인
Hibernate에선 AutoIncrement(GenerationType.IDENTITY)이고 Update가 아닌 Insert할 경우엔 각각 인서트된다고 합니다. 왜냐하면 Persistence Context 내부에서 엔티티를 식별할때는 엔티티 타입과 엔티티의 id 값으로 엔티티를 식별하지만 IDENTITY 의 경우 DB에 insert 문을 실행해야만 id 값을 확인 가능하기 때문에 batch insert 를 비활성화한다고 합니다.

# 해결
AutoIncrement가 아닌 키를 가진 엔티티에라도 배치 인서트를 적용하기 위해 구글링해봤는데, 아래와 같은 설정으로 간단하게 설정될 수 있었습니다.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        order_inserts: true
        order_updates: true
        jdbc:
          batch_size: 500
  datasource:
     url: jdbc:mysql:://DB주소:포트/스키마?rewriteBatchedStatements=true

```

# 결과
스프링에서 나오는 로그에는 배치인서트가 표현되지 않았지만, MySQL에서 실제로 실행되는 쿼리 로그를 보니 배치인서트가 잘 실행됨을 볼 수 있었습니다.
MySQL의 로그를 보기 위해선 db source url에 아래를 추가하면 됩니다.
```yaml
jdbc:mysql://[유알엘]&profileSQL=true&logger=Slf4JLogger&maxQuerySizeToLog=999999
```

# 느낀 점
이렇게 실행되는 쿼리문을 직접 보면서 이유를 알아가고 내부 작동방식을 알아보고 하나씩 수정해나가는 게 재미있었습니다.
