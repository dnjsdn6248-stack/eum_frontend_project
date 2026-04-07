# CLAUDE.md - Pet Food E-Commerce Standard (RTK Query + Fetch)

## 🛠 Tech Stack & Environment
- **Core:** React 18+, JavaScript (JSX)
- **State & Data:** Redux Toolkit (RTK) & **RTK Query** (Using `fetchBaseQuery`)
- **Styling:** **Tailwind CSS v4** & **daisyUI v5**
- **Network:** **No Proxy** (Direct API calls via `import.meta.env.VITE_API_URL`)
- **Library Rule:** **No Axios**. Use native `fetch` via RTK Query's `fetchBaseQuery`.

## 🔐 Authentication & Security (Mandatory)
### 1. Cookie-based Auth
- **Managed by Backend:** 백엔드가 `Set-Cookie`로 세션/인증을 관리합니다.
- **Credentials:** 모든 요청에 `credentials: 'include'`를 설정하여 브라우저 쿠키가 자동으로 전송되게 합니다.

### 2. CSRF Protection (Double Submit Cookie)
- **Mechanism:** 백엔드가 쿠키로 보낸 `XSRF-TOKEN`을 프론트엔드가 읽어 헤더에 담아야 합니다.
- **Implementation:** RTK Query의 `prepareHeaders`를 사용하여 모든 요청 헤더에 `X-XSRF-TOKEN`을 동적으로 주입합니다.

## 🎨 Coding Standards
### 1. API Definition (RTK Query)
- **Base Query Configuration:**
  ```javascript
  // src/api/baseApi.js 예시 구조
  const baseQuery = fetchBaseQuery({
    baseUrl: import.meta.env.VITE_API_URL,
    prepareHeaders: (headers) => {
      // 쿠키에서 XSRF-TOKEN 추출 (document.cookie 파싱)
      const csrfToken = getCookie('XSRF-TOKEN'); 
      if (csrfToken) {
        headers.set('X-XSRF-TOKEN', csrfToken);
      }
      return headers;
    },
    credentials: 'include', // 쿠키 전송 필수
  });
  ```
- **Hooks:** 서비스 파일(`productApi.js` 등)에서 자동 생성된 훅을 컴포넌트에서 직접 호출합니다.

### 2. Styling (Tailwind v4 & daisyUI)
- **Zero-Config:** `tailwind.config.js` 없이 `src/index.css`의 `@theme` 블록에서 스타일을 확장합니다.
- **Theme:** `<html data-theme="cupcake">` 기반의 따뜻한 애견 쇼핑몰 감성 유지.

### 3. Business Logic
- **Price:** `Intl.NumberFormat`을 사용한 원화 표기 유틸리티(`utils/format.js`) 활용.
- **Validation:** 장바구니 담기 전 재고 수량 체크 및 옵션 선택 필수 검증.

## 📁 Directory Roadmap
- `src/api`: `apiSlice.js` (fetchBaseQuery 설정 및 공통 엔드포인트)
- `src/utils`: `cookie.js` (CSRF 토큰 추출 유틸), `format.js` (금액 포맷)
- `src/features`: `products/`, `cart/`, `auth/` (기능별 슬라이스와 컴포넌트)
- `src/components/ui`: daisyUI 공통 컴포넌트
- `src/pages`: 라우트 페이지 컴포넌트

## ⚠️ AI Implementation Rules
1. **Use fetchBaseQuery Only:** Axios 설치나 사용을 제안하지 마세요. RTK Query의 기본 기능을 사용합니다.
2. **Security First:** `prepareHeaders`에서 CSRF 토큰을 처리하는 로직과 `credentials: 'include'` 설정을 절대 누락하지 마세요.
3. **Pure JS:** 모든 코드는 JavaScript로 작성하고, TypeScript 문법을 사용하지 마세요.
4. **No Auth Storage:** `localStorage`에 사용자 세션 정보를 저장하지 마세요. 모든 인증은 쿠키 기반임을 명심하세요.
