### 다시 복습하며 공부할 것들
1. 테이블 카테고리 설계 - 계층형 카테고리: Category entity를 설계할 때, 왜 Parent & Child를 추가해야 하는 지에 대한 이유를 알아야 한다. 
2. 테이블 설계 시 다대다, 다대일의 경우 연관관계의 주인을 누구에게 주어야하는지 알아야한다. 
3. 단방향 매핑, 양방향 매핑
4. proxy 지연로딩으로 전반적으로 세팅하기
5. [JPA에서 자동으로 생성된 데이터는 다듬어서 사용하기.](https://github.com/hyunbin1/JPA_Application1/wiki/JPA%EC%97%90%EC%84%9C-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1%EB%90%98%EB%8A%94-SQL%EB%AC%B8%EC%9D%80-%EB%8B%A4%EB%93%AC%EC%9D%80-%ED%9B%84%EC%97%90-%EC%82%AC%EC%9A%A9%ED%95%98%EC%9E%90.)
6. [영속성 전이(cascade) 활용하기](https://github.com/hyunbin1/JPA_Application1/wiki/%EC%98%81%EC%86%8D%EC%84%B1-%EC%A0%84%EC%9D%B4-%E2%80%90-Casecade-%EC%82%AC%EC%9A%A9%EB%B2%95)
7. 연관관계 편의 메서드: 양방향 연관관계를 가지고 있을 경우, 컨트롤를 가지고 있는 측에서 다른 데이터도 set 메서드를 적용할 수 있게 해주는 것이 좋다. 예를 들어 member을 set할때 order 데이터도 같이 저장하기 위해서 사용한다.
8. ManyToOne, OneToOne 연관관계의 경우네는 연관관계 설정을 무조건 지연로딩으로 설정해어야한다. 이는 객체 데이터를 가져올 때 다른 객체의 동일한 데이터를 N번 가져오게 되는 1+N 문제를 방지해준다. 매우 중요하다.
9. @Transactional: JPA의 모든 변경은 모두 트렌젝션 안에서 실행되어야한다. 따라서 Trancational 어노테이션은 각 레퍼지토리를 접근하는 Service 단에서 많이 사용되고, 붙여주어야 한다. import는 전반적으로 spring 프레임 워크를 사용하고 있기 때문에, springframwork에서 제공하는 import를 사용해주는 것이 좋다. 추가적으로, 조회 관련해서 @Transactional(readOnly=ture)를 설정해준다면 성능을 최적화해준다. 예를 들어, 영속성 컨텍스트를 플러시하지 않아서 더티 체킹을 안하는 이점도 있고, 데이터베이스에 따라서 리소스를 많이 사용하지 않고 읽기용으로만 드라이버를 설정해주기 때문이다. 따라서 읽기에는 readOnly를 추가해주는 것이 좋고 아니라면 절대 넣어주면 안된다. 
10. 멀티 스레드의 경우에는 회원 두명이 동시에 데이터 베이스에 접근하여 중복 여부 조건이 먹히지 않을 수 있다. 따라서 최후의 방어를 위해서 데이터베이스에 memberName을 유니크 제약 조건으로 만들어주는 것이 안전하다. 
11. [Service에서 Repository 사용하는 방법](https://github.com/hyunbin1/JPA_Application1/wiki/Service%EC%97%90%EC%84%9C-repository-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)
12. **도메인 모델 패턴**: 엔티티가 비즈니스 로직을 가지고 객체 지향의 특성을 적극 활용하는 패턴이다. 이는 서비스 계층은 단순히 엔티티에 필요한 요청을 위임하는 역할을 한다. 반대로 엔티티에는 비즈니스 로직이 거의 없고 서비스 계층에서 대부분의 비즈니스 로직을 처리하는 것을 트렌잭션 스크립트 패턴이라고 한다.
13. [JPA에서 동적 쿼리 해결하는 방법_feat.검색기능)[]
14. 엔티티는 핵심 비즈니스 로직을 위한 것이기 때문에, 화면을 구성하는 등 다른 요소의 데이터 이용이 필요하다면 dto를 만들어서 사용하거나 FORM과 같은 새로운 파일을 만들어서 사용해야 한다. 
15. API에서는 절대로 엔티티를 사용하거나 반환하면 안된다. 
16. 엔티티라는 것은 어디든지 많이 사용될 수 있는 핵심적인 것이다. 그렇기때문에 엔티티에서 api 관련하여 notEmpty등을 처리하는 것이 아니라, 파라미터에서 사용하기 위해서는 DTO를 새로 만들어서 사용해야한다.
17. 커멘드와 쿼리는 서로 분리하자. 정책적으로. 

**18. 매우 중요.** XToOne 관계에서 성능 최적화 하는 방법

```java
// postman aborted 오류는 무한루프로 인한 것이다. 양방향 연관관계에서는 dto를 만들어서 한 쪽은 필수적으로 jsonIgnore 해주어야한다.
// lazy상태의 객체들로 인해 proxy 문제가 생긴다면, hibernate5 모듈을 설치 후 사용하지 않게 만들어주어야한다.
    // build.gradle, application.java에도 빈 등록해주기 강제로 레이지 포스하는 건 성능에 좋지 않다.
// 근본적인 문제를 해결하기 위해서는 불필요한 엔티티를 노출시키지 않는 dto를 만들면 해결이 된다.

@GetMapping("/api/v1/simple-orders")
public List<Orders> ordersV1() {
    List<Orders> all = orderRepository.findAllOrders(new OrderSearch());
    for(Orders order : all) {
        order.getMember().getUsername(); // Lazy 강제 초기화
        order.getDelivery().getAddress(); // Lazy 강제 초기화
    }

    return all;
}
```
19. DTO에서 엔티티를 파라미터로 받는 것은 크게 문제가 되지 않는다. 중요하지 않은 곳에서 중요한 것을 의존하는건 크게 문제가 되지 않기 때문이다. 

20. 조회 성능 최적화는 dto + fetchJoin을 사용하자.  실무에서 사용하려면 fetch Join은 무조건 100 % 이해하고 시작해야된다.

21. repository에서 controller 의존관계가 생기면 큰일난다. 즉 repositry에서는 controller을 import 하면 안된다. 의존관계는 단방향으로 가야된다. 안으로 들어오거나 핵사곤 아키텍쳐처럼 다 바르는 것이 아니면 무조건 단방향으로 가야된다.

22. query는 엔티티나 Address 등 임베더블만 반환이 가능하다. 따라서 dto를 반환하는 것이 불가능 하여 new operation 등을 사용해야한다. 

```
public List<OrderQuerySimpleDto> findOrderDtos() {
    return entityManager.createQuery("select new jpabook.jpashop.repository.OrderQuerySimpleDto() " +
                    "from Orders o " +
                    "join o.member m " +
                    "join o.delivery d", OrderQuerySimpleDto.class)
                .getResultList();
}
```
23. 쿼리 방식 선택 권장 순서
    1. 엔티티를 DTO로 변환한다.
    2. 페치 조인으로 성능을 최적화한다. -> 대부분 성능 이슈가 해결된다.
    3. 그래도 안되면 DTO를 직접 조회하는 방법 사용한다.
    4. 최후로는 JPA가 제공하는 네이티브 SQL or JDBC Template을 사용해서 sql을 직접 사용한다. 

24. @RestController는 @Controller + @ResponseBody 이므로 api 제작할때 사용하는 것이 유용하다. 

### 25. 컬렉션 조회 최적화(XTOMany)

    컬렉션인 일대다 관계를 조회하고 최적화하는 방법을 알아보자. 
