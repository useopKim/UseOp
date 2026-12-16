# Google Play Console & Unity 출시 체크리스트

새 앱 프로젝트를 세팅하고 Google Play 스토어에 출시할 때 단계별로 누락 없이 점검하기 위한 체크리스트입니다.

---

## 1. Google Play Console 등록 및 설정

### 1.1 프로젝트 및 앱 기본 등록
- [ ] 새 앱으로 운영할 프로젝트인지 기존 앱의 파생 버전인지 구분해 Google Cloud / Play Games Services 프로젝트 연결 정책 결정
- [ ] Play Console에서 앱 생성 및 패키지명 확정 (출시 후 변경 불가)
- [ ] 개인정보처리방침 호스팅 URL 준비 및 앱 내 설정 화면에서 접근 가능하도록 연결

### 1.2 스토어 등록정보 및 다국어·그래픽 자산
- [ ] **앱 이름(최대 30자)** 및 다국어 명칭 확정 (예: 영어 `Daily Sudoku`, 일본어 `今日の数独`, 중국어 간체 `每日数独`, 중국어 번체 `每日數獨`)
- [ ] **짧은 설명(최대 80자)** 및 **자세한 설명(최대 4,000자)** 작성 (핵심 기능, 오프라인/광고/선택형 구매 여부 반영)
- [ ] 그래픽 자산 준비:
  - [ ] 앱 아이콘 (`512×512`)
  - [ ] 그래픽 이미지 (`1024×500`)
  - [ ] 기기별 스크린샷 (세로 `4~8장`, 핵심 화면 및 주요 기능 강조)
  - [ ] GPGS 업적/리더보드 아이콘 (`512×512`)

### 1.3 앱 콘텐츠 및 데이터 보안(Data Safety)
- [ ] **콘텐츠 등급(IARC)** 설문 완료
- [ ] **타깃 연령 및 콘텐츠** 및 **광고 포함 여부** 선언
- [ ] **데이터 보안(Data Safety)** 작성:
  - [ ] 현재 빌드에 실제 포함된 SDK(광고, 분석/진단, GPGS 등) 기준으로 수집/공유 여부 선택
  - [ ] 인앱 결제(IAP) 미적용 시 금융 정보(구매 내역) 제외, 추후 결제 추가 시 함께 갱신
  - [ ] 전송 중 암호화 및 데이터 삭제 안내 정책을 실제 동작과 일치하게 기재

### 1.4 Google Play Games Services(GPGS) 및 출시 트랙
- [ ] Play Games Services 프로젝트 생성 및 게임 연결
- [ ] **업로드 키 SHA-1** 및 **앱 서명 키 SHA-1** OAuth 자격증명 등록
- [ ] 업적/리더보드 ID 발급 및 테스트 계정 등록
- [ ] 스토어 배포 전 GPGS **게시(Publish)** 상태 확인
- [ ] **내부 테스트 → 비공개 테스트 → 공개 출시** 단계 및 단계적 출시(예: 20% → 50% → 100%) 계획 수립
- [ ] **Firebase Crashlytics** 및 **Play Console Android vitals**로 크래시/ANR 모니터링 체계 점검

---

## 2. Unity 프로젝트 및 빌드 설정

### 2.1 빌드 타겟, 백엔드 및 서명
- [ ] `File > Build Settings`에서 **Android** 플랫폼 전환
- [ ] 스토어 배포용 **Build App Bundle (Google Play)** 체크 (실기기 테스트용 빌드는 APK 활용)
- [ ] `Player Settings > Android` 설정:
  - [ ] **Scripting Backend:** `IL2CPP`
  - [ ] **Target Architectures:** `ARM64` 필수 (`ARMv7`은 필요에 따라 선택)
  - [ ] `versionName` 및 업로드마다 증가하는 `bundleVersionCode` 확인
  - [ ] 커스텀 **Keystore** 및 비밀번호 생성·연결 (키스토어 파일과 비밀번호는 저장소 제외 및 별도 안전 백업)
  - [ ] **Play App Signing** 적용 상태 확인
- [ ] 릴리스 빌드 시 `Development Build` 해제 확인

### 2.2 외부 SDK, 심볼, 리소스 및 의존성(EDM4U)
- [ ] 실제 사용 여부에 맞춰 스크립팅 정의 심볼(예: 광고, GPGS, 분석/진단 심볼) 활성화
- [ ] 광고 ID 및 GPGS 리소스/상수 파일에 **실제 운영 ID** 반영 (테스트 중에는 테스트 광고 ID 사용)
- [ ] 광고 동의(UMP 등) 수집 완료 후 광고 SDK 초기화 순서 준수 및 설정 화면 내 동의 재확인 진입점 제공
- [ ] **External Dependency Manager(EDM4U)**로 Android 의존성 정리 (`Assets > External Dependency Manager > Android Resolver > Resolve` / `Force Resolve`)
- [ ] Android 단일 타겟 환경에서 iOS 전용 리졸버(`Google.IOSResolver.dll`) 등 불필요한 플랫폼 참조 오류 및 어셈블리 참조(`asmdef`) 점검
- [ ] R8/minify 및 Managed Stripping 사용 시 ProGuard 규칙과 `link.xml` 반영

### 2.3 UI, 폰트, 로컬라이제이션 및 실기기 검증
- [ ] 해상도 대응 확인 (`Canvas Scaler`, `SafeAreaFitter`, 폴더블/노치/태블릿 비율 및 세로 고정 여부 점검)
- [ ] 다국어 텍스트/JSON 키 및 TMP 폰트(한글/일어/중문 등 필요한 글리프 및 서브셋/폴백) 점검
- [ ] 오프라인/미로그인 상태에서도 핵심 플레이가 막히지 않는지 확인
- [ ] 실기기에서 신규 설치 → 플레이 → 광고/로그인/저장 흐름 최종 점검 및 `.aab` 파일 생성 확인