

### Service에서 repository는 생성자를 꼭 불러오기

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

---

### Lombok 적용하기

@AllArgsConstructor를사용하 생성자를 만들어주는 위 마지막 코드와 동일하게 된다. 하지만 이거보다 더 좋은 어노테이션은 @RequriedArgsConstructor 이다. 

이 어노테이션은 final을 가지고 있는 필드만을 가지고 생성자를 만들어준다는 것이다. 

```java
@Service
@RequiredArgsConstructor
public class MemberService {

    @Autowired
    private final MemberRepository memberRepository;

```

이렇게 하면 생성자 생성이 완료된다. 