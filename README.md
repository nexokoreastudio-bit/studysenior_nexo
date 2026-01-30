# 공부선배 × NEXO 랜딩페이지

[공부선배](https://www.studysenior.com/) 쇼핑몰 상세페이지용 NEXO 스마트 전자칠판 랜딩 페이지입니다.  
Nexo_workspace의 Gukpul 랜딩페이지를 가져와 공부선배 브랜딩에 맞게 수정했습니다.

## 용도

- 공부선배 사이트 쇼핑몰 페이지에서 **NEXO 전자칠판 상세페이지**로 활용
- 랜딩 페이지를 **이미지화(캡처)**하여 상품 상세 이미지로 삽입 가능

## 주요 변경 사항 (Gukpul 대비)

- **브랜딩**: 국풀교육 → **공부선배** (공부선배 × NEXO)
- **링크**: 공부선배 쇼핑몰(studysenior.com)로 연결
- **푸터**: (주)공부선배 회사 정보 반영 (대표 전영하, 주소 등)
- **상담 폼**: "공부선배 × NEXO 견적/상담 신청", Netlify Forms 연동 가능
- **CTA**: "공부선배 쇼핑몰", "공부선배 쇼핑몰에서 구매하기" 버튼 추가

## 실행 방법

```bash
npm install
npm run dev
```

브라우저에서 `http://localhost:5176` 으로 접속합니다.

## 빌드

```bash
npm run build
```

`dist/` 폴더에 정적 파일이 생성됩니다. Netlify, Vercel 등에 배포하거나, 빌드 결과를 공부선배 서버에 올려 사용할 수 있습니다.

## 이미지

이미지는 Gukpul 프로젝트의 `public/assets/images/` 에서 복사해 두었습니다.  
누락된 경우 아래처럼 복사하세요:

```bash
cp -r ../Gukpul/public/assets/images/* public/assets/images/
```

## 상세페이지 이미지화 팁

1. `npm run build` 후 `npm run preview` 로 로컬에서 확인
2. 브라우저 개발자 도구로 뷰포트를 상품 상세 이미지 크기에 맞춘 뒤 스크롤하며 섹션별 캡처
3. 또는 Puppeteer/Playwright 등으로 전체 페이지를 긴 이미지로 렌더링 후 상세페이지에 업로드

## 기술 스택

- React 18, Vite 5
- Tailwind CSS, Framer Motion
- Font: Pretendard, Font Awesome 6
