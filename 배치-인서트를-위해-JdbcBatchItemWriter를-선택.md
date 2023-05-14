Spring Batch는 ChunkSize 단위로 데이터들을 읽고, 처리하고, DB에 반영합니다. DB에 반영하는데 사용되는 Item Writer 클래스는 Jdbc용과 JPA용이 있었는데, 사용은 JPA용이 더 편리했지만, JPA용은 배치 인서트가 불가능하고 매번 인서트가 이뤄지는 단점이 있었습니다. DB 통신이 잦아지게 되고 이는 DB 병목으로 이어질 수 있어, 배치 인서트가 가능한 Jdbc Item Writer를 선택해 진행했습니다.

