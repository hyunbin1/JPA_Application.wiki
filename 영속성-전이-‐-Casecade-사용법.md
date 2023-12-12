우리가 도메인을 개발하다보면 아래와 같이 연관관계를 설정해주면서 cascadeType도 설정해주는 것을 볼 수 있다.

![image](https://github.com/hyunbin1/JPA_Application1/assets/63040492/2413bf1b-419c-4788-8856-cb7453a91882)

JPA에서 연관관계 영속성 전이를 사용할 때 cascadeType을 사용해준다. 영속성 전이란 부모 엔티티가 영속화될 때 자식 엔티티도 같이 영속되고, 부모가 삭제될 때 자식 엔티티도 삭제되는 등 서로 연관된 엔티티를 함께 영속 상태로 전이되는 것을 의미한다.

![image](https://github.com/hyunbin1/JPA_Application1/assets/63040492/053afa5a-b2cb-4624-93a0-4701e4b6e0cf)

위와 같이 코드를 보면 service 단에서 orderRepository만 영속화 시켰지만 delivery, orderItem 처럼 Order에 연관되어 있는 엔티티들도 동시에 영속화 되는것을 알 수 있다. 이러한 방법을 편하지만, 주의해서 사용해야할 점이 있다.

Delivery, OrderItem을 현재는 Order에서만 변경사항을 적용하며 사용하고 있다. 하지만 새로운 로직이 추가 되었을 때 다른 도메인이나 서비스에서 Delivery, OrderItem을 같이 영속화 하려고 한다면 서로 얽여서 서비스 장애가 날 수 있다. 그러므로, 단일로 사용하고 있다면 사용해도 되지만 그렇지 않다면 각각의 repository를 불러와서 각각 영속화해주어야 한다.