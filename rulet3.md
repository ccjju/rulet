### 개요
- **앱 이름**: 데일리 챌린지 룰렛
- **형태**: 단일 HTML 파일(`index.html`)로 동작하는 진입형 웹앱
- **목표**: 50개의 현대적 자기계발 미션 중 하나를 룰렛으로 추출, 주간 완료율 시각화(도넛 차트), 로컬 저장, 소셜 공유 제공
- **디자인**: 글래스모피즘 + 네온 그라디언트, 다크 테마 기본, MZ 감성 카피

### 주요 기능
- **룰렛 스핀**: 50개 챌린지 중 랜덤 선택, 이징 기반 부드러운 회전 애니메이션, 세그먼트 지날 때 틱 사운드
- **완료 체크**: 오늘 뽑은 미션을 리스트에 저장, 완료 토글 가능
- **주간 진행률**: 주간 완료율 도넛 차트(애니메이션), 숫자 표시
- **축하 연출**: 완료/추첨 시 오실레이터 기반 짧은 승리 사운드 + 컨페티, 토스트 메시지
- **로컬 저장**: 주차 기준으로 기록 유지 및 월요일 시작 자동 리셋
- **공유 기능**: Web Share API 우선, 미지원 시 클립보드 복사
- **반응형/터치**: 모바일 우선 레이아웃, 포인터/터치 드래그 회전 지원

### UI 구성
- **헤더**: 로고, 제목, `이번 주 리셋`, `공유하기` 버튼
- **좌측 카드**: 룰렛 캔버스 영역(인디케이터/센터 배지/포인터), `스핀` 버튼, 터치 힌트
- **우측 카드(패널)**:
  - 현재 미션 텍스트
  - 주간 완료율 태그 + 도넛 차트
  - 이번 주 미션 리스트(체크박스, 공유 버튼)
- **푸터**: 랜덤 모토(한국어 MZ 톤)

### 데이터 모델
- **상수**
  - `CHALLENGES: string[]` (50개 문구)
  - `MOTTOS: string[]` (동기부여 문구)
- **상태 구조(state)**
  - `weekStart: number` (해당 주 월요일 00:00:00 타임스탬프)
  - `entries: { name: string; date: string; done: boolean }[]`
  - `spins: number`
- **스토리지 키**
  - `STORAGE_KEY = "vibe-roulette-v1"`

### 주차 계산/리셋 로직
- **주 시작 산정**: 월요일 시작
  - `getWeekStart(ts)` → 해당 주 월요일 00:00:00 `ms`
- **앱 로드 시**
  - 저장된 `weekStart`가 현재 주와 다르면 `entries = []`, `spins = 0`으로 초기화
- **수동 리셋**
  - `이번 주 리셋` 버튼 클릭 시 동일하게 초기화

### 룰렛 스핀 알고리즘
- 변수: `angle`(현재 각도), `spinning`, `spinStart`, `spinDuration`, `targetAngle`
- 회전량: `targetAngle = angle + (최소 6바퀴) + [0..360) 랜덤`
- 이징: `easeOutCubic` 유사(1 - (1 - t)^3)
- 세그먼트 인덱스 계산:
  - 세그먼트 각도 `per = 360 / CHALLENGES.length`
  - 최종 각도에서 상단 인디케이터 기준 역산하여 `pickedIndex` 도출
- 틱 사운드: 애니메이션 중 세그먼트 경계 통과 시 1회 재생

### 도넛 차트 사양
- **SVG**: `circle` 두 개(베이스, 진행 아크)
- **반지름**: r = 42, 외곽선 `stroke-width = 10`
- **진행 표시**: `stroke-dasharray = arcLength 999`
  - `arcLength = 2πr × (rate/100)`
- **라벨**: 중앙 % 값과 “WEEK” 캡션

### 사운드/효과
- **틱 사운드**: WebAudio Oscillator(square) + Gain envelope (짧은 클릭)
- **승리 사운드**: Oscillator(sine) 440→880Hz 글라이드
- **컨페티**: DOM 파티클 120개, Web Animations API로 낙하/회전
- **토스트**: 중앙 상단 글래스모피즘 배경, 자동 사라짐

### 공유 기능
- **우선순위**
  1. `navigator.share({ title, text, url })`
  2. 미지원 시 `navigator.clipboard.writeText()`로 복사 후 토스트 안내
- **공유 텍스트**: `오늘의 챌린지: {name} [✅ 완료!]`

### 접근성/사용성
- **키 조작**: 버튼 포커스 가능, 스핀 버튼 클릭으로 핵심 액션 집약
- **명도 대비**: 다크 배경 대비 네온/화이트 텍스트
- **피드백**: 스핀/완료 시 가시적/청각적 피드백(토스트/효과음/컨페티)

### 반응형/터치
- **레이아웃**: 최대 2열, 980px 이하 1열
- **휠 제스처**: Pointer/Touchevents로 드래그 회전, 모바일 패시브 리스너
- **크기**: 휠 `min(76vw, 520px)`로 화면 적응

### 성능 고려사항
- 애니메이션: CSS/WAAPI/JS RAF 혼용, 최소 리플로우
- 컨페티: 애니메이션 종료 시 DOM 제거
- 오디오: 필요 시에만 `AudioContext` 초기화

### 보안/프라이버시
- 네트워크 통신 없음, 로컬 저장만 사용
- 클립보드 쓰기 시 사용자 제스처 요구됨
- 외부 스크립트/리소스 미사용(임베디드 데이터 URL)

### 호환성
- 최신 크롬/엣지/사파리/파이어폭스(모바일 포함) 지향
- Web Share API는 일부 환경에서 미지원(자동 복사 대체)
- iOS Safari의 오디오 정책: 사용자 상호작용 후 활성화 필요(스핀 시 해결)

### 의존성
- 외부 라이브러리 없음(순수 HTML/CSS/JS)

### 주요 함수/요소
- 저장/상태: `load()`, `save()`, `getWeekStart(ts)`
- 룰렛: `renderWheel()`, `spin()`, `animateSpin(now)`
- 리스트: `renderList()`, `toggleDone(idx)`, `pushEntry(name)`
- 도넛: `renderDonutBase()`, `updateDonut()`
- 사운드/연출: `initSounds()`, `playTick()`, `celebrate()`, `confetti()`, `toast(msg)`
- 터치: `onPointerDown/Move/Up`, `pointer(e)`
- 공유: `shareChallenge(entry)`
- 초기화: `init()`에서 이벤트 바인딩 및 초기 렌더

### 상태 전이(간단 흐름)
1. `DOMContentLoaded` → `init()` → `load()` → 주차 검증 → `renderWheel()`/`renderDonutBase()`/`renderList()`/`updateDonut()`
2. 사용자가 `스핀` → 애니메이션 → `picked` 계산/표시 → `pushEntry(picked)` → 토스트/컨페티/사운드
3. 사용자가 체크박스 클릭 → `toggleDone(idx)` → 저장/리스트/도넛 갱신
4. 필요 시 `공유`/`리셋` 실행

### 에러/예외 처리
- 스핀 중복 방지: `spinning` 플래그
- 공유 실패/취소: 토스트 메시지
- 오디오 초기화 실패: `<audio>` 소스 재생으로 폴백 시도
- 스토리지 파싱 실패: try-catch 후 기본값 재설정

### 빌드/실행
- 설치 불필요. 프로젝트 폴더에서 `index.html`을 브라우저로 열면 실행

### 확장 포인트(향후)
- 사용자 정의 챌린지/가중치 편집
- 일간/월간 통계(+ 히트맵)
- PWA 설치(오프라인, 아이콘, 스플래시)
- 소셜 카드 미리보기(Open Graph)
- 다국어 i18n(영어/일본어 등)

원하는 양식(Word/Notion/Confluence 표준 템플릿 등)에 맞춰 포맷팅도 가능합니다. 추가 섹션이 필요하면 알려주세요.
