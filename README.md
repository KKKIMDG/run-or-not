# RunBoo

혼자 달릴 때도 이전 기록과 겨루고, 다른 러너가 공유한 코스를 따라 달릴 수 있는 모바일 러닝 앱입니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 고스트 러닝 | 이전 기록이나 목표로 삼은 러너의 페이스와 비교하며 달립니다. |
| 주변 러너와 코스 | 지도에서 활동 중인 러너를 찾고, 10km 이내의 공유 코스를 거리순으로 살펴봅니다. 마음에 드는 코스는 저장할 수 있습니다. |
| 티어 | 5km와 10km 러닝 기록을 기준으로 내 티어를 확인합니다. |
| 통계와 AI 리포트 | 주간·월간 기록을 비교하고 한 달 동안의 러닝 기록을 바탕으로 AI 분석을 받습니다. |

## 기술 구성

| 영역 | 사용 기술 |
| --- | --- |
| [모바일 앱](frontend/) | React Native, Expo, TypeScript |
| [백엔드](backend/) | Java 21, Spring Boot 3.3.6, Spring Data JPA |
| 데이터 | PostgreSQL, Redis GEO |
| [배포](.github/workflows/deploy-backend.yml) | GitHub Actions, Docker, AWS EC2, Nginx |

## 주요 개선 사례

### 주변 러너가 앱을 종료해도 지도에 남는 문제

여러 러너의 좌표를 담은 Redis GEO 키는 한 명만 위치를 갱신해도 만료 시간이 연장됐습니다. 좌표는 그대로 GEO에 저장하되, 위치를 보낸 러너의 하트비트 키만 갱신하도록 바꿨습니다. 다음 주변 조회에서 하트비트가 만료된 러너는 응답에서 제외하고 GEO에서도 제거합니다.

### 주변 러너 100명을 조회할 때 반복 호출 줄이기

후보별로 하트비트를 확인한 뒤 프로필을 하나씩 조회하던 두 단계를 각각 일괄 조회로 바꿨습니다.

| 조회 단계 | 변경 전 | 변경 후 |
| --- | --- | --- |
| Redis 하트비트 확인 | `EXISTS` 100회 | `MGET` 1회 |
| 활성 러너 100명의 프로필 조회 | `findById` 100회 | `findAllById` 1회 |

PostgreSQL 일괄 조회를 두 버전에 동일하게 적용하고 Redis 조회 방식만 바꿔 비교했습니다. 후보 100명 기준 로컬 순차 HTTP 테스트 두 라운드에서 API 응답 시간 p95의 평균은 **32.6ms에서 11.6ms로 약 64% 단축**됐습니다.

[주변 러너 조회 코드](backend/src/main/java/com/runboo/domain/runner/service/RunnerService.java) · [하트비트 만료 및 일괄 조회 테스트](backend/src/test/java/com/runboo/domain/runner/service/RunnerServiceTest.java)

### 마지막 무료 이용권으로 AI 분석이 두 번 실행되는 문제

두 요청이 차감 전에 같은 잔여 횟수를 읽으면 분석이 두 번 실행될 수 있었습니다. 최초 이용 시에는 이용권 행이 없을 수 있어, 먼저 사용자 행에 비관적 락을 걸고 잔여 횟수를 확인하도록 바꿨습니다.

로컬 PostgreSQL 통합 테스트에서 AI 응답을 테스트용으로 대체하고, 이용권이 1회 남았을 때 동시 요청 2건 중 1건만 분석을 호출하는지 검증했습니다. 분석할 기록이 없거나 호출이 실패했을 때는 이용권이 그대로 남는지도 확인했습니다.

[AI 분석 코드](backend/src/main/java/com/runboo/domain/ai/service/AiAnalysisService.java) · [이용권 동시성 통합 테스트](backend/src/test/java/com/runboo/domain/ai/service/AiAnalysisConcurrencyTest.java)

## 개발팀

| 이름 | 역할 | GitHub |
| --- | --- | --- |
| 김동건 | PM, 풀스택 | [@KKKIMDG](https://github.com/KKKIMDG) |
| 김다빈 | 풀스택 | [@i3inni](https://github.com/i3inni) |
| 김희곤 | 풀스택 | [@heegon02](https://github.com/heegon02) |
| 이차원 | 풀스택 | [@Lee-Dimension](https://github.com/Lee-Dimension) |

<details>
<summary>프론트엔드 스타일 가이드와 다크 모드 적용 예시</summary>

#### 1. 중앙 디자인 시스템: `frontend/src/constants/theme.ts`

모든 디자인 관련 값(색상, 간격, 폰트, 테두리 등)은 `theme.ts` 파일에서 관리됩니다. 이 파일은 앱의 전체적인 룩앤필을 결정하는 **단일 진실 공급원(Single Source of Truth)** 역할을 합니다.

-   **Colors**: 라이트/다크 모드에 대응하는 시맨틱 색상 팔레트를 정의합니다. (예: `primary`, `background`, `text`)
-   **Spacing**: 일관된 간격(margin, padding)을 위한 값들을 정의합니다. (4의 배수 사용)
-   **Fonts & FontSizes**: 타이포그래피 계층을 위한 폰트 패밀리와 크기를 정의합니다.
-   **Borders**: 컴포넌트의 모서리 둥글기(radius)와 테두리 두께(width)를 표준화합니다.
-   **Shadows**: iOS와 Android에 일관된 그림자 스타일을 적용합니다.

> 컴포넌트 스타일링 시, 하드코딩된 값 대신 `theme.ts`의 값을 사용하는 것을 원칙으로 합니다.

#### 2. 동적 스타일링과 다크 모드 지원

다크 모드와 같이 상태에 따라 스타일이 변경되어야 하는 컴포넌트를 위해 동적 스타일링 패턴을 사용합니다.

**패턴:**

1.  **스타일 파일 분리**: 컴포넌트와 동일한 위치에 `[Component].styles.ts` 파일을 생성합니다.
2.  **`getStyles` 함수 작성**: 이 파일 안에 `getStyles` 함수를 `export` 합니다. 이 함수는 현재 `scheme`('light' 또는 'dark')을 인자로 받아 해당 테마에 맞는 `StyleSheet` 객체를 반환합니다.

    ```typescript
    // 예: MyComponent.styles.ts
    import { StyleSheet } from "react-native";
    import { Colors, Spacing } from "@/constants/theme";

    export const getStyles = (scheme: "light" | "dark") => {
      const colors = Colors[scheme];
      return StyleSheet.create({
        container: {
          backgroundColor: colors.background,
          padding: Spacing.md,
        },
        text: {
          color: colors.text,
        },
      });
    };
    ```

3.  **컴포넌트에서 스타일 적용**: 컴포넌트 내에서 `useColorScheme` 훅을 사용하여 현재 테마를 감지하고, `getStyles` 함수를 통해 동적으로 스타일을 적용합니다.

    ```tsx
    // 예: MyComponent.tsx
    import React from "react";
    import { View, Text } from "react-native";
    import { useColorScheme } from "@/hooks/use-color-scheme";
    import { getStyles } from "./MyComponent.styles";

    const MyComponent = () => {
      const colorScheme = useColorScheme() ?? "light";
      const styles = getStyles(colorScheme);

      return (
        <View style={styles.container}>
          <Text style={styles.text}>Hello, Themed World!</Text>
        </View>
      );
    };
    ```

이 패턴을 통해 각 컴포넌트는 자신의 스타일에 대한 책임을 가지면서도, 중앙 `theme` 시스템과 완벽하게 통합되어 앱 전체의 디자인 일관성을 유지하고 다크 모드를 효과적으로 지원할 수 있습니다.

</details>
