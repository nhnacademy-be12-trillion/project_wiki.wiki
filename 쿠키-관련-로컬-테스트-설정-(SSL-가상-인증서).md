## 요청 흐름
브라우저(HTTPS) → Gateway(HTTPS) → 내부 서비스들(HTTP)


### 운영에서 HTTPS일 때만 발생/재현되는 것들:
1.Secure 쿠키

Set-Cookie: Secure는 HTTPS에서만 브라우저가 저장/전송함
그래서 로컬 HTTP에서는 로그인 쿠키가 아예 안 붙어서 “왜 인증이 풀리지?” 같은 현상이 생김


2.SameSite 정책 차이

특히 SameSite=None은 Secure 필수라서 HTTP에서는 동작이 깨짐
프론트/게이트웨이/도메인 분리 시 CORS/쿠키 전송이 HTTPS 여부에 민감

~~~
ResponseCookie cookie = ResponseCookie.from(GUEST_COOKIE_NAME, guestId)
        .path("/")
        .httpOnly(true) ✅
        .secure(true)   ✅
        .sameSite("Lax")✅
~~~                     

https://velog.io/@code12/Spring-Security-SSLHTTPS-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0



## SSL 가상 인증서 구현 완료 : Branch dev

**✅✅✅front-server 게이트웨이 요청 보낼 때 https://localhost:10400/ 이렇게 url 설정 후 테스트**