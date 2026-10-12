<div align="center">

<img src="nyangseng/public/images/logo.png" alt="냥생뭐였니 로고" width="96" />

# 냥생뭐였니?

**우리 냥이의 성향으로 알아보는 전생·환생·인간형 심리테스트**

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

[**▶ 사이트 바로가기 — nyangseng.vercel.app**](https://nyangseng.vercel.app)

</div>

## 스크린샷

| 시작 | 질문 | 결과 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-start.jpg" width="220" alt="시작 화면" /> | <img src="docs/screenshots/02-question.jpg" width="220" alt="질문 화면" /> | <img src="docs/screenshots/03-result.jpg" width="220" alt="결과 화면" /> |
| 로고와 소개 문구, 시작하기 버튼 | 진행 바와 질문 1개, 선택지 3개 | 결과 카드와 공유·다시하기·결과저장·히든냥이 버튼 |

## 왜 만들었나

MBTI나 "나의 광석" 같은 유형 테스트가 유행하는 걸 보고, 나도 하나 만들어 보자는 생각으로 시작했습니다. 반려묘의 성향을 묻는 질문에 답하면 그 고양이가 전생에 무엇이었는지, 환생하면 무엇이 될지, 사람이라면 어떤 모습일지를 결과로 보여 줍니다.

## 주요 기능

- **질문 10개** — 질문마다 선택지 3개. 고르면 바로 다음 질문으로 넘어가고, 상단 진행 바로 진행 상황을 보여 줍니다.
- **유형 매칭으로 결과 판정** — 선택지마다 유형 값이, 결과마다 유형 목록이 있습니다. 고른 유형이 6개 이상 겹치는 결과 중 가장 많이 겹치는 결과를 보여 주고(같으면 번호가 작은 순), 겹치는 결과가 없으면 "냥생 미스터리!"로 안내합니다.
- **결과 27종 + 냥생 미스터리** — 질문과 결과는 모두 `data.json` 한 파일에서 관리합니다.
- **결과 공유** — Web Share API(`navigator.share`)로 공유합니다. 지원하지 않는 브라우저에서는 안내 메시지를 띄웁니다.
- **결과 이미지 저장** — 결과 카드와 로고를 Canvas에 그려 PNG로 내려받습니다.
- **히든냥이** — 모든 결과를 한 페이지에서 모아 봅니다(`/nyangs`).
- Google AdSense 스크립트 적용

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 프레임워크 | Next.js 15.1 (Pages Router), React 19 |
| 언어 | TypeScript |
| 스타일 | Tailwind CSS 3 |
| 아이콘 | Heroicons |
| 데이터 | JSON 파일 (`src/utils/data.json`), 별도 백엔드 없음 |
| 배포 | Vercel |

## 시작하기

앱은 저장소 안의 `nyangseng/` 폴더에 있습니다.

```bash
git clone https://github.com/EM-H20/Nyangseng.git
cd Nyangseng/nyangseng
npm install
npm run dev      # http://localhost:3000
```

```bash
npm run build    # 프로덕션 빌드
npm run start    # 빌드 결과 실행
npm run lint     # ESLint
```

## 구조

```
Nyangseng/
├── docs/
│   ├── PRD.md               # 개발 초기에 쓴 기획서 (진행 표시 포함, 실제 구현과 다른 부분 있음)
│   └── screenshots/
├── Environment.md           # create-next-app 설정 기록
├── ProjectTree.md           # 초기 폴더 구조 메모
└── nyangseng/               # Next.js 앱
    ├── public/images/       # 로고, 결과 이미지(result1~27.png, default.png)
    └── src/
        ├── components/      # Header, Footer, ProgressBar
        ├── pages/
        │   ├── index.tsx            # 시작 화면
        │   ├── question/[id].tsx    # 질문 화면, 결과 판정
        │   ├── result/[id].tsx      # 결과 화면, 공유·PNG 저장
        │   ├── nyangs.tsx           # 히든냥이 (전체 결과 목록)
        │   └── _document.tsx        # AdSense 스크립트
        └── utils/data.json  # 질문 10개, 결과 28개
```

기획 단계의 목표와 화면 설계, 개발 일정은 [docs/PRD.md](docs/PRD.md)에 남겨 두었습니다. 기획서에서는 선택지마다 다음 질문을 지정하는 분기 구조였지만, 구현하면서 모든 사용자가 같은 질문 10개를 거치는 유형 매칭 방식으로 바꿨습니다.

## 만든 사람

**홍의민** · [EM-H20](https://github.com/EM-H20) — 1인 기획·개발 (2024.11 – 2024.12)
