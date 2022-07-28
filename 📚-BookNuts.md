![image](https://user-images.githubusercontent.com/78673570/181451186-c7af39d3-126a-4edb-ad47-b55f4fcece40.png)


<br>

## 📍 프로젝트 소개
🥜 기존의 개방형 SNS에서 확증편향, 혐오, 가짜뉴스 등으로 인해 사람들의 발언이 위축되고 있다는 문제를 발견하였습니다. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 이러한 SNS 생태계의 어두운 면을 해결하고자 ‘책’이라는 매개를 꺼내들게 되었고, 이를 기반으로 개인의 고유한 가치를 추구하는 SNS 생태계를 구축하고자 하였습니다.

<br>

핵심 기능은 다음과 같습니다.
1. 누구나 자유롭게 의견을 개진할 수 있는 토론장
2. 자신의 지적 경험을 연재하는 시리즈 발행
3. 기본적인 커뮤니티 기능 (게시글/댓글/공감 등)

<br><br>

## 📍 기술 스택
- `Spring Boot(Java)` 를 사용하여 API 를 개발하였고, `JPA` 기술을 사용하였습니다.
- 데이터베이스로는 `AWS RDS(MySQL)` 를 사용하였고, `AWS EC2` 를 통해 서버 배포를 진행하였습니다.
- 이미지 업로드를 위해 `AWS S3` 버킷을 사용하였습니다.
- 협업 및 코드 버전 관리를 위해 `Github`, API 문서 관리를 위해 `Postman`과 `Notion`을 사용하였습니다.
- `Github Actions`, `CodeDeploy` 를 사용해 CI/CD 파이프라인을 구축하였습니다.

<br><br>

## 📍 담당 역할
- Backend 개발
- 회원 관련 기능 개발
- 커뮤니티 기능 개발 (게시글, 토론장, 공감 등) 
- API 문서 관리
- AWS 관련 환경 세팅 (AWS EC2, AWS RDS, AWS S3)
- CI/CD 파이프라인 구축

<br><br>

## 📍 개발 내용

- 회원 - JWT + Spring Security를 통한 로그인
- Access Token + Refresh Token 을 통한 보안 강화
- 커뮤니티 기능 (게시글, 댓글, 공감 등)
- 팔로우/팔로잉
- 토론장 개설, 참여 및 개설자의 상태 변경
- 시리즈 - 게시글 그룹핑을 통한 시리즈 발행, 추가/삭제
- 아카이브 - 게시글 아카이빙, 추가/삭제
- 이미지 업로드 (프로필, 아카이브, 시리즈, 토론 커버 이미지)

<br><br>

## 📍 Architecture & CI/CD Pipeline
(image 업로드 예정)

1. 개발 완료 후 main 브랜치에 Push (or Pull Request 전송)
2. Github Actions 동작
3. main 브랜치 Build & jar 파일 AWS S3에 업로드
4. Code Deploy 실행
5. AWS EC2의 Code Deploy가 AWS S3에 업로드된 파일을 가져와 배포
6. 자동화 배포 (deploy.sh 을 통해 jar 파일 실행)

<br><br>

## 📍 ERD Diagram
![image](https://user-images.githubusercontent.com/78673570/181453402-fec99430-d2dd-405e-8924-fe7b4afc10d0.png)

<br><br>

## 📍 화면 구성
![image](https://user-images.githubusercontent.com/78673570/181451260-52fbb7ae-68fd-4d9d-8235-a8b5308159f4.png)
![image](https://user-images.githubusercontent.com/78673570/181451459-7436d2da-be85-4878-889c-ea0aa6966965.png)

