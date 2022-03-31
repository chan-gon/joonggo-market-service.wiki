## 구현 및 배포 작업 처리 과정

![서버 전체 구조(배포)](https://user-images.githubusercontent.com/83566335/161044079-8c93c5fc-3940-4a33-a20d-d5937bbb4627.png)

### 1. 로컬 환경에서 개발이 완료된 코드를 GitHub Repository로 Push.
### 2. GitHub는 webhook을 통해 Jenkins 호출.
### 3. Jenkins에서 master 브랜치를 가져와서 빌드 작업 수행.

## 사용자 요청 처리 과정

![서버 전체 구조(요청처리)](https://user-images.githubusercontent.com/83566335/161044274-26ae7588-a108-4238-bfdf-e7d9ef5ffdae.png)

### 1. 클라이언트가 요청을 전송.
### 2. 서버에서 Redis에게 요청 데이터가 있는지 확인.
### 2-1. 요청 데이터가 있다면 Redis 메모리에 있는 데이터를 클라이언트에게 전달.
### 3. 요청 데이터가 없다면 Redis는 DataBase에 접근하여 데이터를 가져온다. Redis는 이 데이터를 캐시 데이터로 저장해서 이후 동일한 요청이 발생했을 때 저장된 데이터를 전달한다.
### 3-1. (Optional)파일 등록 요청이 발생했을 때 AWS S3의 저장소에 등록 요청 파일을 저장한다.

