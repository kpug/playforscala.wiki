### Overview
***
#### 플레이는 높은 생산성을 원하는 '웹 개발자'를 위한 웹 프레임워크
 - Play1.x는 자바로 작성되었지만 Play2버전은 스칼라로 작성됨
 - 스칼라 웹 개발을 할 수 있도록 한 프레임워크 + 타입 안정성까지 향상
 - JVM에서 동작하고 자바를 지원하지만 자바EE 기반이 아님

#### 플레이 공식 사이트 플레이 소개 (https://www.playframework.com)
 - 생산성 높은 모던 웹 프레임워크
 - Stateless
 - 웹 친화적 아키텍처, 특징
 - Iteratee IO는 기반, 리액티브 모델 때문에 예측 가능한 최소한의 리소스를 사용함

> Play is a high-productivity Java and Scala web application framework that integrates the components and APIs you need for modern web application development.

> Play is based on a lightweight, stateless, web-friendly architecture and features predictable and minimal resource consumption (CPU, memory, threads) for highly-scalable applications thanks to its reactive model, based on Iteratee IO.

#### 높은 생산성, 간결함 (개발 속도 향상)
 - 풀스택 웹 프레임워크
  - 검증된 라이브러리 사용 방법을 문서화해서 제공
 - 복잡한 설정 없이 바로 페이지 생성할 수 있음
 - 변경된 코드도 별도의 배포과정 없이 웹 브라우저에서 바로 확인
 - Netty 서버를 내장하고 있음 (별도의 외부 서버 설정 불필요)
 - 선언적인 애플리케이션 URL 설정
 - HTTP 와 스칼라 API의 타입세이프한 매핑
 - 모던 웹, 모바일 지원
  - RESTful by default
  - Asset Compiler for CoffeeScript, LESS, etc
  - JSON is a first class citizen
  - Websockets, Comet, EventSource
  - Extensive NoSQL & Big Data Support

#### HTTP 메소드 활용
 - 하나의 URL로 다른 API에 매핑할 수 있음
  - GET /product
  - PUT /product
  - DELETE /product
 - /updateProductDetails와 같은 방식이 아닌
 - 개발자가 RESTful한 URL을 설계할 수 있도록 지원
  - 위와 같은 방식으로 routes 파일에서 정의


#### 타입 세이프한 웹 개발
 - HTTP 라우팅 파일, 스칼라 뷰 템플릿 매개변수는 스칼라 타입으로 매핑됨

### Hello world!
***
 
#### 플레이 설치
  - 추가 예정

#### 플레이 애플리케이션 구조
프로젝트 폴더별 역할
  - app — 애플리케이션 소스 코드
   - controller (스칼라 메서드)
   - view (스칼라 뷰 템플릿으로 html로 변환되는 파일들)
  - conf — 설정 파일과 데이터
   - application.conf (애플리케이션 설정)
   - routes (HTTP URL과 스칼라 메소드 매핑)
  - project — 프로젝트 빌드 스크립트
  - public — 공개적으로 접근 가능한 정적 파일
  - test — 자동화된 테스트

#### 플레이 애플리케이션 실행
  - 콘솔에 activator new 명령어를 통해서 애플리케이션 생성  
   - $ activator new PlayForScala play-scala
  - 생성된 프로젝트 폴더로 이동하여 activator 실행
   - $ cd PlayForScala
   - $ activator
  - activator 콘솔에서 run 명령어를 통해서 플레이 애플리케이션 실행
  - 9000번 포트로 웹 서버 실행
   - http://localhost:9000 에서 웰컴 페이지 확인


  