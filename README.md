# Swimmingly FE

React · TypeScript · Tailwind CSS v4 · TanStack Query v5 · Vite

## 시작하기

Node.js 26.15.1 이상이 필요합니다.

```bash
npm install
npm run dev
```

| 명령어            | 설명                        |
| ----------------- | --------------------------- |
| `npm run dev`     | 개발 서버 실행              |
| `npm run build`   | 타입 체크 후 프로덕션 빌드  |
| `npm run lint`    | oxlint 실행                 |
| `npm run preview` | 빌드 결과 미리보기          |

## 구조

```
src/
├── lib/queryClient.ts   # TanStack Query 기본 옵션
├── App.tsx              # 루트 컴포넌트
├── index.css            # Tailwind 진입점 (테마는 @theme으로 확장)
└── main.tsx             # 엔트리, Provider 설정
```

`@/`는 `src/`를 가리킵니다. 예: `import { queryClient } from '@/lib/queryClient'`
