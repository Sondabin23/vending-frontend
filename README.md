# JWD 스마트 자판기 · 프런트엔드

> 사용자가 자판기 상품을 고르고 결제를 진행하는 웹 화면입니다.

[백엔드 저장소](https://github.com/Sondabin23/vending-backend) · [전체 프로젝트](https://github.com/Sondabin23)

## 주요 기능

- 상품 목록과 재고 조회
- 재고가 있는 상품 선택
- 카카오페이·토스페이·카드 결제 화면
- 결제 완료 화면과 실패 시 상품 목록 복귀

## 기술 스택

React · Vite · JavaScript · Toss Payments SDK

## 로컬 실행

```bash
npm ci
npm run dev
```

개발 서버가 출력하는 주소를 엽니다. API 기본 주소는 [src/App.jsx](./src/App.jsx)의 `BACKEND_URL`에 설정돼 있습니다. 로컬 백엔드에 연결하려면 해당 값을 로컬 서버 주소로 바꿉니다.

배포용 파일은 `npm run build`로 생성합니다.
