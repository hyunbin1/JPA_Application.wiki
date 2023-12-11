### 다시 복습하며 공부할 것들
> 1. 테이블 카테고리 설계 - 계층형 카테고리: Category entity를 설계할 때, 왜 Parent & Child를 추가해야 하는 지에 대한 이유를 알아야 한다. 
> 2. 테이블 설계 시 다대다, 다대일의 경우 연관관계의 주인을 누구에게 주어야하는지 알아야한다. 
> 3. 단방향 매핑, 양방향 매핑
> 4. proxy 지연로딩으로 전반적으로 세팅하기
> 5. [JPA에서 자동으로 생성된 데이터는 다듬어서 사용하기.](https://github.com/hyunbin1/JPA_Application1/wiki/JPA%EC%97%90%EC%84%9C-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1%EB%90%98%EB%8A%94-SQL%EB%AC%B8%EC%9D%80-%EB%8B%A4%EB%93%AC%EC%9D%80-%ED%9B%84%EC%97%90-%EC%82%AC%EC%9A%A9%ED%95%98%EC%9E%90.)
> 6. 영속성 전이(cascade) 활용하기
> 7. 연관관계 편의 메서드: 양방향 연관관계를 가지고 있을 경우, 컨트롤를 가지고 있는 측에서 다른 데이터도 set 메서드를 적용할 수 있게 해주는 것이 좋다. 예를 들어 member을 set할때 order 데이터도 같이 저장하기 위해서 사용한다.
> 8. ManyToOne, OneToOne 연관관계의 경우네는 연관관계 설정을 무조건 지연로딩으로 설정해어야한다. 이는 객체 데이터를 가져올 때 다른 객체의 동일한 데이터를 N번 가져오게 되는 1+N 문제를 방지해준다. 매우 중요하다.
> 9. @Transactional: JPA의 모든 변경은 모두 트렌젝션 안에서 실행되어야한다. 따라서 Trancational 어노테이션은 각 레퍼지토리를 접근하는 Service 단에서 많이 사용되고, 붙여주어야 한다. import는 전반적으로 spring 프레임 워크를 사용하고 있기 때문에, springframwork에서 제공하는 import를 사용해주는 것이 좋다. 추가적으로, 조회 관련해서 @Transactional(readOnly=ture)를 설정해준다면 성능을 최적화해준다. 예를 들어, 영속성 컨텍스트를 플러시하지 않아서 더티 체킹을 안하는 이점도 있고, 데이터베이스에 따라서 리소스를 많이 사용하지 않고 읽기용으로만 드라이버를 설정해주기 때문이다. 따라서 읽기에는 readOnly를 추가해주는 것이 좋고 아니라면 절대 넣어주면 안된다. 
> 10. 멀티 스레드의 경우에는 회원 두명이 동시에 데이터 베이스에 접근하여 중복 여부 조건이 먹히지 않을 수 있다. 따라서 최후의 방어를 위해서 데이터베이스에 memberName을 유니크 제약 조건으로 만들어주는 것이 안전하다. 

> 11. 
```java     
@Autowired 
private MemberRepository memberRepository;
```
  
이렇게 Service에서 Repository를 작성하게 되면 단점이 많다. 우선 테스트를 할 때 바꿀 방법이 없다. 필드이고 prviate이기 때문이다. 따라서 가끔 setRepository를 사용하기도 한다. 
```java
private MemberRepository memberRepository;
@Autowired 
  public void setmemberRepository(MemberRepository memberRepository) {
  this.memberRepository = memberRepository; 
}
```

위와 같이 코드를 작성해주면 큰 장점은 테스트 코드 등 repository를 조작해야할 때 목을 직접 주입해 줄 수 있다는 점이다. 하지만 이렇게 했을 때, 큰 단점은 런타임에 누군가가 이걸 바꿀 수도 있다는 것이다. 따라서 요즘에 추천하고 있는 방법은 생성자 injection 을 사용하는 것이다. 
```java
private MemberRepository memberRepository;
@Autowired 
  public MemberService(MemberRepository memberRepository) {
  this.memberRepository = memberRepository; 
  }
```
이렇게 작성하게 되면 테스트를 service를 사용하여 작성할 때 Mock을 주입하는 것을 잊지 않고 해줄 수 있다. 하지만 이렇게 사용했을 때 번거롭기 때문에 생성자가 하나만 있는 경우에는 Autowired 어노테이션이 없어도 자동으로 하나 만들어준다. 그리고 reposiotry를 생성할 경우네는 컴파일 시점에 확인하기 위해서 final을 사용해주는 것이 좋다. 값 세팅을 하지 않아 사용하지 않으면 오류가 뜨기 때문이다. 즉 간경하게 해주면 아래와 같은 코드가 된다. 

```java
private final MemberRepository memberRepository;
public MemberService(MemberRepository memberRepository) {
  this.memberRepository = memberRepository; 
}
```

