## 구현 및 배포 작업 처리 과정

![서버 전체 구조](https://user-images.githubusercontent.com/83566335/160799474-3e56bce2-fd65-49a9-a30f-bab93a6c7be3.png)

1. 로컬 환경에서 개발이 완료된 코드를 GitHub Repository로 Push.
2. push event에 대한 webhook 이벤트 실행.
3. Jenkins에서 빌드 작업 수행.

## 사용자 요청 처리 과정

