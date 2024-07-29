# 프로젝트 컨벤션
### 사전 계획
<img width="600" alt="image" src="https://github.com/user-attachments/assets/b616426f-a86a-4a1e-b543-47ddfb739014"><br>
- 오후 1시부터 5시까지를 코어 타임으로 설정
- 오후 1시에는 약 30분 간의 데일리 스크럼을 통해 각자의 진행 상황 공유
- 코어 타임에는 모든 팀원이 ZEP에서 온라인으로 활동
- [프로젝트 수행 계획서](https://jeongminoh.notion.site/FE-8-3-ab432f4ec0e54561b747e201d5d1f826?pvs=4) 보러 가기
<br><br>

### 개발 환경
<img width="600" alt="image" src="https://github.com/user-attachments/assets/d55aceaa-0ace-4f30-beaa-171b56accef6"><br>
- 주 언어: Javascript, React
- 스타일: 순수 CSS
- 코드 포맷팅: Prettier, ESLint(에어비앤비의 규칙을 기반으로 수정하여 사용)
- 사용 라이브러리: 'react-slick'(슬라이더 기능)
<br><br>

### 프로젝트 구조

```plaintext
Fandom-k/
├── public/
│   ├── index.html
│   └── ...
├── ReadmeSource/
│   └── ...
├── src/
│   ├── api/
│   │   ├── getApi
│   │   ├── postApi
│   │   └── putApi
│   ├── assets/
│   │   ├── fonts/
│   │   ├── images/
│   │   └── styles/
│   │       └── global.css
│   ├── components/
│   │   ├── Header
│   │   ├── Loadingbar
│   │   └── ...
│   ├── context/
│   │   └── CreditContextProvider
│   ├── hooks/
│   │   ├── useChartFunc
│   │   └── ...
│   ├── pages/
│   │   ├── Landing/
│   │   │   ├── Landing.jsx
│   │   │   └── ...
│   │   ├── List/
│   │   │   ├── components/
│   │   │   │   ├── ChartVoteModal/
│   │   │   │   │   ├── ChartVoteModal.jsx
│   │   │   │   │   └── ...
│   │   │   │   ├── CreditModal
│   │   │   │   │   ├── CreditModal.jsx
│   │   │   │   │   └── ...
│   │   │   │   └── ...
│   │   │   └── List.jsx
│   │   └── Mypage/
│   │       ├── components/
│   │       │   ├── AddFavoriteIdolList/
│   │       │   │   ├── AddIdolListButton/
│   │       │   │   └── ...
│   │       │   └── MyFavoriteIdolList/
│   │       │   │   ├── MyIdolListItem/
│   │       │   │   └── ...
│   │       │   └── ...
│   │       └── ...
│   ├── utils/
│   │   └── ...
│   ├── App.js
│   └── index.js
└── README.md
```
<br>

### Git Flow 브랜치 전략
<img width="600" alt="image" src="https://github.com/user-attachments/assets/ba87804d-f52a-4e11-90f5-8a352c5557f4"><br>
- main: 최종 출시 버전을 관리하는 공용 브랜치
- develop(dev): 출시할 버전을 위해 개발하는 공용 브랜치
- feature/: 새로운 기능을 개발하는 개인 브랜치
- release/: 릴리즈 준비를 하는 브랜치
- hotfix/: 긴급 버그 수정을 위한 브랜치
<br><br>
