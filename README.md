# RunBoo

RunBoo는 다른 러너가 공유한 코스를 따라 달리고, 지난번의 나와 기록을 겨룰 수 있는 러닝 앱입니다.

달리기 전에는 지도에서 가까운 코스를 찾아 저장하고, 달리는 동안에는 이전 기록과 현재 페이스를 비교할 수 있습니다. 러닝을 마치면 주간·월간 통계와 AI 리포트로 내 기록의 변화를 살펴볼 수 있습니다.

## 앱 화면

| 코스 추천 | 고스트 러닝 | 러닝 결과 | 월간 통계와 AI 분석 |
| :---: | :---: | :---: | :---: |
| ![공유 코스 목록](web/public/phone12.png) | ![고스트 모드 코스 선택](web/public/phone3.png) | ![러닝 경로와 거리, 페이스](web/public/phone11.png) | ![월간 통계와 AI 분석 시작 화면](web/public/phone6.png) |

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 고스트 러닝 | 이전에 달린 기록을 가상의 러너로 불러와 함께 달립니다. |
| 주변 러너 | 현재 위치를 기준으로 주변에서 활동 중인 러너를 지도에서 확인합니다. |
| 코스 공유 | 내 러닝 기록을 코스로 공유하거나 반경 10km 안의 코스를 가까운 순으로 찾아 찜할 수 있습니다. |
| 티어 | 5km와 10km 러닝 기록에 따라 내 티어를 확인합니다. |
| 통계와 AI 리포트 | 주간·월간 러닝 기록을 비교하고 한 달간의 기록을 바탕으로 AI 분석을 받습니다. |

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| [모바일 앱](frontend/) | React Native, Expo, TypeScript |
| [백엔드](backend/) | Java 21, Spring Boot 3.3.6, Spring Data JPA |
| 데이터 | PostgreSQL, Redis GEO |
| [배포](.github/workflows/deploy-backend.yml) | GitHub Actions, Docker, AWS EC2, Nginx |

## 시스템 아키텍처

![RunBoo 앱에서 Nginx를 거쳐 Spring Boot로 전달되는 요청과 GitHub Actions를 통한 EC2 배포 흐름](docs/runboo-architecture.svg)

## 개발팀

| 이름 | 역할 | GitHub |
| --- | --- | --- |
| 김동건 | PM, 풀스택 | [@KKKIMDG](https://github.com/KKKIMDG) |
| 김다빈 | 풀스택 | [@i3inni](https://github.com/i3inni) |
| 김희곤 | 풀스택 | [@heegon02](https://github.com/heegon02) |
| 이차원 | 풀스택 | [@Lee-Dimension](https://github.com/Lee-Dimension) |
