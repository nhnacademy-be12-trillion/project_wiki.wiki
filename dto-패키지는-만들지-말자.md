## 문제제기
내가 여기와서 봐온 대부분 패키지는 다음과 같이 구성된다.
~~~
controller
service
repository
dto
domain
~~~

controller, service, repository는 계층을 표현해야 하기에 필요한 패키지다.

하지만 dto패키지는 과연 필요할까?

## 패키지에 있으면 퍼블릭을 써야한다.

dto패키지로 따로 분리하는 순간 dto클래스들을 사용할려면, 퍼블릭으로 만들어야한다. 이는 어디서든 이 dto들을 사용할 수 있으며, 오남용을 하기 쉽다.

## dto 패키지 의존적으로 만든다.
심지어 import문이 생기면서, 다른 계층에게 의존성을 갖게 만들어진다. 의존성이 생긴다는 것은 이것이 없으면 빨간줄이나 안돌아간 코드가 되어버린다.

## 해당 단점들을 간수할 정도로 dto 패키지가 중요한가?

controller-> service-> repository 방향의 의존과 필요에 의한 계층 분리라고 생각한다. 하지만 dto는 저런 단점을 짊어지면서 해결해야 하는 역할이라 아니라고 생각한다.
 
## 가능하면, 사용하는 패키지에 두기.
~~~
controller
 - XXXcontroller
 - XXXRequest
~~~
이런식으로 두면, Request는 디폴트 접근제어자로 사용할 수 있다. 패키지안에서만 사용하기에, 디폴트 접근제어자를 쓰는 것이 더 적절할 것이다.

또한, 그리고 해당 패키지 안에서 쓰기에 은닉성도 챙길수 있어서, 다른패키지에서 똑같은 이름을 사용해도 된다.

쓸데없는 의존과 임포트가 생기지 않는 덤이다.

## 요도리 있게 패키징하기
~~~
controller
 - XXXcontroller
 - XXXRequest
 - YYYController
 - YYYRequest
~~~

등 응집성이 꺠질수도 있다. 조금 더 방치를 해도되고,

아니면
~~~
controller
 -XXX
  - XXXcontroller
  - XXXRequest
 -YYY
  -YYYController
  -YYYRequest
~~~
같이 만들어도 된다. 여기서도 더 세부적으로 나누고 싶어도된다. 

내가 생각하는 원칙은 응집성이 있는가 이다.

이 대원칙을 기반으로 패키징을 해보는 것을 권한다. 

## 마무리 
꼭 예시처럼 할필요는 없다. 하지만 패키지를 응집성있게 만들어 보면서 이 느낌을 깨닫게 된다면, 새로운 경험을 할 수 있게 될 것이다.

## 참고 자료
https://www.youtube.com/watch?v=RVO02Z1dLF8