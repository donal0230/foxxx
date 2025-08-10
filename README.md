# 클린매칭 - 폐기물 철거 플랫폼

AI 기반 폐기물 철거 플랫폼으로 간편하고 투명한 서비스를 제공합니다.

## 🚀 핵심 기능

### 📸 사진 기반 견적 등록
- 사용자가 처리할 폐기물 사진을 등록하면 AI 기반 자동 견적 산출
- 다양한 폐기물 종류 지원 (가전제품, 가구, 건축자재, 전자제품 등)

### 🎯 자동 매칭 시스템
- GPS 기반으로 가장 가까운 가맹 철거팀과 실시간 연결
- 위치 기반 최적 매칭 알고리즘

### ⏰ 실시간 일정 관리
- 원하는 날짜/시간에 수거 예약
- 실시간 진행상황 모니터링
- 캘린더 기반 직관적인 일정 선택

### 📋 전/후 인증 리포트
- 작업 전후 사진 기록으로 투명한 서비스 품질 보증
- 실시간 진행상황 추적
- 담당팀 정보 및 연락처 제공

## 💰 수익 모델

- **건당 수거 수수료**: 거래액의 10~15%
- **가맹 철거팀 월 이용료**: 월 5~10만원
- **프리미엄 철거 추가비용**: 신속/야간/특수 서비스

## 🛠️ 기술 스택

- **Frontend**: React 18, Styled Components
- **Animation**: Framer Motion
- **Icons**: React Icons
- **Routing**: React Router DOM
- **UI/UX**: Modern Glassmorphism Design

## 📦 설치 및 실행

### 필수 요구사항
- Node.js 16.0 이상
- npm 또는 yarn

### 설치 방법

1. 저장소 클론
```bash
git clone [repository-url]
cd clean-matching-platform
```

2. 의존성 설치
```bash
npm install
```

3. 개발 서버 실행
```bash
npm start
```

4. 브라우저에서 확인
```
http://localhost:3000
```

## 🎨 주요 페이지

### 1. 홈페이지 (`/`)
- 플랫폼 소개 및 핵심 기능 설명
- 이용 방법 안내
- 시작하기 버튼으로 사진 업로드 페이지로 이동

### 2. 사진 등록 (`/upload`)
- 폐기물 사진 업로드 기능
- 드래그 앤 드롭 지원
- 폐기물 종류 선택
- AI 견적 분석 시뮬레이션

### 3. 견적 확인 (`/quote`)
- AI 분석 결과 표시
- 상세 견적 정보 제공
- 수량 조정 기능
- 견적 내역 breakdown

### 4. 일정 예약 (`/schedule`)
- 캘린더 기반 날짜 선택
- 시간대 선택
- 수거 주소 입력
- 예약 요약 정보

### 5. 진행상황 (`/progress`)
- 실시간 진행상황 추적
- 담당팀 정보 및 연락처
- 전/후 사진 인증
- 작업 완료 확인

## 🎯 사용자 플로우

1. **사진 업로드** → 폐기물 사진 등록 및 종류 선택
2. **AI 견적** → 자동 견적 산출 및 확인
3. **일정 예약** → 날짜/시간/주소 선택
4. **팀 매칭** → GPS 기반 자동 매칭
5. **진행 추적** → 실시간 모니터링
6. **작업 완료** → 전/후 사진 인증

## 🔧 개발 환경 설정

### 환경 변수
```env
REACT_APP_API_URL=your-api-url
REACT_APP_GOOGLE_MAPS_API_KEY=your-google-maps-api-key
```

### 빌드
```bash
npm run build
```

### 테스트
```bash
npm test
```

## 📱 반응형 디자인

- 모바일 우선 반응형 디자인
- 태블릿 및 데스크톱 최적화
- 터치 친화적 인터페이스

## 🎨 디자인 시스템

### 색상 팔레트
- **Primary**: #667eea (그라데이션 시작)
- **Secondary**: #764ba2 (그라데이션 끝)
- **Accent**: #ff6b6b (CTA 버튼)
- **Background**: #f8f9fa (배경)

### 타이포그래피
- **Font Family**: Noto Sans KR
- **Weights**: 300, 400, 500, 700

### 컴포넌트 스타일
- **Glassmorphism**: 반투명 배경과 블러 효과
- **Gradient**: 그라데이션 배경과 버튼
- **Animation**: Framer Motion 기반 부드러운 애니메이션

## 🚀 향후 개발 계획

- [ ] 실제 AI 견적 시스템 연동
- [ ] GPS 위치 기반 매칭 시스템
- [ ] 실시간 채팅 기능
- [ ] 결제 시스템 연동
- [ ] 푸시 알림 기능
- [ ] 다국어 지원
- [ ] PWA 지원

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 문의

프로젝트에 대한 문의사항이 있으시면 이슈를 등록해 주세요.

---

**클린매칭** - 더 깨끗한 세상을 위한 스마트한 폐기물 처리 솔루션 