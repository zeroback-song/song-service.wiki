# 개발일지 작성하기
---

## 0712 개발일지

### querydsl 적용시 문제점
- querydsl로 조회된 결과를 중첩 DTO로 한번에 매핑하는 과정에서 어려움

### 해결 방법
- album과 song을 각각 조회한 후 Builder 패턴을 이용해 매핑
    - AlbumResponse 내에 SongResponse를 List 형식으로 선언
    - Service단에서 AlbumResponse builder 내에 map을 사용하여 SongResponse 매핑