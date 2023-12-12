### 다시 복습하며 공부할 것들
> 1. 테이블 카테고리 설계 - 계층형 카테고리: Category entity를 설계할 때, 왜 Parent & Child를 추가해야 하는 지에 대한 이유를 알아야 한다. 
> 2. 테이블 설계 시 다대다, 다대일의 경우 연관관계의 주인을 누구에게 주어야하는지 알아야한다. 
> 3. 단방향 매핑, 양방향 매핑
> 4. proxy 지연로딩으로 전반적으로 세팅하기
> 5. [JPA에서 자동으로 생성된 데이터는 다듬어서 사용하기.](https://github.com/hyunbin1/JPA_Application1/wiki/JPA%EC%97%90%EC%84%9C-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1%EB%90%98%EB%8A%94-SQL%EB%AC%B8%EC%9D%80-%EB%8B%A4%EB%93%AC%EC%9D%80-%ED%9B%84%EC%97%90-%EC%82%AC%EC%9A%A9%ED%95%98%EC%9E%90.)
> 6. [영속성 전이(cascade) 활용하기](https://github.com/hyunbin1/JPA_Application1/wiki/%EC%98%81%EC%86%8D%EC%84%B1-%EC%A0%84%EC%9D%B4-%E2%80%90-Casecade-%EC%82%AC%EC%9A%A9%EB%B2%95)
> 7. 연관관계 편의 메서드: 양방향 연관관계를 가지고 있을 경우, 컨트롤를 가지고 있는 측에서 다른 데이터도 set 메서드를 적용할 수 있게 해주는 것이 좋다. 예를 들어 member을 set할때 order 데이터도 같이 저장하기 위해서 사용한다.
> 8. ManyToOne, OneToOne 연관관계의 경우네는 연관관계 설정을 무조건 지연로딩으로 설정해어야한다. 이는 객체 데이터를 가져올 때 다른 객체의 동일한 데이터를 N번 가져오게 되는 1+N 문제를 방지해준다. 매우 중요하다.
> 9. @Transactional: JPA의 모든 변경은 모두 트렌젝션 안에서 실행되어야한다. 따라서 Trancational 어노테이션은 각 레퍼지토리를 접근하는 Service 단에서 많이 사용되고, 붙여주어야 한다. import는 전반적으로 spring 프레임 워크를 사용하고 있기 때문에, springframwork에서 제공하는 import를 사용해주는 것이 좋다. 추가적으로, 조회 관련해서 @Transactional(readOnly=ture)를 설정해준다면 성능을 최적화해준다. 예를 들어, 영속성 컨텍스트를 플러시하지 않아서 더티 체킹을 안하는 이점도 있고, 데이터베이스에 따라서 리소스를 많이 사용하지 않고 읽기용으로만 드라이버를 설정해주기 때문이다. 따라서 읽기에는 readOnly를 추가해주는 것이 좋고 아니라면 절대 넣어주면 안된다. 
> 10. 멀티 스레드의 경우에는 회원 두명이 동시에 데이터 베이스에 접근하여 중복 여부 조건이 먹히지 않을 수 있다. 따라서 최후의 방어를 위해서 데이터베이스에 memberName을 유니크 제약 조건으로 만들어주는 것이 안전하다. 
> 11. [Service에서 Repository 사용하는 방법](https://github.com/hyunbin1/JPA_Application1/wiki/Service%EC%97%90%EC%84%9C-repository-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)
