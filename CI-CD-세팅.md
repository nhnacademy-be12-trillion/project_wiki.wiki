## 인프라 요구사항
CI/CD 환경 구축 - Github Action 기반으로 구축 합니다.
https://github.com/nhnacademy-bootcamp/project-ci-cd

무중단 배포 및 이중화
Nginx를 활용한 Front Server 이중화 및 도메인 연결 
Backend API Server 이중화
Spring Cloud [환경구성 자료](https://github.com/nhnacademy-bootcamp/project-spring-cloud)
- Spring Cloud Gateway, Eureka, openfegin



## 프로젝트 인프라 우리 프로젝트 흐름
SSH 서버 세팅 -> nginx conf 세팅 -> 도메인-CloudFlare SSL 적용 -> .jar 직접실행 스크립트 -> eureka 클라우드 세팅
-> 도커 세팅 -> 깃허브 패키지 레지스트리 등록



## Docker 기준 인프라 세팅 방법
로컬 root에 Dockerfile 생성
~~~
FROM eclipse-temurin:21-jdk-alpine

WORKDIR /app

ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
~~~


서비스에 작성하는 workflow
~~~
name: Gateway Docker Builder

on:
  push:
    branches: [ "dev" ]  # 활성화된 dev
  workflow_dispatch:

env:
  REGISTRY: ghcr.io  # github resistry - 이미지 저장소(지정값)
  REGISTRY_OWNER: nhnacademy-be12-trillion # 조직이름으로 docker 로그인
  IMAGE_NAME: gateway # 생성할 이미지 이름
  JAVA_VERSION: 21
  DEPLOY_DIR: ~/msa-project  # docker-compose.yml 파일 탐색

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write  # github packages 쓰기권한
###### uses 세팅은 정해진 값이 존재함(github action이 지원함) ######

    steps:
    - uses: actions/checkout@v4   ## jdk21 세팅
    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        java-version: ${{ env.JAVA_VERSION }}
        distribution: 'temurin'
        cache: 'maven'


    - name: Build with Maven  ## maven 빌드
      run: mvn clean package -DskipTests

    - name: GitHub Packages 로그인
      uses: docker/login-action@v3
      with:
        username: ${{ env.REGISTRY_OWNER }}
        password: ${{ secrets.GHCR_TOKEN }}
        registry: ${{ env.REGISTRY }}

    - name: 이미지 태그 세팅
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ${{ env.REGISTRY }}/${{ env.REGISTRY_OWNER }}/${{ env.IMAGE_NAME }} ## ex) ghcr.io/nhnacademy-be12-trillion/config-server
        tags: |
          type=raw,value=latest # latest 태그 고정

    - name: 도커 이미지 빌드 & 푸시
      uses: docker/build-push-action@v5
      with:
        context: .
        file: ./Dockerfile ## root에 존재하는 Dockerfile 바라봄
        push: true
        tags: ${{ steps.meta.outputs.tags }}

    - name: 파일 전송 및 배포
      uses: appleboy/ssh-action@v1.0.3
      with:
        host: ${{ secrets.SSH_IP }}
        username: ${{ secrets.SSH_ID }}
        password: ${{ secrets.SSH_PASSWORD }}
        port: ${{ secrets.SSH_PORT }}  ## SSH 서버 접속
        script: |   
                ## 해당 자리에 shell script 작성
~~~



##Docker-compose.yml 작성  &수정필요
파일 일부 :: config-server 및 eureka 이중화 서버 예시
~~~
version: '3.8'

services:
  config-server:
    image: ghcr.io/nhnacademy-be12-trillion/config-server:latest
    container_name: config-server
    ports:
      - "10418:10418" #호스트포트, 
    environment:  #properties 파일과 공유할 수 있는 값
      - EUREKA_URL=http://be12-team1:nhnacademy123!@eureka-peer1:10419/eureka/,http://be12-team1:nhnacademy123!@eureka-peer2:10420/eureka/
      - SERVER_PORT=10418
      - SPRING_CLOUD_CONFIG_SERVER_GIT_PRIVATEKEY=${SPRING_CLOUD_CONFIG_SERVER_GIT_PRIVATEKEY} #
      - SPRING_CLOUD_CONFIG_SERVER_GIT_URI=git@github.com:nhnacademy-be12-trillion/config-repo.git
      - SPRING_CLOUD_CONFIG_SERVER_GIT_IGNORELOCALSSHSETTINGS=true

  # 첫 번째 유레카 서버 (포트 10419)
  eureka-peer1:
    image: ghcr.io/nhnacademy-be12-trillion/eureka:latest
    container_name: eureka-peer1
    ports:
      - "10419:10419" # 호스트포트:컨테이너포트
    environment:
      - SERVER_PORT=10419
      # 중요: 도커 내부에서는 localhost가 아닌 '서비스 이름(eureka-peer2)'으로 통신해야 합니다.
      - EUREKA_PEER_URL=http://be12-team1:nhnacademy123!@eureka-peer2:10420/eureka/
    networks:
      - msa-network

  # 두 번째 유레카 서버 (포트 10420)
  eureka-peer2:
    image: ghcr.io/nhnacademy-be12-trillion/eureka:latest
    container_name: eureka-peer2
    ports:
      - "10420:10420"
    environment:
      - SERVER_PORT=10420
      # 중요: Peer1을 바라보도록 설정
      - EUREKA_PEER_URL=http://be12-team1:nhnacademy123!@eureka-peer1:10419/eureka/
    networks:
      - msa-network

# 모든 컨테이너가 공유할 네트워크 생성
networks:
  msa-network:
    driver: bridge
~~~


###Docker-compose.yml 파일 전송
보통 eureka, config 등 최초로 실행되는 파일에 단일로 존재해야함 msa에는 작성하지 않는다.
~~~
      - name: Transfer docker-compose.yml
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_IP }}
          username: ${{ secrets.SSH_ID }}
          password: ${{ secrets.SSH_PASSWORD }}
          port: ${{ secrets.SSH_PORT }}
          source: "docker-compose.yml"
          target: "${{ env.DEPLOY_DIR }}"
~~~


###CI/CD 작업 흐름도
Dockerfile -> docker-compose.yml-> github workflow
- Dockerfile : 이미지 운영체제 세팅, 작업폴더 지정, 파일 복제, 실행 커맨드
- docker-compose : 오케스트레이션, 각 docker image 별 실행 조건을 지정





## 헬스 체크 이후 서버 업데이트 로직(추후 추가 논의)
~~~
echo "Peer 1 Health Check 대기 시작 (최대 $((MAX_RETRIES * DELAY))초)"
for i in $(seq 1 $MAX_RETRIES); do
    STATUS=$(curl -s -o /dev/null -w "%{http_code}" ${HEALTH_URL})
    if [ "$STATUS" -eq 200 ]; then
        echo "✅ Peer 1 Health Check 성공! (${STATUS})"
        break
    else
        echo "❌ Peer 1 Health Check 실패 (상태 코드: ${STATUS}). ${DELAY}초 후 재시도 ($i/$MAX_RETRIES)"
        sleep $DELAY
    fi

    if [ $i -eq $MAX_RETRIES ]; then
        echo "🚨 Peer 1 Health Check 최대 재시도 횟수 초과. 배포 실패!"
        docker compose logs ${SERVICE_NAME_1}
        exit 1
    fi
done
~~~