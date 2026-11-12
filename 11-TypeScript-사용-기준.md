## 개요

> "이건 왜 여기만 이렇게 되어 있어요?"
> 어떤 파일은 Props를 type으로, 어떤 파일은 interface로 선언한다. 이벤트 핸들러 타입도, 서버에서 받은 데이터를 어디까지 믿고 쓸지도 사람마다 다르다. 각자 나름의 이유가 있어서 그렇게 썼지만, 팀에서 맞춰본 적은 없다.
> 코드를 읽을 때마다 "이건 무슨 기준이지?" 하고 한 번씩 멈추게 된다. 리뷰에서도 같은 얘기가 반복된다.
> 정답이 있는 문제는 아니다. 그래도 한 번 정해두지 않으면 계속 이 상태다.

### 완료 조건

- TypeScript 사용 기준을 정하고, 항목마다 왜 그렇게 정했는지 근거를 문서로 남긴다.
- 정한 기준 중 도구로 강제할 수 있는 것은 컴파일러·린트·LLM 설정에 반영되어, 어긋난 코드가 병합 전에 걸러진다.
- 외부에서 들어오는 값 중 어디를 런타임에 검증하고 어디는 하지 않을지 정하고, 검증하기로 한 지점에는 실제로 적용한다. 하지 않기로 한 곳은 왜 그래도 되는지 설명할 수 있다.

### 기술 역량 목표

- 스타일 선택일 뿐인 것과 안정성에 영향을 주는 선택을 구분하고, 팀에 필요한 것부터 기준을 정할 수 있다.
- 컴파일 타임에 검증되는 것과 런타임에 실행되는 것의 차이를 설명하고, 타입을 믿을 수 있는 구간과 없는 구간을 구분할 수 있다.
- 정한 기준을 컴파일러·린트·LLM 설정으로 강제하고, 타입 검사가 빌드 파이프라인의 어느 지점에서 일어나는지 설명할 수 있다.

## 한눈에 보기

- 코드는 이미 한 방향으로 쓰이고 있었습니다. 그 방향을 기준으로 적고 근거를 붙인 뒤, 린트와 LLM 설정으로 강제했습니다.
- 안정성 기준(외부 값 검증, `any`와 단언 금지)을 먼저, 스타일 기준(`type`과 `interface`, `import type`)을 다음으로 정했습니다.
- 외부 값은 경계에서 `unknown`으로 받아 검증합니다. API 요청 49곳이 모두 응답 파서를 거칩니다.
- 강제 설정과 상세 문서는 PR [#662](https://github.com/woowacourse-teams/2026-jachwi-sunbae/pull/662)로 develop에 병합됐습니다(2026-11-12). 전체 기준은 저장소의 [typescript.md](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/docs/typescript.md)에 있습니다.

## 1. 출발점: 기준을 정하기 전의 코드

2026-11-12 develop에서 테스트, 스토리, 목을 뺀 `frontend/src` 514개 파일을 센 값입니다.

| 항목 | 개수 |
| --- | ---: |
| `type` 선언 | 536 |
| `interface` 선언 | 2 |
| `any` | 1 |
| non-null 단언(`!`) | 0 |
| `@ts-ignore`, `@ts-expect-error` | 0 |
| `enum` | 0 |
| `import type` | 362 |
| 응답 파서를 거치는 API 요청 | 49곳 중 49곳 |

기준이 문서로는 [컨벤션 5절](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/docs/FRONTEND_CONVENTIONS.md)의 다섯 줄뿐이었고, 린트는 `typescript-eslint`의 기본 권장 규칙만 켜져 있었습니다. 어긋난 코드가 들어와도 리뷰어가 눈으로 잡아야 했습니다.

## 2. 사용 기준과 근거

"구분"은 그 선택이 버그로 이어질 수 있으면 안정성, 읽기 편의의 문제면 스타일입니다.

| 항목 | 기준 | 근거 | 구분 | 강제 수단 |
| --- | --- | --- | --- | --- |
| 외부에서 온 값 | `unknown`으로 받아 검증한 뒤에만 타입을 붙입니다. | 컴파일러는 네트워크와 저장소의 값을 보지 못합니다. 타입을 붙이는 순간 검증 없이 믿게 됩니다. | 안정성 | API 계층의 `parseData` 필수 인자(tsc), 리뷰 |
| `any` | 쓰지 않습니다. | `any`는 그 값이 닿는 곳의 타입 검사를 모두 끕니다. | 안정성 | `no-explicit-any` |
| 타입 단언(`as`) | 근거가 있을 때만 씁니다. 외부 값에는 쓰지 않습니다. | 단언은 검사가 아니라 컴파일러에게 하는 약속이라, 틀려도 실행 전에는 드러나지 않습니다. | 안정성 | 리뷰, LLM 설정 |
| non-null 단언(`!`) | 쓰지 않습니다. | 값이 없을 때의 처리를 건너뛰게 합니다. 지금 0곳입니다. | 안정성 | `no-non-null-assertion` |
| `@ts-ignore`류 | 쓰지 않습니다. | 오류를 고치지 않고 숨깁니다. 지금 0곳입니다. | 안정성 | `ban-ts-comment` |
| `strict` | 켭니다. | `null`과 암묵적 `any`를 컴파일 때 잡습니다. | 안정성 | `tsconfig.json` |
| `noUncheckedIndexedAccess` | 켜지 않습니다. | 켜면 오류가 291개 납니다. 지금은 고칠 범위가 커서 미뤘습니다. | 안정성 | 미적용 |
| `type`과 `interface` | `type`으로 통일합니다. | 536 대 2로 이미 굳어 있습니다. 유니온과 교차 타입을 같은 문법으로 쓰고, 같은 이름이 합쳐지는 선언 병합이 일어나지 않습니다. | 스타일 | `consistent-type-definitions` |
| `enum` | 쓰지 않고 문자열 유니온을 씁니다. | `enum`은 실행 코드를 만들고, 유니온은 타입만 남아 번들에 들어가지 않습니다. 지금 0곳입니다. | 스타일 | `no-restricted-syntax` |
| 타입 가져오기 | `import type`을 씁니다. | Babel이 파일 단위로 변환하므로, 타입만 가져온다는 것을 문법으로 밝혀야 안전하게 지워집니다. | 스타일 | `consistent-type-imports` |
| DTO와 화면 타입 | API 응답은 DTO 타입으로 받고 화면 타입으로 변환합니다. | 서버 필드가 바뀌어도 고칠 곳이 변환 함수 한 곳입니다. | 안정성 | 리뷰 |

## 3. 타입을 믿을 수 있는 구간과 없는 구간

TypeScript의 타입은 컴파일할 때만 있고 실행할 때는 사라집니다. 그래서 우리 코드 안에서 만들어진 값은 타입을 믿어도 되지만, 바깥에서 들어온 값은 타입을 붙였다고 해서 그 모양이라는 보장이 없습니다.

```text
바깥 (타입을 믿을 수 없음)            경계 (검증)                 안쪽 (타입을 믿음)
서버 응답, 브라우저 저장소,    →    unknown으로 받아       →    DTO → 화면 타입
네이티브 앱 메시지, 정적 파일        모양을 확인하고 타입 부여       컴포넌트, 훅, 계산 함수
```

API 계층은 이 경계를 타입으로 강제합니다. 요청 함수가 응답 파서를 필수 인자로 받아서, 파서 없이 요청하면 컴파일이 실패합니다([apiClient.ts](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/src/features/auth/api/apiClient.ts)).

```ts
type ApiRequestOptions<T> = {
  path: string;
  // ...
  parseData: (value: unknown) => T;
};
```

## 4. 런타임 검증 지점

| 외부 값 | 검증 | 방법과 위치 |
| --- | --- | --- |
| API 성공 응답 | 함 | 요청 49곳이 모두 파서를 넘깁니다. 단언(`as`)으로 넘기는 곳은 없습니다. 예: [authParsers.ts](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/src/features/auth/api/authParsers.ts), [propertyParsers.ts](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/src/features/property/api/propertyParsers.ts) |
| API 응답 봉투와 오류 응답 | 함 | `apiClient`의 타입 가드(`isSuccessEnvelope`, `isErrorDto`) |
| 브라우저 저장소 | 함 | `JSON.parse` 결과를 `unknown`으로 받아 확인합니다. 단언으로 받던 2곳(`weatherInstallation.ts`, `explorationJourney.ts`)도 PR #662에서 검증하도록 고쳤습니다. |
| 네이티브 앱 로그인 응답 | 함 | 이벤트의 `detail`을 `unknown`으로 받아 토큰과 nonce를 확인합니다([nativeAuthBridge.ts](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/src/features/auth/lib/nativeAuthBridge.ts)). |
| 행정동 경계 파일 | 함 | 형식(`FeatureCollection`)과 행정동 코드 8자리를 확인합니다([adminBoundaryApi.ts](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/src/features/map/api/adminBoundaryApi.ts)). |
| URL 경로 변수와 쿼리 | 함 | 숫자 ID는 `parsePositiveId`로 읽고 틀리면 "올바른 주소가 아니에요" 화면을 보입니다. 탭 같은 유니온 값은 타입 가드와 파서(`parseDetailTab`, `parseRecordsView`)로 좁힙니다. |
| 빌드 때 넣는 환경 값 | 함 | `getPublicConfig`가 `typeof`, URL 형식, 유니온 값을 확인하고 틀리면 오류를 던집니다([publicConfig.ts](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/src/shared/config/publicConfig.ts)). |
| 네이버 지도 SDK | 일부만 | SDK가 있는지와 인증 실패만 확인합니다. SDK가 돌려주는 좌표와 확대 값은 검증하지 않습니다. SDK가 바뀌어 타입이 틀리면 지도 자체가 그려지지 않는 장애라, 값마다 막을 일이 아니라고 봤습니다. |
| PostHog SDK | 대상 없음 | 값을 읽지 않고 보내기만 합니다. |
| 브라우저 표준 API(DOM, 위치) | 하지 않음 | 브라우저가 명세대로 주는 값이라 TypeScript의 `lib.dom` 타입을 믿습니다. |
| 관리자 API 응답 | 하지 않음 (기준에 어긋남) | 봉투만 확인하고 `as`로 타입을 붙입니다. 운영자만 여는 읽기 전용 화면이라 모양이 달라도 그 화면만 깨집니다. #659로 막 들어온 코드라 후속 작업으로 파서를 붙입니다. |
| 목 서버 응답 | 계약 테스트 | 목의 필드 목록이 dev 백엔드의 API 문서와 정확히 같은지 비교합니다([contractShape.test.ts](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/test/app/mocks/contractShape.test.ts)). 목이 실제 응답보다 넉넉해 테스트만 통과하는 일을 막습니다. |

값마다의 위치와 예외는 저장소 문서의 [3. 런타임 검증 지도](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/docs/typescript.md#3-런타임-검증-지도)에 더 자세히 있습니다.

스키마 라이브러리(zod 등)는 쓰지 않고 파서를 손으로 씁니다. 의존성과 번들이 늘지 않는 대신, 타입과 파서를 따로 써야 해서 둘이 어긋날 수 있습니다. 이 어긋남은 파서의 반환 타입을 DTO로 고정해 컴파일러가 잡게 했습니다. 스키마 라이브러리와 비교한 기록은 남아 있지 않습니다.

## 5. 타입 검사가 일어나는 지점

Babel은 타입을 지우기만 하고 검사하지 않습니다. 그래서 검사를 따로 돌립니다.

| 지점 | 무엇이 도는가 | 실패하면 |
| --- | --- | --- |
| 편집기 | TypeScript 언어 서버 | 빨간 줄 |
| 로컬 | `npm run typecheck` (`tsc --noEmit`) | 명령 실패 |
| 빌드 | `npm run build`가 번들 전에 `typecheck`를 먼저 실행 | 번들이 만들어지지 않음 |
| PR | Frontend CI의 Typecheck 잡과 Lint 잡 | 필수 검사 `Check frontend`가 실패해 병합 불가 |

빌드가 타입 검사를 거치지 않던 것은 [#172](https://github.com/woowacourse-teams/2026-jachwi-sunbae/issues/172)에서 고쳤습니다. CI 구성은 [04 테스트 전략](04-테스트-전략)의 6절에 있습니다.

## 6. 강제 수단

| 수단 | 반영한 것 | 위치 |
| --- | --- | --- |
| 컴파일러 | `strict`. 빌드와 CI가 타입 검사를 먼저 돌립니다. | [tsconfig.json](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/tsconfig.json) |
| 린트 | `consistent-type-definitions`(type), `consistent-type-imports`, `no-non-null-assertion`, `no-explicit-any`, `ban-ts-comment`, `enum` 금지(`no-restricted-syntax`). 전역 선언 병합이 필요한 `global.d.ts`와 `nativeApp.ts`만 `interface`를 허용합니다. | [eslint.config.mjs](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/frontend/eslint.config.mjs) |
| LLM 설정 | `AGENTS.md`와 `CLAUDE.md`에 "프론트엔드 TypeScript" 절을 넣어, AI가 쓴 코드도 같은 기준을 따르게 했습니다. | [AGENTS.md](https://github.com/woowacourse-teams/2026-jachwi-sunbae/blob/develop/AGENTS.md) |

어긋난 코드는 PR의 Lint 잡이나 Typecheck 잡에서 실패하고, 두 잡이 필수 검사 `Check frontend`에 묶여 있어 병합되지 않습니다.

## 선택지와 트레이드오프

| 대안 | 얻는 것 | 잃는 것 | 결정 |
| --- | --- | --- | --- |
| 손으로 쓴 파서 | 의존성과 번들 증가 없음. 오류 문구를 화면에 맞게 씀 | 타입과 파서를 따로 써야 함 | 선택 |
| 스키마 라이브러리 | 스키마에서 타입을 뽑아 한 번만 씀 | 의존성과 번들 증가 | 비교 기록 없음 |
| `noUncheckedIndexedAccess` 켜기 | 배열과 객체 접근의 `undefined`를 컴파일 때 잡음 | 오류 291개를 먼저 고쳐야 함 | 미룸 |
| 타입 정보를 쓰는 린트 규칙(`no-unsafe-*`) | 단언과 `any`의 전파까지 잡음 | 린트가 느려지고 설정이 늘어남 | 하지 않음 |
| 기준을 리뷰로만 지키기 | 설정 변경 없음 | 사람마다 다르게 잡고, AI가 쓴 코드에 적용되지 않음 | 린트와 LLM 설정으로 옮김 |

## 요구사항 대조

| 구분 | 항목 | 근거 | 판정 |
| --- | --- | --- | --- |
| 완료 조건 | 사용 기준을 정하고 항목마다 근거를 문서로 남긴다 | [2절](#2-사용-기준과-근거) | 충족 |
| 완료 조건 | 도구로 강제할 수 있는 것은 컴파일러, 린트, LLM 설정에 반영되어 병합 전에 걸러진다 | [5절](#5-타입-검사가-일어나는-지점), [6절](#6-강제-수단), PR [#662](https://github.com/woowacourse-teams/2026-jachwi-sunbae/pull/662)(병합됨) | 충족 |
| 완료 조건 | 런타임 검증 지점을 정하고 적용한다. 하지 않는 곳은 이유를 설명한다 | [4절](#4-런타임-검증-지점). 관리자 API 한 곳은 기준에 어긋나 후속 작업으로 남겼습니다. | 충족 (예외 1곳) |
| 기술 역량 | 스타일과 안정성을 구분하고 필요한 것부터 정한다 | 2절의 "구분" 열 | 충족 |
| 기술 역량 | 컴파일 타임과 런타임의 차이, 타입을 믿을 수 있는 구간 | [3절](#3-타입을-믿을-수-있는-구간과-없는-구간) | 충족 |
| 기술 역량 | 기준을 도구로 강제하고, 타입 검사가 파이프라인의 어디서 일어나는지 설명한다 | [5절](#5-타입-검사가-일어나는-지점), [6절](#6-강제-수단) | 충족 |
