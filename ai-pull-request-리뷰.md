## CodeRaddit
오픈소스는 무료라고하는데, 14일이라는 것같기도 하고, 애매하긴 함. 우선써보고 유료되면, 안쓰는 걸로

공식문서보고 설정바꿀 수 있으니, 알아서 입맛에 맞게 변경.

아마 기본으로 coderabbit 가입하면 따로 설정파일 안해도 되는 것같음.

[예시](https://github.com/nhnacademy-be12-trillion/coupon/pull/1)



[공식문서](https://docs.coderabbit.ai/reference/configuration#reference)

### ai 추천 설정 파일
.coderabbit.yaml
~~~
# yaml-language-server: $schema=https://coderabbit.ai/integrations/schema.v2.json

# 1. 일반 설정 (General Settings)
ignore_draft_pr: true 
commit_status: true

# 2. 코드 리뷰 설정 (Code Reviews)
reviews:
  auto_review:
    enabled: true
    
  target_branches: 
    - "main"
    - "master"
    - "develop"
    - "dev"
    
  high_level_summary: true
  
  # 3. 경로 필터 (Path Filters) - 업데이트된 부분
  path_filters:
    # Java/Spring 프로젝트 관련 제외
    - "!target/"        # Maven/Gradle 빌드 출력 폴더 (컴파일된 클래스 파일 등)
    - "!build/"         # Gradle 빌드 출력 폴더 (target과 중복될 수 있지만, 명시적으로 추가)
    - "!**/*.class"     # 컴파일된 모든 Java 클래스 파일 제외
    - "!**/bin/"        # 일부 IDE나 환경에서 사용하는 바이너리 폴더 제외
    
    # IntelliJ IDEA 및 IDE 관련 파일 제외
    - "!.idea/"         # IntelliJ IDEA 프로젝트 설정 폴더 제외
    - "!**/*.iml"       # IntelliJ IDEA 모듈 파일 제외
    - "!**/*.ipr"       # IntelliJ IDEA 프로젝트 파일 (사용되지 않거나 구 버전)
    - "!**/*.iws"       # IntelliJ IDEA 워크스페이스 파일 (사용되지 않거나 구 버전)
    
    # 일반적인 제외 파일
    - "!node_modules/"  # 프론트엔드 작업이 함께 있는 경우 대비
    - "!*.lock"         # 잠금 파일 (예: package-lock.json)
    - "!.DS_Store"      # macOS에서 생성되는 파일 제외
    - "!logs/"          # 로그 파일 폴더 제외
    
  # 4. 리뷰 지침 (Review Instructions)
  instructions: |
    Review the **Java and Spring Boot code** for adherence to **SOLID principles**, **clean code architecture**, and **security best practices**.
    Ensure all **database interactions** and **API endpoints** are correctly implemented.
    Check for proper use of **dependency injection** and **transaction management**.

# 5. 채팅 설정 (Chat)
chat:
  auto_reply: true
~~~


## 제미나이 코드 어시스트

자동으로 pullrequest 을 읽을수도 있고, 

설정도 할 수 있음.

아님 pull request에 

[참고자료](https://goddaehee.tistory.com/373)

[공식문서](https://developers.google.com/gemini-code-assist/docs/set-up-code-assist-github?hl=ko)

[사용예시](https://github.com/nhnacademy-be12-trillion/order/pull/13)