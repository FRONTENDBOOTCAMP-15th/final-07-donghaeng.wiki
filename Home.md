

## 📢 프로젝트 소개

- 주제: 취미를 함꼐할 사람을 가볍고 빠르게 연결해주는 취미 번개형 동행 플랫폼입니다
- 타깃: 10대~40대 이상 동행인이 필요한 누구나
- 주요 컨셉: 부담없는 연결, 빠른 취미 번개
- 선정 배경: 
  - 1인가구 증가
  - 새로운 관계에 대한 부담 증가
  - 즉시성 중심 라이츠 스타일
- 지도 기반 모임 탐색
  - 주변 모임 한눈에 확인
  - 직관적인 위치 탐색
  - 빠른 참여 지원
- AI맞춤 모임 추천
  - 성향 기반 모임 추천
  - 맞춤형 모임 우선 제공
  - 탐색 부담 최소화
- 채팅 문의
  - 모임장과 소통가능
  - 참여 전 궁금증 해소
  - 필요한 정보 신청전 궁금증 해소

## 프로젝트 기간

**2026.01.14~2026.02.12 ( 수업일수 20일, 휴강일 2일, 주말 8일 포함 , 총 30일)**

## 👥 팀원 소개
| 프로필                                                    | 이름   | 역할       | 담당 페이지                                                                                                             | GitHub                                  |
| --------------------------------------------------------- | ------ | ---------- | ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| <img src="https://github.com/user-attachments/assets/820ca3c0-0292-4bf8-ba14-e436ca6a92f1" width="100"> | 채민기 | 팀원, PM   | - 마이페이지, 수정페이지<br/> - 지도 페이지<br/> - 알림 페이지<br/> - 필터 컴포넌트                               | [GitHub](https://github.com/minggichae) |
| <img src="https://github.com/holyhw.png" width="100">     | 유현욱 | 팀원, PL   | - 헤더, 푸터 컴포넌트<br/> - 메인페이지, AI 추천<br/> - 참여자 관리, 모임신청<br/> - 채팅 페이지<br/> - 북마크 컴포넌트<br/> - 북마크 페이지 | [GitHub](https://github.com/holyhw)     |
| <img src="https://github.com/kkhhjjoo.png" width="100">   | 김현주 | 팀원, 서기 | - 모임리스트 페이지<br/> - 모임 상세 페이지                                                                             | [GitHub](https://github.com/kkhhjjoo)   |
| <img src="https://github.com/jian526.png" width="100">    | 김지안 | 팀원, 발표 | - 로그인, 회원가입페이지<br/> - 모임 등록 페이지<br/> - 모임 수정 페이지<br/> - 모임 조회 페이지                        | [GitHub](https://github.com/jian526)   |


## ⚙️ 기술 스택

| 분류             | 툴                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **기술 스택**    | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)                                                                                 |
| **UI / UX**      | ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)                                                                                                                                                                                                                                                                                                          |
| **개발 환경**    | ![VS Code](https://img.shields.io/badge/Visual_Studio_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)                                                                                                                                                                                  |
| **커뮤니케이션** | ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white) |
| **배포**         | ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)                        

## 🔄 워크플로우
                                                                              
<img width="1014" height="762" alt="워크플로우" src="https://github.com/user-attachments/assets/e6d9274a-a918-4f97-92f0-f1223697d739" />

## 📁 프로젝트 폴더 구조

```
src
├─ app
│  ├─ (auth)
│  │  ├─ login
│  │  │  └─ page.tsx
│  │  └─ signup
│  │     └─ page.tsx
│  │
│  ├─ (main)
│  │  ├─ page.tsx
│  │  └─ components
│  │     ├─ Hamburger.tsx
│  │     └─ AiRecommendModal.tsx
│  │
│  ├─ (view)
│  │  ├─ Bookmarks
│  │  │  └─ page.tsx
│  │  └─ History
│  │     └─ page.tsx
│  │
│  ├─ components
│  │  ├─ Filter.tsx
│  │  ├─ Footer.tsx
│  │  ├─ Header.tsx
|  |  ├─ Author.tsx
|  |  ├─ BookmarkButton.tsx
|  |  ├─ DefaultLayout.tsx
|  |  ├─ MeetingCard.tsx
|  |  └─ MobileSidebar.tsx
│  │
│  ├─ meetings
│  │  ├─ [id]
│  │  │  ├─ apply
│  │  │  │  └─ page.tsx
│  │  │  ├─ edit
│  │  │  │  └─ page.tsx
│  │  │  └─ page.tsx
│  │  ├─ add
│  │  │  └─ page.tsx
│  │  └─ page.tsx
│  │
│  ├─ map
│  │  └─ page.tsx
│  │
│  ├─ mypage
│  │  ├─ modify
│  │  │  └─ page.tsx
│  │  └─ page.tsx
│  │
│  ├─ notifications
│  │  └─ page.tsx
│  │
│  ├─ faq
│  │  └─ page.tsx
│  │
│  ├─ manage
│  │  └─ page.tsx
│  │
│  ├─ layout.tsx
│  ├─ loading.tsx
│  ├─ error.tsx
│  ├─ not-found.tsx
│  └─ globals.css
│
├─ lib
│  ├─ api
│  │  ├─ auth.ts
│  │  ├─ meeting.ts
│  │  ├─ bookmarks.ts
│  │  ├─ notification.ts
|  |  ├─ chat.ts
|  |  └─ user.ts
│  │
│  ├─ hooks
│  │  ├─ useAuth.ts
│  │  ├─ useMeeting.ts
│  │  └─ useBookmark.ts
│  │
│  └─ utils
│     ├─ validators.ts
│     └─ format.ts
│
├─ store
│  ├─ authStore.ts
│  ├─ userStore.ts
│  └─ meetingStore.ts
│
├─ types
│  ├─ auth.ts
│  ├─ meeting.ts
│  ├─ user.ts
│  ├─ notification.ts
|  ├─ api.ts
|  ├─ chat.ts
|  ├─ kakaomap.ts
|  └─ manage.ts
│
├─ styles
│  └─ globals.css
│
├─ utils
| └─ apiWithAuth.ts
|
├─ zustand
|  ├─ bookmarkStore.ts
|  ├─ chatStore.ts
|  ├─ meetingStore.ts
|  ├─ notificationStore.ts
|  └─ userStore.ts
└─
```

