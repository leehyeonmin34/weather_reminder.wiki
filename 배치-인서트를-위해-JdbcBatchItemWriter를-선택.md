Item Writer엔 Jdbc용과 JPA용이 있었는데, 사용은 JPA용이 더 편리했지만, JPA용은 배치 인서트가 불가능해 DB 통신이 잦아지게 되고 이는 DB 병목으로 이어지게 됩니다. 그래서 배치 인서트가 가능한 Jdbc Item Writer를 선택해 진행했습니다.

