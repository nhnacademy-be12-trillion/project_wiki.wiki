## Jpa
[영속성컨텍스트](https://ttl-blog.tistory.com/108)

[영속성컨텍스트 생명주기](https://ttl-blog.tistory.com/109)
- 영속성 컨택스트와 생명주기가 jpa의 핵심이라고 봐도 무방
- 암기 추천
링크사진이 틀림. Managed에서 Detached 갈때는 detach(),clear(),close()

[save()시 식별방법](https://ttl-blog.tistory.com/807)

[persistable 인터페이스](https://ttl-blog.tistory.com/852)

[레이지로딩시 필드 null](https://ttl-blog.tistory.com/277)

[jpa에서 프록시](https://ttl-blog.tistory.com/136)

[jpa 예외](https://ttl-blog.tistory.com/212)

[osiv](https://ttl-blog.tistory.com/183)

### jpaRepostory 종류
SimpleJpaRepository
- 기본적인 save,delete등 기본적인 쿼리있음.

메소드기반쿼리
- lookupStragety으로 메소드 기반쿼리
- QueryExecutorMethodInterceptor

JQPL


### OSIV

JpaBaseConfiguration에서 JpaWebConfiguration에서 OEIVInterceptor가 등록되지 않았으면, 빈으로 만듬.

이것은 영속성 컨텍스트를 인터셉터에서 만듬.
트랜잭션이 달라도, 같은 영속성 컨텍스트를 바라봄.

이로 인해 발생 될 수 있는 문제.
- 트랜잭션을 사용 안해도 무조건 영속성 컨텍스트를 생성함.
- 오인(트랜잭션이 끝나서, 영속성 컨텍스트가 끝난 것으로 착각 할 수 있음.)


### eager,lazy관련
eager일때는 진짜 객체로 매핑됨.
lazy일때는 빈 객체 껍 대기를 매핑시켜줌.
까보면, ByteBuddyInterceptor 와 나머지는 다 널임.
- 그래서 필드를 호출하면, null임.
- 메소드를 호출하면, 초기화되어 값을 조회하여 값이 나옴.


## 트랜잭션
[JDKPROXY과CGLIB](https://www.youtube.com/watch?v=MFckVKrJLRQ)

[스프링 트랜잭션에 대한 전반적인 개요](https://www.youtube.com/watch?v=cc4M-GS9DoY)
- 적당히 깊고 얇아서 추천. jdbc을 추상화하지만, jpa와 어차피 인터페이스로 의존하기에 상세구현은 달라도 호출은 차이없음.

@EnableTransactionManagement
- 이 어노테이션으로 트랜잭션 어노테이션 작동하게 됨.
@Import({TransactionManagementConfigurationSelector})를 들어가보면
aspectj와 proxy 선택하여, 프록시관련 설정이 들어감.

기본값인 ProxyTransactionManagementConfiguration
- 여기서 Spring ProxyFactoryBean의 advisor, interceptor(프록시),트랜잭션 설정을 초기화

이것과 빈후처리기(DefaultAdvisorAutoProxyCreator 로 추정)로 @Transactional 어노테이션을 달면 사용할 수 있음.

TransactionInterceptor
TransactionAspectSupport상속하며, 프록시인 객체(Spring ProxyFactory Bean을 이용함.)
부모(TransactionAspectSupport)의 메소드를 호출함.

TransactionAspectSupport
해당 트랙잭션의 시작, 커밋, 롤백과 같은 '비즈니스 로직 외적인 트랜잭션 제어 로직'을 모두 담고 있는 핵심 본체

TransactionManager
마커

Transaction Definition
전파,격리수준,타임아웃

Transaction status
트랜잭션의 현재상태

### 팁
스프링 프레임워크 6.1부터는 CompetableFuture alc future 특별한 처리지원
- 전엔 알맹이 검사안해서 롤백을 개발자가 신경썻어야 함.
- 지금은 스프링에서 알아서 해줌.

롤백
- classType ClazzName.class,자식도 가능
- className 이름매칭. 이것은 있지만 비추천. 이름이 같다는 이유로 롤백하고싶은데 롤백될 수 있음.
exceptionHandler 처럼 구체적인 것을 우선순위가 높음.

스프링 6.0부터 cglib을 사용할 경우, protected,패키지 private(default)도 트랜잭션 어노테이션 적용가능.




