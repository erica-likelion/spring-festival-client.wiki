# 📁 프로젝트 디렉토리 구조 및 역할

본 프로젝트는 **FDD(Feature-Driven-Development)** 를 기반으로 설계되었으며, 모든 파일과 폴더는 역할과 범위에 따라 구분됩니다. 아래는 주요 폴더와 파일들의 역할 및 사용 기준을 정리한 문서입니다.

## 폴더 구조

```
src/
├── assets/            # 이미지, 폰트, svg 등
├── components/        # 재사용 가능한 공통 UI 컴포넌트(Button, Input 등)
├── features/          # 기능 단위 (로그인, 예약하기 등)
│   ├── Login/
│   ├── TableReserve/
│   └── Notification/
├── pages/             # 실제 라우팅되는 화면 페이지
│   ├── Home/
│   ├── Login/
│   └── Reserve/
├── hooks/             # 커스텀 훅
├── utils/             # 유틸 함수들
├── types/             # 타입 정의
├── constants/         # 상수값들
├── services/          # API 통신 모듈
├── styles/            # 글로벌 스타일, 테마 등
├── layout/            # layout
└── index.tsx          # 루트 앱 컴포넌트

```

## 네이밍 컨벤션

### 폴더명 및 URL

- **kebab-case**: `lost-item`, `tabling-notification`

### 컴포넌트 파일명

- **PascalCase**: `Modal.tsx`
 
### 변수 및 함수, className

- **camelCase**: `userProfile`  `loginFormWrapper`

### 커스텀 훅

- **use**로 시작: `useToggle`

### 상수

- **SCREAMING_SNAKE_CASE**: `USER_AUTH`

### 타입 파일

- 파일명 끝에 **.types.ts**: `user.types.ts`
    - 전역 타입은 `types`에, 로컬 타입은 feature 별로 관리
    - 인터페이스는 **I** 접두사 사용: `IUser`

### CSS 파일명

- 컴포넌트 스타일 (**PascalCase**)
    - 전역 스타일링에 경우만 styles 폴더로 관리
    - 컨테이너 스타일 (PascalCase) + .styles.ts 파일 만들어 관리

    ```
    button
    ├── Button.tsx
    ├── Button.styles.ts
    ```

<br>
<br>

## 하위 폴더 구조

### `asset/`

<br>

`asset/icons/...`

- 각 페이지에서 사용될 이미지, 폰트 등의 정적 파일 관리

<br>

### `components/`

**역할**
- 독립적이고 범용적인 공통 컴포넌트
- 가장 높은 재사용성을 갖는 순수 UI

**예시**
```
// components/Navbar.tsx

export function Navbar() {
  return (
    <nav>
      <h1>로고</h1>
      <LoginForm />
      <ProfileMenu />
    </nav>
  );
}
```

<br>

### `features/`

**역할**
- 독립적이고 기능
- 기능과 관련된 UI, 타입, 훅 등
- 각 파일은 세그먼트(폴더)를 통해 관리 `/types/...`, `/components/...`

<br>

### `pages/`

**역할**

- 각각의 독립적인 기능을 제공하는 것들이 모인 최종 기능 UI

**예시**

- pages/performance/Performance.tsx

```
// pages/Performance.tsx
import {PerformanceList} from "@feature/performance/ui"
export function Performance() {

  return (
   <>
     <PerformanceLists/>
     ...
   </>
  );
}

```

<br>

### `hooks/`

**역할**

- 공통적으로 재사용이 가능한 커스텀 훅

**예시**

- `useClickOutside.ts`, `useFunnel.ts`

<br>
<br>

### `utils/`

**역할**

- 공통적으로 재사용이 가능한 유틸함수

**예시**
- `isEmailValid.ts`, 이메일 유효성 검사 함수
```
export function isEmailValid(email: string): boolean {
  const emailRegex = /^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,4}$/;
  return emailRegex.test(email);
}
```


<br>
<br>

### `types/`

**역할**

- 공통적으로 재사용이 가능한 타입 및 인터페이스

**예시**
- `user.type.ts`, 유저와 관련된 타입
```
export interface IUser {
  name: string
  id: string
  password: string
}
```

<br>
<br>

### `constants/`

**역할**
- 일괄적인 상수 값 관리


<br>
<br>

### `services/`

**역할**
- 개발자가 사용하는 API 통신 규정을 관리
- fetch/axios 기능 함수 및 상태 개발자의 로직 유지

<br>
<br>

### `styles/`

**역할**
- 테마 파일(color, text-size...)
- 글로벌 스타일

<br>
<br>

### `layout/`

**역할**
- Header, Nav 등이 포함된 네비게이션 바 등이 포함된 레이아웃 관련 파일

<br>
<br>
