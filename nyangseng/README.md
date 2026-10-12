# nyangseng (Next.js 앱)

냥생뭐였니?의 웹 앱 코드입니다. 프로젝트 소개와 스크린샷은 [저장소 루트 README](../README.md)를 보세요.

## 개발

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # 프로덕션 빌드
npm run start    # 빌드 결과 실행
npm run lint     # ESLint
```

## 어디를 고치면 되나

- 질문·선택지·결과 문구와 유형: `src/utils/data.json`
- 결과 판정(최소 일치 유형 개수 `minMatchingTypes = 6`): `src/pages/question/[id].tsx`
- 결과 화면, 공유, PNG 저장: `src/pages/result/[id].tsx`
- 결과 이미지: `public/images/result{N}.png` (`data.json`의 `image` 경로와 맞춤)
