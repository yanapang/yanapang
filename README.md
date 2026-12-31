# 황예은 · Yeeun Hwang

백엔드를 중심으로 화면과 배포까지 직접 만드는 소프트웨어 엔지니어입니다. 기업용 클라우드 제품에서 Kubernetes 기반 CI/CD 플랫폼의 백엔드를 개발하고, 개인 프로젝트는 AI 코딩 도구로 기획부터 AWS 배포까지 진행합니다.

## 하는 일

- 여러 Pod에서 실행되는 파이프라인의 중단·재실행·예약 실행 제어
- 역할별 API 권한 판정, SSE 실시간 알림 같은 플랫폼 공통 기능
- Kubernetes 리소스 조회 API와 데이터 모델

## 최근에 푼 문제

- **여러 Pod에 걸친 파이프라인 중단**: Redis로 중단 요청을 공유하고, 실행 제한 시간과 중단 신호의 만료 시간을 연동했습니다.
- **외부 조회 실패와 삭제 구분**: Kubernetes 상태 조회가 실패하면 마지막 상태를 유지하고 재시도 간격을 늘려, 조회 실패를 삭제로 오인하지 않게 했습니다.
- **Istio 사이드카 환경의 빌드·테스트 결과 판정**: Job에 선언된 작업 컨테이너를 기준으로 판정해, 개발 환경의 테스트 실행 성공률이 14%에서 79%로 올랐습니다.

## 프로젝트

- **[Braille Code Converter](https://braille.aaconsultant.org)**: 점자 검사 담당자를 위한 영어 점자(UEB) 변환·검수 기록 서비스
  - [프런트엔드](https://github.com/yanapang/braille-fe): Vue 3 · TypeScript · S3 + CloudFront
  - [백엔드](https://github.com/yanapang/braille-be): Node.js · liblouis · AWS Lambda + API Gateway
- **[개인 블로그](https://yanapang.github.io)**: Next.js · Tailwind CSS

## 기술

Java · Spring Boot · Spring Data JPA · Redis · MariaDB · Kubernetes · Fabric8 · Helm · Argo CD · Jenkins · Vue.js · TypeScript

## 링크

[LinkedIn](https://www.linkedin.com/in/yanahwang/) · [Tistory 블로그](https://dalpanglog.tistory.com/)
