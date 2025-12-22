도커 실행 명령어

터미널 - ssh -p 8822 be12-team1@s2.java21.net 입력

패스워드: 7Z(rQe48hSvbYpdw

위치: msa-project
 * 해당 위치가 아니면 docker compose 명령어가 입력되지 않음

~~~
docker compose config

서비스에 설정된 목록 확인 가능
~~~

~~~
docker compose ps -a

현재 떠있는 컨테이너 모두 보기 
 * 현재 서비스 상태 간략히 확인가능
~~~

~~~
docker compose logs {서비스명}

컨테이너 1개 로그 보기
 * 스프링 로그 그대로 볼 수 있음
~~~


### 아래 명령어는 서비스명 추가로 입력하면 여러대 서비스를 동시에 시작하고 삭제하는 작업 가능
~~~
docker compose up -d {서비스명}

컨테이너 시작
 * -d 명령어를 붙이지 않으면 도커 컨테이너에 진입하게됨
~~~

~~~
docker compose down {서비스명}

컨테이너 1개 삭제
~~~

~~~
docker compose restart {서비스명}

컨테이너 재시작(config repo 변경 등)
~~~


각 서비스에 입력할 설정 파일 키 확인
cat ./env
~~~




Docker 컨테이너 포트별 서비스 정리

|          호스트 포트 | 컨테이너 포트 | 서비스(컨테이너명)               | 역할                     |
| --------------: | ------: | ------------------------ | ---------------------- |
|           10418 |   10418 | `trillion-config-server` | Config Server          |
|           10419 |   10419 | `trillion-eureka-peer1`  | Eureka 1 (Active Peer) |
|           10420 |   10420 | `trillion-eureka-peer2`  | Eureka 2 (Backup Peer) |
| 10402 *(로컬 전용)* |   10402 | `trillion-front-peer`    | Front 서버               |


| 컨테이너 포트 | 서비스(컨테이너명)              | 역할                  |
| ------: | ----------------------- | ------------------- |
|   10400 | `trillion-gateway-peer` | API Gateway         |
|   10401 | `trillion-auth-peer1`   | Auth Service 1      |
|   10403 | `trillion-auth-peer2`   | Auth Service 2      |
|   10404 | `trillion-member-peer`  | Member Service      |
|   10405 | `trillion-book-peer1`   | Book Service 1      |
|   10406 | `trillion-book-peer2`   | Book Service 2      |
|   10407 | `trillion-order-peer1`  | Order Service 1     |
|   10408 | `trillion-order-peer2`  | Order Service 2     |
|   10409 | `trillion-coupon-peer`  | Coupon Service (단일) |
|   10410 | `trillion-search-peer1` | Search Service 1    |
|   10411 | `trillion-search-peer2` | Search Service 2    |
|   10416 | `trillion-alert-server` | Alert Server    |
|   10417 | `trillion-batch-server` | Batch Server    |