# Phase 1: 프로젝트 구조 설계 및 초기 설정

> **문서 버전:** 1.0  
> **최종 수정:** 2026-04-08  
> **대상 프로젝트:** `com.placen.androiddevicepolicy` (Custom DPC)  
> **선행 조건:** Android Studio에서 프로젝트가 생성되어 있고, 기본 Compose 템플릿이 동작하는 상태

---

## 목차

1. [목표](#1-목표)
2. [모듈 구조 설계](#2-모듈-구조-설계)
3. [gradle/libs.versions.toml 수정](#3-gradlelibsversionstoml-수정)
4. [app/build.gradle.kts 전체](#4-appbuildgradlekts-전체)
5. [settings.gradle.kts 수정사항](#5-settingsgradlekts-수정사항)
6. [루트 build.gradle.kts 수정사항](#6-루트-buildgradlekts-수정사항)
7. [gradle.properties 수정사항](#7-gradleproperties-수정사항)
8. [ProGuard/R8 규칙](#8-proguardr8-규칙)
9. [Application 클래스](#9-application-클래스-dpcapplicationkt)
10. [Constants.kt 상수 정의](#10-constantskt-상수-정의)
11. [DeviceIdUtil.kt 유틸리티](#11-deviceidutilkt-유틸리티)
12. [패키지 구조 컨벤션](#12-패키지-구조-컨벤션)
13. [Gradle 동기화 및 빌드 확인](#13-gradle-동기화-및-빌드-확인)
14. [완료 체크리스트](#14-완료-체크리스트)

---

## 1. 목표

Custom DPC 앱의 프로젝트 구조를 설계하고, 필요한 모든 의존성을 추가하며, 패키지 구조 규칙을 확립합니다. 이 Phase가 완료되면 다음 상태가 보장됩니다:

- 모든 외부 라이브러리 의존성이 해결되어 `./gradlew :app:assembleDebug` 빌드 성공
- 패키지 디렉토리 구조가 생성되어 각 Phase에서 바로 코드 작성 가능
- ProGuard 규칙이 설정되어 Release 빌드에서 난독화 문제 없음
- Application 클래스가 등록되어 WorkManager, Notification Channel 초기화 완료

### 현재 프로젝트 상태 (기준점)

| 항목 | 현재 값 |
|------|---------|
| Gradle | 9.3.1 |
| AGP | 9.1.0 |
| Kotlin | 2.2.10 |
| Compose BOM | 2026.02.01 |
| Java Target | 11 |
| minSdk | 28 |
| compileSdk / targetSdk | 36 |
| Gradle Toolchain | JDK 21 (foojay) |

> **참고:** 현재 프로젝트는 Android Studio가 생성한 기본 Compose 템플릿 상태입니다. `MainActivity.kt`에 `Greeting` Composable만 존재하며, 추가 의존성은 없습니다.

---

## 2. 모듈 구조 설계

### 2.1 전체 프로젝트 디렉토리 트리

아래는 모든 Phase를 고려한 **최종 디렉토리 구조**입니다. Phase 1에서는 디렉토리와 빈 파일(또는 최소 스켈레톤)을 생성하고, 각 Phase에서 구현을 채워 넣습니다.

```
AndroidDevicePolicy/
├── app/
│   ├── build.gradle.kts                              # [수정] 전체 의존성 추가
│   ├── proguard-rules.pro                            # [수정] R8 규칙 추가
│   ├── google-services.json                          # [Phase 5+] Firebase 설정 (gitignore 대상)
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml                   # [수정] 컴포넌트 등록
│       │   ├── java/com/placen/androiddevicepolicy/
│       │   │   ├── DPCApplication.kt                 # [Phase 1] Application 클래스
│       │   │   ├── MainActivity.kt                   # [기존] 메인 액티비티
│       │   │   │
│       │   │   ├── receiver/                         # --- BroadcastReceiver ---
│       │   │   │   ├── DPCReceiver.kt                # [Phase 2] DeviceAdminReceiver 구현체
│       │   │   │   │                                 #   - onProfileProvisioningComplete()
│       │   │   │   │                                 #   - onEnabled() / onDisabled()
│       │   │   │   │                                 #   - onLockTaskModeEntering/Exiting()
│       │   │   │   ├── BootReceiver.kt               # [Phase 3] BOOT_COMPLETED 수신
│       │   │   │   │                                 #   - 부팅 시 정책 재적용
│       │   │   │   │                                 #   - WorkManager 작업 재등록 확인
│       │   │   │   └── InstallResultReceiver.kt      # [Phase 4] APK 설치 결과 콜백
│       │   │   │                                     #   - STATUS_SUCCESS / STATUS_FAILURE 처리
│       │   │   │                                     #   - 설치 큐 다음 항목 진행
│       │   │   │
│       │   │   ├── service/                          # --- Service ---
│       │   │   │   ├── PolicyFCMService.kt           # [Phase 6] FirebaseMessagingService
│       │   │   │   │                                 #   - onMessageReceived() 원격 명령 처리
│       │   │   │   │                                 #   - onNewToken() 토큰 갱신 서버 전송
│       │   │   │   └── AppInstallService.kt          # [Phase 4] 포그라운드 서비스
│       │   │   │                                     #   - APK 다운로드 진행률 알림
│       │   │   │                                     #   - 네트워크 중단 시 재시도 로직
│       │   │   │
│       │   │   ├── worker/                           # --- WorkManager Worker ---
│       │   │   │   ├── PolicySyncWorker.kt           # [Phase 3] 주기적 정책 동기화
│       │   │   │   │                                 #   - 서버에서 최신 정책 조회
│       │   │   │   │                                 #   - 해시 비교 후 변경분만 적용
│       │   │   │   │                                 #   - 15분 간격 PeriodicWork
│       │   │   │   └── DeviceStatusReportWorker.kt   # [Phase 3] 기기 상태 주기 보고
│       │   │   │                                     #   - 배터리, 스토리지, 네트워크 상태
│       │   │   │                                     #   - 설치된 앱 목록
│       │   │   │                                     #   - 60분 간격 PeriodicWork
│       │   │   │
│       │   │   ├── policy/                           # --- 정책 관리 ---
│       │   │   │   ├── PolicyManager.kt              # [Phase 3] DevicePolicyManager 래퍼
│       │   │   │   │                                 #   - setPasswordPolicy()
│       │   │   │   │                                 #   - setCameraDisabled()
│       │   │   │   │                                 #   - setLockTaskPackages()
│       │   │   │   │                                 #   - setUserRestriction()
│       │   │   │   │                                 #   - setScreenCaptureDisabled()
│       │   │   │   │                                 #   - setKeyguardDisabledFeatures()
│       │   │   │   ├── PolicyRepository.kt           # [Phase 3] 정책 저장소
│       │   │   │   │                                 #   - DataStore 기반 로컬 캐시
│       │   │   │   │                                 #   - 마지막 적용 정책 해시 관리
│       │   │   │   │                                 #   - 정책 변경 Flow 노출
│       │   │   │   └── model/                        # --- 정책 데이터 모델 ---
│       │   │   │       ├── DevicePolicy.kt           # [Phase 3] 전체 정책 데이터 클래스
│       │   │   │       │                             #   @Serializable data class
│       │   │   │       │                             #   - passwordPolicy, restrictions, apps
│       │   │   │       ├── AppPolicy.kt              # [Phase 3] 앱 관리 정책
│       │   │   │       │                             #   - packageName, versionCode, action
│       │   │   │       │                             #   - downloadUrl, checksum
│       │   │   │       └── DeviceStatus.kt           # [Phase 3] 기기 상태 데이터
│       │   │   │                                     #   - batteryLevel, storageAvailable
│       │   │   │                                     #   - installedApps, networkType
│       │   │   │
│       │   │   ├── installer/                        # --- APK 설치 ---
│       │   │   │   ├── AppInstaller.kt               # [Phase 4] PackageInstaller 래퍼
│       │   │   │   │                                 #   - createSession() / commitSession()
│       │   │   │   │                                 #   - Device Owner 권한으로 사일런트 설치
│       │   │   │   │                                 #   - 설치 전 서명 검증
│       │   │   │   ├── ApkDownloader.kt              # [Phase 4] APK 파일 다운로드
│       │   │   │   │                                 #   - OkHttp 기반 스트리밍 다운로드
│       │   │   │   │                                 #   - 진행률 콜백
│       │   │   │   │                                 #   - SHA-256 체크섬 검증
│       │   │   │   └── InstallQueue.kt               # [Phase 4] 설치 큐 관리
│       │   │   │                                     #   - FIFO 큐로 순차 설치
│       │   │   │                                     #   - 실패 시 재시도 (최대 3회)
│       │   │   │                                     #   - 설치 상태 Flow 노출
│       │   │   │
│       │   │   ├── network/                          # --- 네트워크 ---
│       │   │   │   ├── ApiClient.kt                  # [Phase 3] Retrofit 클라이언트 싱글톤
│       │   │   │   │                                 #   - OkHttpClient 설정 (타임아웃, 인터셉터)
│       │   │   │   │                                 #   - kotlinx-serialization 컨버터
│       │   │   │   │                                 #   - Debug 모드 로깅 인터셉터
│       │   │   │   ├── ApiService.kt                 # [Phase 3] Retrofit 인터페이스
│       │   │   │   │                                 #   - POST /devices/register
│       │   │   │   │                                 #   - GET  /devices/{id}/policy
│       │   │   │   │                                 #   - POST /devices/{id}/status
│       │   │   │   │                                 #   - POST /devices/{id}/token (FCM)
│       │   │   │   ├── AuthInterceptor.kt            # [Phase 3] 인증 헤더 OkHttp 인터셉터
│       │   │   │   │                                 #   - API Key를 Authorization 헤더에 주입
│       │   │   │   │                                 #   - DataStore에서 토큰 읽기
│       │   │   │   └── dto/                          # --- 서버 통신 DTO ---
│       │   │   │       ├── PolicyResponse.kt         # [Phase 3] 서버 정책 응답
│       │   │   │       ├── DeviceRegistrationRequest.kt # [Phase 3] 기기 등록 요청
│       │   │   │       ├── StatusReportRequest.kt    # [Phase 3] 상태 보고 요청
│       │   │   │       └── CommandResponse.kt        # [Phase 6] 원격 명령 응답
│       │   │   │
│       │   │   ├── data/                             # --- 로컬 데이터 ---
│       │   │   │   └── DataStoreManager.kt           # [Phase 3] DataStore Preferences 래퍼
│       │   │   │                                     #   - 디바이스 ID, API Key, 정책 해시
│       │   │   │                                     #   - 프로비저닝 완료 플래그
│       │   │   │                                     #   - Flow 기반 비동기 읽기/쓰기
│       │   │   │
│       │   │   ├── ui/                               # --- UI 계층 ---
│       │   │   │   ├── theme/                        # --- Material 3 테마 ---
│       │   │   │   │   ├── Color.kt                  # [기존] 색상 정의
│       │   │   │   │   ├── Theme.kt                  # [기존] 테마 (light/dark/dynamic)
│       │   │   │   │   └── Type.kt                   # [기존] 타이포그래피
│       │   │   │   ├── navigation/
│       │   │   │   │   └── NavGraph.kt               # [Phase 2] Navigation 그래프
│       │   │   │   │                                 #   - Setup, Dashboard, Policy, AppManage
│       │   │   │   │                                 #   - DeviceInfo 화면 라우팅
│       │   │   │   ├── screen/                       # --- 화면 ---
│       │   │   │   │   ├── SetupScreen.kt            # [Phase 2] 프로비저닝 후 초기 설정
│       │   │   │   │   │                             #   - 서버 URL 입력
│       │   │   │   │   │                             #   - 기기 등록 진행
│       │   │   │   │   │                             #   - 초기 정책 적용 상태 표시
│       │   │   │   │   ├── DashboardScreen.kt        # [Phase 3] 기기 관리 대시보드
│       │   │   │   │   │                             #   - 정책 적용 상태 요약
│       │   │   │   │   │                             #   - 마지막 동기화 시간
│       │   │   │   │   │                             #   - 빠른 액션 버튼
│       │   │   │   │   ├── PolicyScreen.kt           # [Phase 3] 정책 현황 상세
│       │   │   │   │   │                             #   - 적용된 정책 목록
│       │   │   │   │   │                             #   - 각 정책 on/off 상태
│       │   │   │   │   ├── AppManageScreen.kt        # [Phase 4] 앱 관리 화면
│       │   │   │   │   │                             #   - 설치된 앱 목록
│       │   │   │   │   │                             #   - 설치/제거 진행 상태
│       │   │   │   │   └── DeviceInfoScreen.kt       # [Phase 3] 기기 정보 표시
│       │   │   │   │                                 #   - 하드웨어 정보
│       │   │   │   │                                 #   - OS 버전, 보안 패치
│       │   │   │   │                                 #   - 스토리지, 배터리 상태
│       │   │   │   └── component/                    # --- 재사용 컴포넌트 ---
│       │   │   │       ├── PolicyCard.kt             # [Phase 3] 정책 카드 UI
│       │   │   │       ├── StatusIndicator.kt        # [Phase 3] 상태 인디케이터
│       │   │   │       └── LoadingOverlay.kt         # [Phase 2] 로딩 오버레이
│       │   │   │
│       │   │   └── util/                             # --- 유틸리티 ---
│       │   │       ├── Constants.kt                  # [Phase 1] 상수 정의
│       │   │       ├── DeviceIdUtil.kt               # [Phase 1] 기기 고유 ID 생성
│       │   │       ├── ChecksumUtil.kt               # [Phase 4] SHA-256 체크섬 검증
│       │   │       └── NetworkUtil.kt                # [Phase 3] 네트워크 상태 확인
│       │   │
│       │   └── res/
│       │       ├── xml/
│       │       │   └── device_admin.xml              # [Phase 2] Device Admin 정책 XML
│       │       ├── values/
│       │       │   ├── strings.xml                   # [기존 + 수정]
│       │       │   └── themes.xml                    # [기존]
│       │       ├── drawable/                         # [기존]
│       │       └── mipmap-*/                         # [기존]
│       │
│       ├── test/                                     # --- 단위 테스트 ---
│       │   └── java/com/placen/androiddevicepolicy/
│       │       ├── ExampleUnitTest.kt                # [기존]
│       │       ├── policy/
│       │       │   └── PolicyManagerTest.kt          # [Phase 3]
│       │       ├── installer/
│       │       │   └── AppInstallerTest.kt           # [Phase 4]
│       │       └── network/
│       │           └── ApiClientTest.kt              # [Phase 3]
│       │
│       └── androidTest/                              # --- 계측 테스트 ---
│           └── java/com/placen/androiddevicepolicy/
│               ├── ExampleInstrumentedTest.kt        # [기존]
│               └── ProvisioningTest.kt               # [Phase 2]
│
├── gradle/
│   ├── libs.versions.toml                            # [수정] 버전 카탈로그 확장
│   └── wrapper/
│       └── gradle-wrapper.properties                 # Gradle 9.3.1
│
├── build.gradle.kts                                  # [수정] 루트 빌드 파일
├── settings.gradle.kts                               # [확인] 리포지토리 설정
├── gradle.properties                                 # [수정] 빌드 최적화 속성
│
├── scripts/                                          # --- 유틸리티 스크립트 ---
│   ├── generate_qr.py                                # [Phase 5] QR 코드 생성
│   ├── extract_checksum.sh                           # [Phase 5] APK 체크섬 추출
│   └── upload_apk.sh                                 # [Phase 5] APK 업로드
│
└── docs/
    ├── option-b-custom-dpc.md                        # 개요 문서
    └── option-b/
        ├── README.md
        ├── phase-1-project-setup.md                  # << 이 문서 >>
        ├── phase-2-device-admin-receiver.md
        ├── phase-3-policy-management.md
        ├── phase-4-app-installer.md
        ├── phase-5-apk-hosting-qr.md
        ├── phase-6-management-server.md
        └── phase-7-testing.md
```

### 2.2 Phase 1에서 생성할 파일 목록

Phase 1 완료 시 **직접 생성하거나 수정**하는 파일:

| 작업 | 파일 경로 |
|------|-----------|
| 수정 | `gradle/libs.versions.toml` |
| 수정 | `build.gradle.kts` (루트) |
| 수정 | `app/build.gradle.kts` |
| 수정 | `settings.gradle.kts` |
| 수정 | `gradle.properties` |
| 수정 | `app/proguard-rules.pro` |
| 수정 | `app/src/main/AndroidManifest.xml` |
| 생성 | `app/src/main/java/.../DPCApplication.kt` |
| 생성 | `app/src/main/java/.../util/Constants.kt` |
| 생성 | `app/src/main/java/.../util/DeviceIdUtil.kt` |

그 외 디렉토리(`receiver/`, `service/`, `worker/`, `policy/`, `installer/`, `network/`, `data/`, `ui/screen/`, `ui/navigation/`, `ui/component/`)는 빈 디렉토리로 생성하여 구조를 확정합니다.

---

## 3. `gradle/libs.versions.toml` 수정

### 3.1 현재 상태

현재 버전 카탈로그에는 기본 Compose 템플릿 의존성만 정의되어 있습니다:
- Core KTX, Lifecycle, Activity Compose
- Compose BOM 및 UI 라이브러리
- 기본 테스트 (JUnit, Espresso)

### 3.2 수정 후 전체 파일

기존 라이브러리의 alias 이름이 현재 프로젝트의 `app/build.gradle.kts`에서 사용 중인 이름과 일치해야 합니다. 아래는 **기존 alias를 유지**하면서 새 의존성을 추가한 전체 파일입니다.

```toml
[versions]
# === 기존 버전 (현재 프로젝트 값 유지) ===
agp = "9.1.0"
kotlin = "2.2.10"
coreKtx = "1.18.0"
lifecycleRuntimeKtx = "2.10.0"
activityCompose = "1.13.0"
composeBom = "2026.02.01"
junit = "4.13.2"
junitVersion = "1.3.0"
espressoCore = "3.7.0"

# === 추가 버전: 네트워킹 ===
retrofit = "2.11.0"                   # Retrofit HTTP 클라이언트
okhttp = "4.12.0"                     # OkHttp HTTP 엔진
kotlinxSerialization = "1.7.3"        # JSON 직렬화 런타임

# === 추가 버전: 백그라운드 작업 ===
workManager = "2.10.1"                # WorkManager (주기적 동기화)

# === 추가 버전: 로컬 저장소 ===
datastorePreferences = "1.1.6"        # DataStore Preferences

# === 추가 버전: Firebase ===
firebaseBom = "33.8.0"               # Firebase BOM (버전 통합 관리)
googleServices = "4.4.2"             # google-services 플러그인
firebaseCrashlyticsPlugin = "3.0.3"  # Crashlytics Gradle 플러그인

# === 추가 버전: Navigation ===
navigationCompose = "2.9.0"           # Jetpack Navigation Compose

# === 추가 버전: Coroutines ===
coroutines = "1.10.1"                 # Kotlin Coroutines

# === 추가 버전: 테스트 ===
mockk = "1.13.16"                     # MockK (Kotlin 모킹 프레임워크)
turbine = "1.2.0"                     # Turbine (Flow 테스트)


[libraries]
# ============================================================
# 기존 라이브러리 (alias 이름 변경 금지 - build.gradle.kts에서 참조 중)
# ============================================================
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
junit = { group = "junit", name = "junit", version.ref = "junit" }
androidx-junit = { group = "androidx.test.ext", name = "junit", version.ref = "junitVersion" }
androidx-espresso-core = { group = "androidx.test.espresso", name = "espresso-core", version.ref = "espressoCore" }
androidx-lifecycle-runtime-ktx = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx", version.ref = "lifecycleRuntimeKtx" }
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-compose-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-compose-ui-graphics = { group = "androidx.compose.ui", name = "ui-graphics" }
androidx-compose-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-compose-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-compose-ui-test-manifest = { group = "androidx.compose.ui", name = "ui-test-manifest" }
androidx-compose-ui-test-junit4 = { group = "androidx.compose.ui", name = "ui-test-junit4" }
androidx-compose-material3 = { group = "androidx.compose.material3", name = "material3" }

# ============================================================
# 추가 라이브러리: Retrofit + OkHttp (네트워킹)
# ============================================================
# Retrofit: 타입 안전 HTTP 클라이언트
# - retrofit-core: 핵심 라이브러리 (Call, Response, Converter)
# - retrofit-converter-kotlinx-serialization: kotlinx-serialization JSON 변환기
retrofit-core = { group = "com.squareup.retrofit2", name = "retrofit", version.ref = "retrofit" }
retrofit-converter-kotlinx-serialization = { group = "com.squareup.retrofit2", name = "converter-kotlinx-serialization", version.ref = "retrofit" }

# OkHttp: HTTP 엔진 + 로깅 인터셉터
# - okhttp-core: HTTP 클라이언트 (Retrofit 내부 엔진)
# - okhttp-logging: 요청/응답 로깅 (Debug 빌드에서만 사용)
okhttp-core = { group = "com.squareup.okhttp3", name = "okhttp", version.ref = "okhttp" }
okhttp-logging = { group = "com.squareup.okhttp3", name = "logging-interceptor", version.ref = "okhttp" }

# ============================================================
# 추가 라이브러리: kotlinx-serialization (JSON 직렬화)
# ============================================================
# @Serializable 어노테이션 기반 JSON 직렬화/역직렬화
# 장점: Kotlin data class와 자연스럽게 통합, Reflection 없이 동작
kotlinx-serialization-json = { group = "org.jetbrains.kotlinx", name = "kotlinx-serialization-json", version.ref = "kotlinxSerialization" }

# ============================================================
# 추가 라이브러리: WorkManager (백그라운드 작업)
# ============================================================
# 주기적 정책 동기화, 상태 보고에 사용
# 장점: 배터리 최적화 준수, 기기 재부팅 후 자동 재등록
androidx-work-runtime-ktx = { group = "androidx.work", name = "work-runtime-ktx", version.ref = "workManager" }

# ============================================================
# 추가 라이브러리: DataStore Preferences (로컬 저장소)
# ============================================================
# SharedPreferences 대체, 코루틴/Flow 기반 비동기 API
# 용도: 디바이스 ID, API Key, 정책 해시, 프로비저닝 상태 저장
androidx-datastore-preferences = { group = "androidx.datastore", name = "datastore-preferences", version.ref = "datastorePreferences" }

# ============================================================
# 추가 라이브러리: Firebase
# ============================================================
# firebase-bom: Firebase 라이브러리 버전 통합 관리 (platform으로 사용)
# firebase-messaging: FCM 푸시 알림 (원격 명령 수신)
# firebase-analytics: 기본 분석 (FCM 의존성)
# firebase-crashlytics: 크래시 리포트
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebaseBom" }
firebase-messaging = { group = "com.google.firebase", name = "firebase-messaging-ktx" }
firebase-analytics = { group = "com.google.firebase", name = "firebase-analytics-ktx" }
firebase-crashlytics = { group = "com.google.firebase", name = "firebase-crashlytics-ktx" }

# ============================================================
# 추가 라이브러리: Navigation Compose
# ============================================================
# Jetpack Navigation의 Compose 통합
# 용도: 화면 간 라우팅 (Setup -> Dashboard -> Policy 등)
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }

# ============================================================
# 추가 라이브러리: Lifecycle (ViewModel + Compose 통합)
# ============================================================
# lifecycle-viewmodel-compose: ViewModel을 Composable에서 사용
# lifecycle-runtime-compose: collectAsStateWithLifecycle() 등
androidx-lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycleRuntimeKtx" }
androidx-lifecycle-runtime-compose = { group = "androidx.lifecycle", name = "lifecycle-runtime-compose", version.ref = "lifecycleRuntimeKtx" }

# ============================================================
# 추가 라이브러리: Coroutines
# ============================================================
# Android 메인 디스패처 포함 코루틴 라이브러리
kotlinx-coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }

# ============================================================
# 추가 라이브러리: 테스트
# ============================================================
# mockk: Kotlin 전용 모킹 프레임워크 (Mockito 대체)
# turbine: Flow 테스트 유틸리티 (awaitItem, awaitComplete 등)
# coroutines-test: runTest, TestDispatcher
# work-testing: WorkManager TestListenableWorkerBuilder
mockk = { group = "io.mockk", name = "mockk", version.ref = "mockk" }
turbine = { group = "app.cash.turbine", name = "turbine", version.ref = "turbine" }
kotlinx-coroutines-test = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-test", version.ref = "coroutines" }
androidx-work-testing = { group = "androidx.work", name = "work-testing", version.ref = "workManager" }


[bundles]
# ============================================================
# 번들: 함께 사용되는 라이브러리를 그룹화
# ============================================================

# 네트워킹 번들 (Retrofit + OkHttp + JSON)
# 사용: implementation(libs.bundles.networking)
networking = [
    "retrofit-core",
    "retrofit-converter-kotlinx-serialization",
    "okhttp-core",
    "okhttp-logging",
    "kotlinx-serialization-json",
]

# Firebase 번들 (FCM + Analytics + Crashlytics)
# 사용: implementation(libs.bundles.firebase) + platform(libs.firebase.bom)
firebase = [
    "firebase-messaging",
    "firebase-analytics",
    "firebase-crashlytics",
]

# Lifecycle 번들 (Runtime + ViewModel + Compose 통합)
# 사용: implementation(libs.bundles.lifecycle)
lifecycle = [
    "androidx-lifecycle-runtime-ktx",
    "androidx-lifecycle-viewmodel-compose",
    "androidx-lifecycle-runtime-compose",
]

# Compose UI 번들 (UI + Graphics + Preview)
# 사용: implementation(libs.bundles.compose.ui)
compose-ui = [
    "androidx-compose-ui",
    "androidx-compose-ui-graphics",
    "androidx-compose-ui-tooling-preview",
]

# 단위 테스트 번들
# 사용: testImplementation(libs.bundles.testing)
testing = [
    "junit",
    "mockk",
    "turbine",
    "kotlinx-coroutines-test",
    "androidx-work-testing",
]


[plugins]
# === 기존 플러그인 ===
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }

# === 추가 플러그인 ===
# kotlin-serialization: @Serializable 어노테이션 처리 컴파일러 플러그인
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }

# google-services: google-services.json 처리 (Firebase 필수)
google-services = { id = "com.google.gms.google-services", version.ref = "googleServices" }

# firebase-crashlytics: Crashlytics 심볼 업로드 및 매핑 파일 처리
firebase-crashlytics = { id = "com.google.firebase.crashlytics", version.ref = "firebaseCrashlyticsPlugin" }
```

### 3.3 변경 요약

| 카테고리 | 추가 항목 수 | 세부 내용 |
|----------|-------------|-----------|
| `[versions]` | +11 | retrofit, okhttp, kotlinxSerialization, workManager, datastorePreferences, firebaseBom, googleServices, firebaseCrashlyticsPlugin, navigationCompose, coroutines, mockk, turbine |
| `[libraries]` | +18 | 네트워킹 4개, JSON 1개, WorkManager 1개, DataStore 1개, Firebase 4개, Navigation 1개, Lifecycle 2개, Coroutines 1개, 테스트 4개 |
| `[bundles]` | +5 | networking, firebase, lifecycle, compose-ui, testing |
| `[plugins]` | +3 | kotlin-serialization, google-services, firebase-crashlytics |

---

## 4. `app/build.gradle.kts` 전체

### 4.1 현재 상태와 변경점

| 영역 | 변경 내용 |
|------|-----------|
| `plugins {}` | `kotlin-serialization` 추가, `google-services`/`firebase-crashlytics` 주석 추가 |
| `android.defaultConfig` | `buildConfigField` 추가 (서버 URL) |
| `android.buildTypes` | `debug` 빌드 타입 추가, `release`에 `isShrinkResources` 추가 |
| `android.signingConfigs` | `release` 서명 설정 추가 |
| `android.compileOptions` | Java 11 유지 (기존과 동일) |
| `android.buildFeatures` | `buildConfig = true` 추가 |
| `android.packaging` | META-INF 중복 제외 |
| `dependencies {}` | 네트워킹, WorkManager, DataStore, Navigation, Coroutines, 테스트 의존성 추가 |

### 4.2 전체 파일

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.kotlin.serialization)
    // Firebase 사용 시 아래 두 줄의 주석을 해제하세요.
    // google-services.json 파일이 app/ 디렉토리에 있어야 합니다.
    // alias(libs.plugins.google.services)
    // alias(libs.plugins.firebase.crashlytics)
}

android {
    namespace = "com.placen.androiddevicepolicy"
    compileSdk {
        version = release(36) {
            minorApiLevel = 1
        }
    }

    defaultConfig {
        applicationId = "com.placen.androiddevicepolicy"
        minSdk = 28
        targetSdk = 36
        versionCode = 1
        versionName = "1.0.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"

        // ── BuildConfig 필드: 환경별 서버 URL ──
        // Release 기본값 (프로덕션 서버)
        buildConfigField("String", "API_BASE_URL", "\"https://your-server.com/api/\"")
        buildConfigField("String", "APK_DOWNLOAD_BASE_URL", "\"https://your-bucket.s3.amazonaws.com/apk/\"")
    }

    // ── 서명 설정 ──
    // Release 빌드 시 사용할 키스토어 설정
    // local.properties에서 읽거나, CI/CD에서 환경변수로 주입
    signingConfigs {
        create("release") {
            val props = project.rootProject.file("local.properties")
            if (props.exists()) {
                val localProperties = java.util.Properties()
                localProperties.load(props.inputStream())
                storeFile = file(localProperties.getProperty("RELEASE_STORE_FILE", "release-keystore.jks"))
                storePassword = localProperties.getProperty("RELEASE_STORE_PASSWORD", "")
                keyAlias = localProperties.getProperty("RELEASE_KEY_ALIAS", "")
                keyPassword = localProperties.getProperty("RELEASE_KEY_PASSWORD", "")
            }
        }
    }

    buildTypes {
        debug {
            isMinifyEnabled = false
            // 개발 환경에서는 로컬 서버 또는 에뮬레이터 호스트를 사용
            buildConfigField("String", "API_BASE_URL", "\"http://10.0.2.2:3000/api/\"")
            buildConfigField("String", "APK_DOWNLOAD_BASE_URL", "\"http://10.0.2.2:3000/apk/\"")
        }
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            signingConfig = signingConfigs.getByName("release")
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
    }

    buildFeatures {
        compose = true
        buildConfig = true  // BuildConfig.API_BASE_URL 등 사용을 위해 활성화
    }

    packaging {
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
            excludes += "/META-INF/INDEX.LIST"
            excludes += "/META-INF/DEPENDENCIES"
        }
    }
}

dependencies {
    // ════════════════════════════════════════════
    // Core Android
    // ════════════════════════════════════════════
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.activity.compose)

    // ════════════════════════════════════════════
    // Lifecycle (Runtime + ViewModel + Compose 통합)
    // ════════════════════════════════════════════
    // - lifecycle-runtime-ktx: lifecycleScope, repeatOnLifecycle
    // - lifecycle-viewmodel-compose: viewModel() Composable 함수
    // - lifecycle-runtime-compose: collectAsStateWithLifecycle()
    implementation(libs.bundles.lifecycle)

    // ════════════════════════════════════════════
    // Jetpack Compose + Material 3
    // ════════════════════════════════════════════
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.bundles.compose.ui)
    implementation(libs.androidx.compose.material3)

    // ════════════════════════════════════════════
    // Navigation Compose
    // ════════════════════════════════════════════
    // 화면 간 라우팅: Setup -> Dashboard -> Policy -> AppManage -> DeviceInfo
    implementation(libs.androidx.navigation.compose)

    // ════════════════════════════════════════════
    // 네트워킹 (Retrofit + OkHttp + kotlinx-serialization)
    // ════════════════════════════════════════════
    // - retrofit-core: HTTP 클라이언트
    // - retrofit-converter-kotlinx-serialization: JSON 변환기
    // - okhttp-core: HTTP 엔진 (연결 풀링, 타임아웃)
    // - okhttp-logging: Debug 모드 요청/응답 로깅
    // - kotlinx-serialization-json: @Serializable JSON 처리
    implementation(libs.bundles.networking)

    // ════════════════════════════════════════════
    // 백그라운드 작업 (WorkManager)
    // ════════════════════════════════════════════
    // - PolicySyncWorker: 15분 간격 정책 동기화
    // - DeviceStatusReportWorker: 60분 간격 상태 보고
    implementation(libs.androidx.work.runtime.ktx)

    // ════════════════════════════════════════════
    // 로컬 저장소 (DataStore Preferences)
    // ════════════════════════════════════════════
    // SharedPreferences 대체. 코루틴/Flow 기반 비동기 API.
    // 저장 대상: deviceId, apiKey, policyHash, isProvisioned
    implementation(libs.androidx.datastore.preferences)

    // ════════════════════════════════════════════
    // Firebase (FCM + Crashlytics)
    // ════════════════════════════════════════════
    // Firebase를 사용하려면:
    // 1. Firebase Console에서 프로젝트 생성
    // 2. google-services.json을 app/ 디렉토리에 배치
    // 3. 위의 plugins 블록에서 google-services, firebase-crashlytics 주석 해제
    // 4. 아래 3줄의 주석을 해제
    // implementation(platform(libs.firebase.bom))
    // implementation(libs.bundles.firebase)

    // ════════════════════════════════════════════
    // Coroutines
    // ════════════════════════════════════════════
    implementation(libs.kotlinx.coroutines.android)

    // ════════════════════════════════════════════
    // 단위 테스트
    // ════════════════════════════════════════════
    // - junit: JUnit 4 프레임워크
    // - mockk: Kotlin 모킹 (DevicePolicyManager 모킹 등)
    // - turbine: Flow 테스트 (PolicyRepository Flow 검증)
    // - coroutines-test: runTest, TestDispatcher
    // - work-testing: WorkManager Worker 단위 테스트
    testImplementation(libs.bundles.testing)

    // ════════════════════════════════════════════
    // Android 계측 테스트 (Instrumented Tests)
    // ════════════════════════════════════════════
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
    androidTestImplementation(platform(libs.androidx.compose.bom))
    androidTestImplementation(libs.androidx.compose.ui.test.junit4)

    // ════════════════════════════════════════════
    // Debug 전용 (Compose Preview, UI 테스트 매니페스트)
    // ════════════════════════════════════════════
    debugImplementation(libs.androidx.compose.ui.tooling)
    debugImplementation(libs.androidx.compose.ui.test.manifest)
}
```

### 4.3 `buildConfigField` 사용법

`BuildConfig`는 빌드 타입별로 다른 값을 주입할 수 있습니다:

```kotlin
// 코드에서 사용 예시
val baseUrl = BuildConfig.API_BASE_URL
// Debug 빌드:   "http://10.0.2.2:3000/api/"
// Release 빌드: "https://your-server.com/api/"
```

> **주의:** `buildConfig = true`가 `buildFeatures`에 설정되어 있어야 `BuildConfig` 클래스가 생성됩니다. AGP 9.x에서는 기본값이 `false`이므로 반드시 명시해야 합니다.

### 4.4 서명 설정 (`local.properties`)

Release 빌드용 서명 키 정보를 `local.properties`에 추가합니다 (Git에 커밋하지 않음):

```properties
# local.properties (gitignore 대상)
RELEASE_STORE_FILE=keystore/release-keystore.jks
RELEASE_STORE_PASSWORD=your_store_password
RELEASE_KEY_ALIAS=your_key_alias
RELEASE_KEY_PASSWORD=your_key_password
```

---

## 5. `settings.gradle.kts` 수정사항

### 5.1 현재 상태

현재 `settings.gradle.kts`는 이미 적절하게 구성되어 있습니다:
- `google()`, `mavenCentral()`, `gradlePluginPortal()` 리포지토리 등록
- `dependencyResolutionManagement`로 프로젝트 수준 리포지토리 관리
- foojay toolchain resolver 플러그인 등록

### 5.2 수정 필요 여부

**수정 불필요.** 현재 설정이 Phase 1의 모든 의존성을 해결할 수 있습니다.

다만, 향후 Gradle 9.x 마이그레이션 시 `dependencyResolutionManagement`가 `dependencyResolution`으로 변경될 수 있으므로 참고합니다.

```kotlin
// 현재 (Gradle 9.3.1에서 정상 동작)
pluginManagement {
    repositories {
        google {
            content {
                includeGroupByRegex("com\\.android.*")
                includeGroupByRegex("com\\.google.*")
                includeGroupByRegex("androidx.*")
            }
        }
        mavenCentral()
        gradlePluginPortal()
    }
}
plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "AndroidDevicePolicy"
include(":app")
```

> **참고:** `google()` 리포지토리에는 Firebase, AndroidX, Google Play Services 등 모든 Google 라이브러리가 포함되어 있으므로 추가 리포지토리는 불필요합니다.

---

## 6. 루트 `build.gradle.kts` 수정사항

### 6.1 현재 상태

```kotlin
// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.compose) apply false
}
```

### 6.2 수정 후

새로 추가한 플러그인을 루트에도 `apply false`로 선언해야 합니다:

```kotlin
// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.compose) apply false
    alias(libs.plugins.kotlin.serialization) apply false
    // Firebase 사용 시 아래 주석 해제
    // alias(libs.plugins.google.services) apply false
    // alias(libs.plugins.firebase.crashlytics) apply false
}
```

> **이유:** Gradle 버전 카탈로그의 플러그인은 루트 `build.gradle.kts`에서 `apply false`로 먼저 선언한 뒤, 서브 모듈에서 `apply` 하는 패턴을 따릅니다. 루트에서 선언하지 않으면 서브 모듈에서 플러그인 해석 오류가 발생할 수 있습니다.

---

## 7. `gradle.properties` 수정사항

### 7.1 현재 상태

```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
kotlin.code.style=official
```

### 7.2 수정 후

```properties
# Project-wide Gradle settings.
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8

# Kotlin 코드 스타일
kotlin.code.style=official

# 병렬 빌드 활성화 (빌드 속도 향상)
org.gradle.parallel=true

# 빌드 캐시 활성화
org.gradle.caching=true

# AndroidX 사용 (필수)
android.useAndroidX=true

# 비전이적 R 클래스 (빌드 속도 향상, 네임스페이스 충돌 방지)
android.nonTransitiveRClass=true
```

### 7.3 각 속성 설명

| 속성 | 설명 | 효과 |
|------|------|------|
| `org.gradle.parallel=true` | 독립된 모듈을 병렬로 빌드 | 멀티 모듈 시 빌드 시간 단축 |
| `org.gradle.caching=true` | 빌드 캐시 활성화 | 변경 없는 태스크 스킵으로 재빌드 가속 |
| `android.useAndroidX=true` | AndroidX 라이브러리 사용 | Support Library 대신 AndroidX 사용 |
| `android.nonTransitiveRClass=true` | R 클래스에 해당 모듈 리소스만 포함 | 네임스페이스 충돌 방지, 빌드 속도 향상 |

---

## 8. ProGuard/R8 규칙

### 8.1 개요

R8은 Release 빌드에서 코드 축소(shrinking), 난독화(obfuscation), 최적화(optimization)를 수행합니다. 아래 규칙은 런타임에 리플렉션이나 동적 참조가 필요한 클래스를 보호합니다.

### 8.2 `app/proguard-rules.pro` 전체

```proguard
# ═══════════════════════════════════════════════════════════════
# Custom DPC (com.placen.androiddevicepolicy) ProGuard/R8 Rules
# ═══════════════════════════════════════════════════════════════
# 이 파일은 Release 빌드에서 R8 컴파일러가 참조합니다.
# isMinifyEnabled = true, isShrinkResources = true 일 때 적용됩니다.


# ─────────────────────────────────────────────
# 1. DeviceAdminReceiver (절대 제거/난독화 금지)
# ─────────────────────────────────────────────
# AndroidManifest.xml에서 android:name으로 직접 참조하는 컴포넌트.
# R8이 "사용되지 않음"으로 판단하여 제거할 수 있으므로 명시적으로 보호합니다.
-keep class com.placen.androiddevicepolicy.receiver.DPCReceiver { *; }
-keep class com.placen.androiddevicepolicy.receiver.BootReceiver { *; }
-keep class com.placen.androiddevicepolicy.receiver.InstallResultReceiver { *; }


# ─────────────────────────────────────────────
# 2. Service 클래스
# ─────────────────────────────────────────────
# Manifest에서 참조하는 Service 클래스도 보호합니다.
-keep class com.placen.androiddevicepolicy.service.PolicyFCMService { *; }
-keep class com.placen.androiddevicepolicy.service.AppInstallService { *; }


# ─────────────────────────────────────────────
# 3. WorkManager Worker 클래스
# ─────────────────────────────────────────────
# WorkManager는 리플렉션으로 Worker 클래스를 인스턴스화합니다.
# 클래스 이름이 변경되면 WorkManager가 Worker를 찾지 못합니다.
-keep class com.placen.androiddevicepolicy.worker.PolicySyncWorker { *; }
-keep class com.placen.androiddevicepolicy.worker.DeviceStatusReportWorker { *; }


# ─────────────────────────────────────────────
# 4. kotlinx-serialization
# ─────────────────────────────────────────────
# @Serializable 어노테이션이 붙은 data class는 컴파일러가 생성한
# $$serializer 클래스와 Companion 객체를 사용합니다.
# 이들이 난독화되면 직렬화/역직렬화가 실패합니다.

# 어노테이션 및 내부 클래스 정보 유지
-keepattributes *Annotation*, InnerClasses
-dontnote kotlinx.serialization.AnnotationsKt

# kotlinx.serialization 내부 클래스 보호
-keepclassmembers class kotlinx.serialization.json.** {
    *** Companion;
}
-keepclasseswithmembers class kotlinx.serialization.json.** {
    kotlinx.serialization.KSerializer serializer(...);
}

# 프로젝트 내 @Serializable 클래스 (policy/model 패키지)
-keep,includedescriptorclasses class com.placen.androiddevicepolicy.policy.model.**$$serializer { *; }
-keepclassmembers class com.placen.androiddevicepolicy.policy.model.** {
    *** Companion;
}
-keepclasseswithmembers class com.placen.androiddevicepolicy.policy.model.** {
    kotlinx.serialization.KSerializer serializer(...);
}

# 프로젝트 내 @Serializable 클래스 (network/dto 패키지)
-keep,includedescriptorclasses class com.placen.androiddevicepolicy.network.dto.**$$serializer { *; }
-keepclassmembers class com.placen.androiddevicepolicy.network.dto.** {
    *** Companion;
}
-keepclasseswithmembers class com.placen.androiddevicepolicy.network.dto.** {
    kotlinx.serialization.KSerializer serializer(...);
}


# ─────────────────────────────────────────────
# 5. Retrofit
# ─────────────────────────────────────────────
# Retrofit은 인터페이스의 어노테이션(@GET, @POST 등)을 리플렉션으로 읽습니다.
# 인터페이스 메서드의 어노테이션이 제거되면 API 호출이 실패합니다.

-dontwarn retrofit2.**
-keep class retrofit2.** { *; }
-keepattributes Signature
-keepattributes Exceptions

# Retrofit 인터페이스의 어노테이션 메서드 보호
-keepclassmembers,allowobfuscation interface * {
    @retrofit2.http.* <methods>;
}

# Retrofit의 Call, Response 등 제네릭 타입 정보 유지
-keepattributes MethodParameters

# Retrofit이 내부적으로 사용하는 Kotlin suspend 함수 어댑터
-dontwarn retrofit2.KotlinExtensions
-dontwarn retrofit2.KotlinExtensions$*
-if interface * { @retrofit2.http.* <methods>; }
-keep,allowobfuscation interface <1>


# ─────────────────────────────────────────────
# 6. OkHttp
# ─────────────────────────────────────────────
# OkHttp은 내부적으로 Java 리플렉션을 사용합니다.
# 특히 Platform 클래스의 플랫폼 감지 로직이 난독화에 취약합니다.

-dontwarn okhttp3.**
-dontwarn okio.**
-keep class okhttp3.** { *; }
-keep interface okhttp3.** { *; }

# OkHttp의 내부 플랫폼 감지
-dontwarn org.conscrypt.**
-dontwarn org.bouncycastle.**
-dontwarn org.openjsse.**


# ─────────────────────────────────────────────
# 7. Firebase (사용 시)
# ─────────────────────────────────────────────
# Firebase SDK는 자체 ProGuard 규칙을 포함하지만,
# 안전을 위해 추가합니다.
-keep class com.google.firebase.** { *; }
-dontwarn com.google.firebase.**
-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**


# ─────────────────────────────────────────────
# 8. Jetpack Compose
# ─────────────────────────────────────────────
# Compose 관련 규칙은 AGP/Compose 컴파일러가 자동으로 생성하지만,
# 사용자 정의 Composable이 리플렉션으로 참조되는 경우를 대비합니다.
-dontwarn androidx.compose.**


# ─────────────────────────────────────────────
# 9. Kotlin Coroutines
# ─────────────────────────────────────────────
# 코루틴 디버깅 에이전트 관련 경고 억제
-dontwarn kotlinx.coroutines.**
-keepclassmembers class kotlinx.coroutines.** {
    volatile <fields>;
}


# ─────────────────────────────────────────────
# 10. 일반 규칙
# ─────────────────────────────────────────────
# 스택 트레이스에서 원본 파일명과 줄 번호를 유지합니다.
# Crashlytics에서 크래시 위치를 정확히 파악하기 위해 필수입니다.
-keepattributes SourceFile,LineNumberTable

# 난독화된 스택 트레이스에서 파일명을 "SourceFile"로 표시
-renamesourcefileattribute SourceFile

# Enum 클래스 보호 (values(), valueOf() 메서드)
-keepclassmembers enum * {
    public static **[] values();
    public static ** valueOf(java.lang.String);
}

# Parcelable 구현 보호
-keepclassmembers class * implements android.os.Parcelable {
    public static final ** CREATOR;
}
```

### 8.3 규칙 적용 우선순위

R8은 다음 순서로 규칙을 적용합니다:

1. AGP 기본 규칙 (`proguard-android-optimize.txt`)
2. 라이브러리 내장 규칙 (AAR의 `consumer-rules.pro`)
3. 프로젝트 규칙 (`app/proguard-rules.pro`) -- 이 파일

> **팁:** Release 빌드 후 `app/build/outputs/mapping/release/mapping.txt`에서 난독화 매핑을 확인할 수 있습니다. Firebase Crashlytics에 이 파일을 업로드하면 크래시 스택 트레이스를 원본 코드로 역매핑할 수 있습니다.

---

## 9. Application 클래스 (`DPCApplication.kt`)

### 9.1 역할

| 역할 | 설명 |
|------|------|
| WorkManager 초기화 | 커스텀 `Configuration`으로 로깅 레벨 설정 |
| 알림 채널 생성 | Android 8.0+ (API 26+) 필수, 3개 채널 생성 |
| 전역 초기화 | 앱 프로세스 시작 시 한 번만 실행되는 초기화 로직 |

### 9.2 전체 코드

파일 위치: `app/src/main/java/com/placen/androiddevicepolicy/DPCApplication.kt`

```kotlin
package com.placen.androiddevicepolicy

import android.app.Application
import android.app.NotificationChannel
import android.app.NotificationManager
import android.content.Context
import android.util.Log
import androidx.work.Configuration

/**
 * Custom DPC Application 클래스.
 *
 * 역할:
 * 1. WorkManager 커스텀 초기화 (Configuration.Provider 구현)
 * 2. 알림 채널 생성 (정책 동기화, 앱 설치, 기기 명령)
 *
 * AndroidManifest.xml에 반드시 등록해야 합니다:
 * ```xml
 * <application
 *     android:name=".DPCApplication"
 *     ... >
 * ```
 *
 * 또한 AndroidManifest.xml에서 기본 WorkManager 초기화를 비활성화해야 합니다:
 * ```xml
 * <provider
 *     android:name="androidx.startup.InitializationProvider"
 *     android:authorities="${applicationId}.androidx-startup"
 *     android:exported="false"
 *     tools:node="merge">
 *     <meta-data
 *         android:name="androidx.work.WorkManagerInitializer"
 *         android:value="androidx.startup"
 *         tools:node="remove" />
 * </provider>
 * ```
 */
class DPCApplication : Application(), Configuration.Provider {

    companion object {
        private const val TAG = "DPCApplication"

        // ── 알림 채널 ID ──
        /** 정책 동기화 진행 상태 알림 (낮은 중요도) */
        const val CHANNEL_POLICY_SYNC = "policy_sync"

        /** 앱 다운로드/설치 진행률 알림 (기본 중요도) */
        const val CHANNEL_APP_INSTALL = "app_install"

        /** 원격 기기 명령 수신 알림 (높은 중요도) */
        const val CHANNEL_DEVICE_COMMAND = "device_command"
    }

    override fun onCreate() {
        super.onCreate()
        Log.d(TAG, "DPCApplication onCreate - 초기화 시작")
        createNotificationChannels()
        Log.d(TAG, "DPCApplication onCreate - 초기화 완료")
    }

    /**
     * WorkManager 커스텀 설정.
     *
     * [Configuration.Provider]를 구현하면 WorkManager가 자동으로 이 설정을 사용합니다.
     * AndroidManifest.xml에서 기본 WorkManagerInitializer를 제거해야 합니다.
     *
     * Debug 빌드에서는 DEBUG 레벨, Release 빌드에서는 INFO 레벨로 로깅합니다.
     */
    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setMinimumLoggingLevel(
                if (BuildConfig.DEBUG) Log.DEBUG else Log.INFO
            )
            .build()

    /**
     * 알림 채널을 생성합니다.
     *
     * Android 8.0 (API 26) 이상에서는 알림을 표시하려면
     * 반드시 NotificationChannel을 먼저 생성해야 합니다.
     * minSdk가 28이므로 버전 체크 없이 바로 호출합니다.
     *
     * 채널 목록:
     * - [CHANNEL_POLICY_SYNC]: 정책 동기화 상태 (IMPORTANCE_LOW - 소리 없음)
     * - [CHANNEL_APP_INSTALL]: 앱 설치 진행 (IMPORTANCE_DEFAULT - 소리 있음)
     * - [CHANNEL_DEVICE_COMMAND]: 원격 명령 (IMPORTANCE_HIGH - 헤드업 알림)
     */
    private fun createNotificationChannels() {
        val manager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

        val channels = listOf(
            NotificationChannel(
                CHANNEL_POLICY_SYNC,
                "정책 동기화",
                NotificationManager.IMPORTANCE_LOW
            ).apply {
                description = "정책 동기화 상태 알림"
            },

            NotificationChannel(
                CHANNEL_APP_INSTALL,
                "앱 설치",
                NotificationManager.IMPORTANCE_DEFAULT
            ).apply {
                description = "앱 다운로드 및 설치 진행 상황"
            },

            NotificationChannel(
                CHANNEL_DEVICE_COMMAND,
                "기기 명령",
                NotificationManager.IMPORTANCE_HIGH
            ).apply {
                description = "원격 기기 명령 알림 (잠금, 초기화 등)"
            }
        )

        channels.forEach { channel ->
            manager.createNotificationChannel(channel)
            Log.d(TAG, "알림 채널 생성: ${channel.id} (${channel.name})")
        }
    }
}
```

### 9.3 AndroidManifest.xml 수정사항

`DPCApplication`을 등록하고, WorkManager 기본 초기화를 비활성화합니다:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application
        android:name=".DPCApplication"
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.AndroidDevicePolicy"
        tools:targetApi="36">

        <!-- MainActivity -->
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.AndroidDevicePolicy">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- WorkManager 기본 초기화 비활성화 -->
        <!-- DPCApplication에서 Configuration.Provider로 커스텀 초기화합니다 -->
        <provider
            android:name="androidx.startup.InitializationProvider"
            android:authorities="${applicationId}.androidx-startup"
            android:exported="false"
            tools:node="merge">
            <meta-data
                android:name="androidx.work.WorkManagerInitializer"
                android:value="androidx.startup"
                tools:node="remove" />
        </provider>

    </application>
</manifest>
```

> **주의:** `android:allowBackup="false"`로 설정합니다. MDM 앱은 보안상 백업을 허용하지 않아야 합니다. 정책 데이터나 API 키가 백업을 통해 다른 기기로 이동하면 보안 문제가 발생할 수 있습니다.

---

## 10. `Constants.kt` 상수 정의

파일 위치: `app/src/main/java/com/placen/androiddevicepolicy/util/Constants.kt`

```kotlin
package com.placen.androiddevicepolicy.util

import com.placen.androiddevicepolicy.BuildConfig

/**
 * 앱 전체에서 사용하는 상수를 정의합니다.
 *
 * 카테고리별로 구분하여 관리합니다:
 * - 서버 URL: BuildConfig에서 빌드 타입별 주입
 * - WorkManager 태그: Worker 식별 및 취소에 사용
 * - DataStore 키: 로컬 저장소 키 문자열
 * - 동기화 간격: 주기적 작업 시간 설정
 * - 앱 설치: 다운로드/설치 관련 설정값
 * - FCM 명령 타입: 원격 명령 식별자
 */
object Constants {

    // ═══════════════════════════════════════
    // 서버 URL (BuildConfig에서 빌드 타입별 주입)
    // ═══════════════════════════════════════

    /** 관리 서버 REST API 기본 URL */
    val API_BASE_URL: String = BuildConfig.API_BASE_URL

    /** APK 파일 다운로드 기본 URL */
    val APK_DOWNLOAD_BASE_URL: String = BuildConfig.APK_DOWNLOAD_BASE_URL

    // ═══════════════════════════════════════
    // WorkManager 태그
    // ═══════════════════════════════════════
    // Worker를 고유하게 식별하여 상태 조회, 취소 등에 사용

    /** 정책 동기화 Worker 고유 태그 */
    const val WORK_POLICY_SYNC = "policy_sync_work"

    /** 기기 상태 보고 Worker 고유 태그 */
    const val WORK_STATUS_REPORT = "status_report_work"

    // ═══════════════════════════════════════
    // DataStore 키
    // ═══════════════════════════════════════
    // DataStore Preferences에서 사용하는 키 문자열

    /** DataStore 파일명 */
    const val DATASTORE_NAME = "dpc_preferences"

    /** 기기 고유 ID (Android ID 또는 생성된 UUID) */
    const val KEY_DEVICE_ID = "device_id"

    /** 서버 인증용 API Key */
    const val KEY_API_KEY = "api_key"

    /** 마지막으로 적용한 정책의 SHA-256 해시 (변경 감지용) */
    const val KEY_LAST_POLICY_HASH = "last_policy_hash"

    /** 프로비저닝 완료 여부 (true/false) */
    const val KEY_IS_PROVISIONED = "is_provisioned"

    /** 서버에 기기 등록 완료 여부 */
    const val KEY_SERVER_REGISTERED = "server_registered"

    /** FCM 토큰 (서버에 전송 완료 여부 추적용) */
    const val KEY_FCM_TOKEN_SYNCED = "fcm_token_synced"

    // ═══════════════════════════════════════
    // 동기화 간격 (분 단위)
    // ═══════════════════════════════════════
    // WorkManager PeriodicWorkRequest의 repeatInterval

    /** 정책 동기화 주기: 15분 (WorkManager 최소값) */
    const val POLICY_SYNC_INTERVAL_MINUTES = 15L

    /** 기기 상태 보고 주기: 60분 */
    const val STATUS_REPORT_INTERVAL_MINUTES = 60L

    // ═══════════════════════════════════════
    // 앱 설치 관련 설정
    // ═══════════════════════════════════════

    /** APK 다운로드 타임아웃 (초) */
    const val APK_DOWNLOAD_TIMEOUT_SECONDS = 300L

    /** 다운로드 실패 시 최대 재시도 횟수 */
    const val MAX_DOWNLOAD_RETRY_COUNT = 3

    /** 앱 설치 진행 알림 ID */
    const val INSTALL_NOTIFICATION_ID = 1001

    /** 정책 동기화 알림 ID */
    const val POLICY_SYNC_NOTIFICATION_ID = 1002

    /** 기기 명령 알림 ID */
    const val DEVICE_COMMAND_NOTIFICATION_ID = 1003

    /** APK 다운로드 스트리밍 버퍼 크기 (바이트) */
    const val DOWNLOAD_BUFFER_SIZE = 8192

    // ═══════════════════════════════════════
    // FCM 명령 타입
    // ═══════════════════════════════════════
    // 서버에서 FCM 푸시로 전송하는 명령 식별자
    // data 페이로드의 "command" 키 값으로 사용

    /** 즉시 정책 동기화 트리거 */
    const val CMD_SYNC_POLICY = "SYNC_POLICY"

    /** 기기 즉시 잠금 */
    const val CMD_LOCK_DEVICE = "LOCK"

    /** 기기 공장 초기화 (wipe) */
    const val CMD_WIPE_DEVICE = "WIPE"

    /** 기기 재부팅 (Device Owner 권한 필요) */
    const val CMD_REBOOT_DEVICE = "REBOOT"

    /** 특정 앱 사일런트 설치 */
    const val CMD_INSTALL_APP = "INSTALL_APP"

    /** 특정 앱 사일런트 제거 */
    const val CMD_UNINSTALL_APP = "UNINSTALL_APP"

    /** 키오스크(Lock Task) 모드 진입 */
    const val CMD_SET_KIOSK = "SET_KIOSK"

    /** 키오스크 모드 해제 */
    const val CMD_EXIT_KIOSK = "EXIT_KIOSK"

    /** 비밀번호 강제 변경 */
    const val CMD_RESET_PASSWORD = "RESET_PASSWORD"

    // ═══════════════════════════════════════
    // 네트워크 설정
    // ═══════════════════════════════════════

    /** OkHttp 연결 타임아웃 (초) */
    const val NETWORK_CONNECT_TIMEOUT_SECONDS = 30L

    /** OkHttp 읽기 타임아웃 (초) */
    const val NETWORK_READ_TIMEOUT_SECONDS = 30L

    /** OkHttp 쓰기 타임아웃 (초) */
    const val NETWORK_WRITE_TIMEOUT_SECONDS = 30L
}
```

---

## 11. `DeviceIdUtil.kt` 유틸리티

파일 위치: `app/src/main/java/com/placen/androiddevicepolicy/util/DeviceIdUtil.kt`

```kotlin
package com.placen.androiddevicepolicy.util

import android.annotation.SuppressLint
import android.content.Context
import android.os.Build
import android.provider.Settings
import java.util.UUID

/**
 * 기기 고유 ID 생성 및 기기 정보 수집 유틸리티.
 *
 * ## ID 생성 전략
 *
 * 1. **Android ID** (기본): `Settings.Secure.ANDROID_ID`
 *    - 기기 + 앱 서명 조합으로 고유값 생성 (Android 8.0+)
 *    - 공장 초기화 시 변경됨 (MDM에서는 재프로비저닝이므로 문제 없음)
 *
 * 2. **UUID** (폴백): `UUID.randomUUID()`
 *    - Android ID를 사용할 수 없는 경우
 *    - SharedPreferences에 저장하여 일관성 유지
 *
 * ## 사용 예시
 *
 * ```kotlin
 * val deviceId = DeviceIdUtil.getDeviceId(context)
 * val info = DeviceIdUtil.getDeviceInfo()
 * ```
 */
object DeviceIdUtil {

    private const val PREFS_NAME = "device_id_prefs"
    private const val KEY_UUID = "uuid"

    // Android ID의 알려진 더미 값 (일부 에뮬레이터/저가 기기에서 반환)
    private const val DUMMY_ANDROID_ID = "9774d56d682e549c"

    /**
     * 기기 고유 ID를 반환합니다.
     *
     * @param context Application 또는 Activity Context
     * @return 기기 고유 식별자 문자열
     *
     * @throws SecurityException 일부 기기에서 Settings.Secure 접근 불가 시
     */
    @SuppressLint("HardwareIds")
    fun getDeviceId(context: Context): String {
        // 1차 시도: Android ID
        val androidId = try {
            Settings.Secure.getString(
                context.contentResolver,
                Settings.Secure.ANDROID_ID
            )
        } catch (e: Exception) {
            null
        }

        // Android ID가 유효하면 사용
        if (!androidId.isNullOrEmpty() && androidId != DUMMY_ANDROID_ID) {
            return androidId
        }

        // 2차 시도: 저장된 UUID 또는 새로 생성
        val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        return prefs.getString(KEY_UUID, null) ?: UUID.randomUUID().toString().also {
            prefs.edit().putString(KEY_UUID, it).apply()
        }
    }

    /**
     * 기기 하드웨어 및 소프트웨어 정보를 수집합니다.
     *
     * 서버에 기기 등록 시, 상태 보고 시 함께 전송합니다.
     *
     * @return 기기 정보 키-값 맵
     *
     * 반환 예시:
     * ```
     * {
     *   "manufacturer": "samsung",
     *   "model": "SM-G998N",
     *   "brand": "samsung",
     *   "device": "p3s",
     *   "product": "p3sks",
     *   "androidVersion": "14",
     *   "sdkVersion": "34",
     *   "buildId": "UP1A.231005.007",
     *   "securityPatch": "2024-01-01",
     *   "hardware": "exynos2100",
     *   "bootloader": "G998NKSS7GXA2"
     * }
     * ```
     */
    fun getDeviceInfo(): Map<String, String> = buildMap {
        put("manufacturer", Build.MANUFACTURER)
        put("model", Build.MODEL)
        put("brand", Build.BRAND)
        put("device", Build.DEVICE)
        put("product", Build.PRODUCT)
        put("androidVersion", Build.VERSION.RELEASE)
        put("sdkVersion", Build.VERSION.SDK_INT.toString())
        put("buildId", Build.ID)
        put("securityPatch", Build.VERSION.SECURITY_PATCH)
        put("hardware", Build.HARDWARE)
        put("bootloader", Build.BOOTLOADER)
        put("display", Build.DISPLAY)
        put("fingerprint", Build.FINGERPRINT)
    }

    /**
     * 기기 정보를 사람이 읽기 쉬운 문자열로 반환합니다.
     *
     * 디버깅 및 로깅 용도.
     *
     * @return "Samsung SM-G998N (Android 14, API 34)" 형식
     */
    fun getDeviceInfoString(): String {
        return "${Build.MANUFACTURER} ${Build.MODEL} (Android ${Build.VERSION.RELEASE}, API ${Build.VERSION.SDK_INT})"
    }
}
```

---

## 12. 패키지 구조 컨벤션

### 12.1 명명 규칙

| 유형 | 규칙 | 예시 |
|------|------|------|
| 패키지 | 소문자, 단어 구분 없음 | `com.placen.androiddevicepolicy.policy` |
| 클래스 | PascalCase | `PolicyManager`, `DPCReceiver` |
| 인터페이스 | PascalCase, 접두사 없음 | `ApiService` (~~IApiService~~ 사용 금지) |
| 함수 | camelCase | `applyPolicy()`, `getDeviceId()` |
| 상수 | SCREAMING_SNAKE_CASE | `POLICY_SYNC_INTERVAL_MINUTES` |
| 파일명 | 클래스명과 동일 | `PolicyManager.kt` |
| 데이터 클래스 | 용도에 맞는 접미사 | `DevicePolicy`, `PolicyResponse`, `StatusReportRequest` |
| Composable 함수 | PascalCase (컨벤션) | `DashboardScreen()`, `PolicyCard()` |

### 12.2 패키지별 역할과 책임

#### `receiver/` -- BroadcastReceiver 계층

| 파일 | 역할 | 의존 대상 | 생성 Phase |
|------|------|-----------|-----------|
| `DPCReceiver.kt` | DeviceAdminReceiver 구현. 프로비저닝 완료, 관리자 활성화/비활성화, Lock Task 모드 콜백을 처리합니다. | `policy/`, `worker/` | Phase 2 |
| `BootReceiver.kt` | `BOOT_COMPLETED` 인텐트를 수신하여 부팅 시 정책을 재적용하고 WorkManager 작업이 등록되어 있는지 확인합니다. | `policy/`, `worker/` | Phase 3 |
| `InstallResultReceiver.kt` | `PackageInstaller`의 설치 결과 인텐트를 수신합니다. 성공/실패에 따라 다음 설치 큐 항목을 진행합니다. | `installer/` | Phase 4 |

#### `service/` -- Service 계층

| 파일 | 역할 | 의존 대상 | 생성 Phase |
|------|------|-----------|-----------|
| `PolicyFCMService.kt` | `FirebaseMessagingService` 확장. FCM 데이터 메시지를 수신하여 명령 타입에 따라 정책 동기화, 기기 잠금, 앱 설치 등을 트리거합니다. | `policy/`, `installer/`, `util/` | Phase 6 |
| `AppInstallService.kt` | 포그라운드 서비스. APK 다운로드 진행률을 알림으로 표시하고, 네트워크 중단 시 재시도합니다. | `installer/`, `network/` | Phase 4 |

#### `worker/` -- WorkManager Worker 계층

| 파일 | 역할 | 의존 대상 | 생성 Phase |
|------|------|-----------|-----------|
| `PolicySyncWorker.kt` | 15분 간격으로 서버에서 최신 정책을 조회하고, 해시 비교 후 변경분만 `PolicyManager`를 통해 적용합니다. | `network/`, `policy/`, `data/` | Phase 3 |
| `DeviceStatusReportWorker.kt` | 60분 간격으로 기기 상태(배터리, 스토리지, 설치된 앱 목록, 네트워크)를 수집하여 서버에 보고합니다. | `network/`, `util/` | Phase 3 |

#### `policy/` -- 정책 관리 계층

| 파일 | 역할 | 의존 대상 | 생성 Phase |
|------|------|-----------|-----------|
| `PolicyManager.kt` | `DevicePolicyManager` API를 래핑하여 비밀번호 정책, 카메라 비활성화, Lock Task, 사용자 제한 등을 적용/해제합니다. | `policy/model/` | Phase 3 |
| `PolicyRepository.kt` | DataStore 기반 정책 캐시 저장소. 마지막 적용 정책 해시를 관리하고, 정책 변경 사항을 Flow로 노출합니다. | `policy/model/`, `data/` | Phase 3 |
| `model/DevicePolicy.kt` | `@Serializable` 전체 정책 데이터 클래스. 비밀번호 정책, 제한사항, 앱 정책 등을 포함합니다. | 없음 (순수 데이터) | Phase 3 |
| `model/AppPolicy.kt` | `@Serializable` 앱 관리 정책. 패키지명, 버전, 다운로드 URL, 체크섬, 액션(INSTALL/UNINSTALL) 등. | 없음 (순수 데이터) | Phase 3 |
| `model/DeviceStatus.kt` | `@Serializable` 기기 상태 데이터. 배터리, 스토리지, 네트워크, 설치된 앱 목록 등. | 없음 (순수 데이터) | Phase 3 |

#### `installer/` -- APK 설치 계층

| 파일 | 역할 | 의존 대상 | 생성 Phase |
|------|------|-----------|-----------|
| `AppInstaller.kt` | `PackageInstaller` API를 래핑하여 Device Owner 권한으로 사일런트 설치를 수행합니다. 세션 생성, 스트림 쓰기, 커밋을 캡슐화합니다. | `util/` | Phase 4 |
| `ApkDownloader.kt` | OkHttp 기반 APK 다운로드. 스트리밍 방식으로 메모리 효율적 다운로드, 진행률 콜백, SHA-256 검증을 제공합니다. | `network/`, `util/` | Phase 4 |
| `InstallQueue.kt` | FIFO 큐로 APK 설치를 순차 처리합니다. 동시 설치를 방지하고, 실패 시 최대 3회 재시도합니다. 설치 상태를 Flow로 노출합니다. | `installer/` 내부 | Phase 4 |

#### `network/` -- 네트워크 계층

| 파일 | 역할 | 의존 대상 | 생성 Phase |
|------|------|-----------|-----------|
| `ApiClient.kt` | Retrofit 인스턴스를 생성하는 싱글톤 객체. OkHttpClient 설정(타임아웃, 인터셉터, 로깅), kotlinx-serialization 컨버터를 구성합니다. | `network/dto/` | Phase 3 |
| `ApiService.kt` | Retrofit 인터페이스. 서버 REST API 엔드포인트를 Kotlin suspend 함수로 정의합니다. | `network/dto/` | Phase 3 |
| `AuthInterceptor.kt` | OkHttp `Interceptor` 구현. 모든 요청에 `Authorization: Bearer {apiKey}` 헤더를 자동 추가합니다. | `data/` | Phase 3 |
| `dto/PolicyResponse.kt` | `@Serializable` 서버 정책 응답 DTO. | 없음 (순수 데이터) | Phase 3 |
| `dto/DeviceRegistrationRequest.kt` | `@Serializable` 기기 등록 요청 DTO. 디바이스 ID, 기기 정보, FCM 토큰 포함. | 없음 (순수 데이터) | Phase 3 |
| `dto/StatusReportRequest.kt` | `@Serializable` 기기 상태 보고 요청 DTO. | 없음 (순수 데이터) | Phase 3 |
| `dto/CommandResponse.kt` | `@Serializable` 원격 명령 응답 DTO. | 없음 (순수 데이터) | Phase 6 |

#### `data/` -- 로컬 데이터 계층

| 파일 | 역할 | 의존 대상 | 생성 Phase |
|------|------|-----------|-----------|
| `DataStoreManager.kt` | DataStore Preferences 래퍼. 디바이스 ID, API Key, 정책 해시, 프로비저닝 상태를 Flow 기반으로 읽고 씁니다. | `util/Constants` | Phase 3 |

#### `ui/` -- UI 계층

| 디렉토리/파일 | 역할 | 의존 대상 | 생성 Phase |
|--------------|------|-----------|-----------|
| `theme/Color.kt`, `Theme.kt`, `Type.kt` | Material 3 테마 정의. 기존 파일 유지. | 없음 | 기존 |
| `navigation/NavGraph.kt` | Navigation 그래프. 화면 간 라우팅을 정의합니다. | `ui/screen/` | Phase 2 |
| `screen/SetupScreen.kt` | 프로비저닝 후 초기 설정 화면. 서버 등록, 초기 정책 적용. | `policy/`, `network/` | Phase 2 |
| `screen/DashboardScreen.kt` | 메인 대시보드. 정책 요약, 마지막 동기화 시간, 빠른 액션. | `policy/` | Phase 3 |
| `screen/PolicyScreen.kt` | 적용된 정책 목록 상세 보기. | `policy/` | Phase 3 |
| `screen/AppManageScreen.kt` | 설치된 앱 목록, 설치/제거 상태. | `installer/` | Phase 4 |
| `screen/DeviceInfoScreen.kt` | 기기 하드웨어/소프트웨어 정보 표시. | `util/` | Phase 3 |
| `component/PolicyCard.kt` | 정책 카드 Composable. | 없음 | Phase 3 |
| `component/StatusIndicator.kt` | 동기화 상태 인디케이터. | 없음 | Phase 3 |
| `component/LoadingOverlay.kt` | 로딩 오버레이 Composable. | 없음 | Phase 2 |

#### `util/` -- 유틸리티 계층

| 파일 | 역할 | 의존 대상 | 생성 Phase |
|------|------|-----------|-----------|
| `Constants.kt` | 앱 전체 상수 정의 (서버 URL, 키, 간격 등). | `BuildConfig` | Phase 1 |
| `DeviceIdUtil.kt` | 기기 고유 ID 생성 및 기기 정보 수집. | 없음 | Phase 1 |
| `ChecksumUtil.kt` | SHA-256 체크섬 계산 및 검증. APK 무결성 확인. | 없음 | Phase 4 |
| `NetworkUtil.kt` | 네트워크 연결 상태 확인 (Wi-Fi, 셀룰러, 오프라인). | 없음 | Phase 3 |

### 12.3 의존성 방향 다이어그램

```
┌─────────────────────────────────────────────────────────────┐
│                        UI 계층                               │
│                                                             │
│   ui/screen/  ──────────────> ui/component/                 │
│       │                          │                          │
│       ├─── ui/navigation/        │                          │
│       │                          │                          │
└───────┼──────────────────────────┼──────────────────────────┘
        │                          │
        ▼                          ▼
┌─────────────────────────────────────────────────────────────┐
│                     비즈니스 로직 계층                         │
│                                                             │
│   policy/PolicyManager ◄──── policy/PolicyRepository        │
│       │                          │                          │
│       ▼                          ▼                          │
│   policy/model/ (순수 데이터)   data/DataStoreManager        │
│                                                             │
│   installer/AppInstaller ◄── installer/InstallQueue         │
│       │                          │                          │
│       ▼                          ▼                          │
│   installer/ApkDownloader ──> network/ApiClient             │
│                                  │                          │
│                                  ▼                          │
│                             network/ApiService              │
│                                  │                          │
│                                  ▼                          │
│                             network/dto/ (순수 데이터)       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
        ▲                          ▲
        │                          │
┌───────┼──────────────────────────┼──────────────────────────┐
│       │       인프라 계층         │                          │
│                                                             │
│   worker/PolicySyncWorker ───> network/, policy/            │
│   worker/DeviceStatusReportWorker ───> network/, util/      │
│                                                             │
│   receiver/DPCReceiver ──────> policy/, worker/             │
│   receiver/BootReceiver ─────> policy/, worker/             │
│   receiver/InstallResultReceiver ──> installer/             │
│                                                             │
│   service/PolicyFCMService ──> policy/, installer/          │
│   service/AppInstallService ─> installer/, network/         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│                     기반 계층                                 │
│                                                             │
│   util/Constants       (다른 패키지에 의존하지 않음)          │
│   util/DeviceIdUtil    (다른 패키지에 의존하지 않음)          │
│   util/ChecksumUtil    (다른 패키지에 의존하지 않음)          │
│   util/NetworkUtil     (다른 패키지에 의존하지 않음)          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 12.4 핵심 규칙

1. **단방향 의존성:** 상위 계층은 하위 계층에만 의존합니다. 하위 계층이 상위 계층을 참조하지 않습니다.
2. **순수 데이터 격리:** `policy/model/`과 `network/dto/`는 어디에도 의존하지 않는 순수 Kotlin 데이터 클래스입니다.
3. **util/ 독립성:** `util/` 패키지는 Android 프레임워크 API만 사용하며, 프로젝트 내 다른 패키지에 의존하지 않습니다.
4. **UI 관심사 분리:** `ui/screen/`은 비즈니스 로직을 직접 실행하지 않고, `PolicyManager`, `InstallerQueue` 등을 통해 위임합니다.

---

## 13. Gradle 동기화 및 빌드 확인

### 13.1 변경 후 확인 절차

Phase 1의 모든 파일 수정을 완료한 후, 아래 순서로 빌드를 확인합니다:

```bash
# 1단계: Gradle 의존성 새로고침 및 동기화
./gradlew --refresh-dependencies

# 2단계: Kotlin 컴파일 확인
# 모든 의존성이 올바르게 해결되는지 확인
./gradlew :app:compileDebugKotlin

# 3단계: 린트 체크
./gradlew :app:lintDebug

# 4단계: 단위 테스트 실행
./gradlew :app:testDebugUnitTest

# 5단계: Debug APK 빌드
./gradlew :app:assembleDebug

# 6단계: Release APK 빌드 (서명 설정 완료 후)
./gradlew :app:assembleRelease
```

### 13.2 예상 빌드 산출물

```
app/build/outputs/apk/
├── debug/
│   └── app-debug.apk                    # Debug APK (~5MB)
└── release/
    └── app-release.apk                  # Release APK (~3MB, 축소됨)

app/build/outputs/mapping/
└── release/
    └── mapping.txt                      # R8 난독화 매핑 파일
```

### 13.3 흔한 문제 해결

| 문제 | 원인 | 해결 |
|------|------|------|
| `Unresolved reference: serialization` | kotlin-serialization 플러그인 미적용 | `app/build.gradle.kts`에 `alias(libs.plugins.kotlin.serialization)` 확인 |
| `Could not resolve firebase-bom` | google() 리포지토리 누락 | `settings.gradle.kts`에 `google()` 리포지토리 확인 |
| `Duplicate class found` | BOM 버전 충돌 | `firebase-bom`을 `platform()`으로 사용 확인 |
| `Namespace not specified` | AGP 8+ namespace 필수 | `android { namespace = "..." }` 확인 |
| `JVM target compatibility` | Kotlin/Java 버전 불일치 | `jvmTarget`과 `sourceCompatibility` 일치 확인 (둘 다 11) |
| `BuildConfig not found` | `buildConfig = true` 미설정 | `buildFeatures { buildConfig = true }` 확인 |
| `Cannot access class BuildConfig` | 패키지 import 누락 | `import com.placen.androiddevicepolicy.BuildConfig` 추가 |
| `WorkManager already initialized` | 기본 초기화 미비활성화 | AndroidManifest.xml에서 `WorkManagerInitializer` 제거 확인 |
| `Plugin not found: kotlin-serialization` | 루트 build.gradle.kts에 선언 누락 | 루트에 `alias(libs.plugins.kotlin.serialization) apply false` 추가 |
| `R8 error: missing class` | ProGuard keep 규칙 누락 | `proguard-rules.pro`에 해당 클래스 keep 규칙 추가 |

### 13.4 디렉토리 생성 스크립트

Phase 1 작업 시 모든 패키지 디렉토리를 한 번에 생성하는 스크립트:

```bash
#!/bin/bash
# Phase 1: 패키지 디렉토리 구조 생성 스크립트

BASE_DIR="app/src/main/java/com/placen/androiddevicepolicy"

# 패키지 디렉토리 생성
mkdir -p "$BASE_DIR/receiver"
mkdir -p "$BASE_DIR/service"
mkdir -p "$BASE_DIR/worker"
mkdir -p "$BASE_DIR/policy/model"
mkdir -p "$BASE_DIR/installer"
mkdir -p "$BASE_DIR/network/dto"
mkdir -p "$BASE_DIR/data"
mkdir -p "$BASE_DIR/ui/theme"       # 이미 존재
mkdir -p "$BASE_DIR/ui/navigation"
mkdir -p "$BASE_DIR/ui/screen"
mkdir -p "$BASE_DIR/ui/component"
mkdir -p "$BASE_DIR/util"

# 리소스 디렉토리
mkdir -p "app/src/main/res/xml"

# 테스트 디렉토리
TEST_DIR="app/src/test/java/com/placen/androiddevicepolicy"
mkdir -p "$TEST_DIR/policy"
mkdir -p "$TEST_DIR/installer"
mkdir -p "$TEST_DIR/network"

# 스크립트 디렉토리
mkdir -p "scripts"

echo "디렉토리 구조 생성 완료!"
```

---

## 14. 완료 체크리스트

Phase 1이 완료되었는지 확인하는 체크리스트입니다. 모든 항목이 체크되어야 Phase 2로 진행할 수 있습니다.

### 빌드 설정

- [ ] `gradle/libs.versions.toml`에 모든 버전, 라이브러리, 번들, 플러그인 추가
- [ ] `build.gradle.kts` (루트)에 `kotlin-serialization` 플러그인 `apply false` 추가
- [ ] `app/build.gradle.kts`에 `kotlin-serialization` 플러그인 적용
- [ ] `app/build.gradle.kts`에 모든 의존성 추가 (번들 포함)
- [ ] `app/build.gradle.kts`에 `buildConfig = true` 설정
- [ ] `app/build.gradle.kts`에 `buildConfigField` (API_BASE_URL, APK_DOWNLOAD_BASE_URL) 추가
- [ ] `app/build.gradle.kts`에 `signingConfigs` 설정 추가
- [ ] `app/build.gradle.kts`에 Release 빌드 타입 `isMinifyEnabled = true`, `isShrinkResources = true` 설정
- [ ] `gradle.properties`에 병렬 빌드, 캐시, AndroidX, nonTransitiveRClass 속성 추가

### 코드 파일

- [ ] `DPCApplication.kt` 생성 (WorkManager 초기화, 알림 채널 생성)
- [ ] `Constants.kt` 생성 (서버 URL, WorkManager 태그, DataStore 키, FCM 명령 등)
- [ ] `DeviceIdUtil.kt` 생성 (기기 ID 생성, 기기 정보 수집)

### Manifest

- [ ] `AndroidManifest.xml`에 `android:name=".DPCApplication"` 등록
- [ ] `AndroidManifest.xml`에 `android:allowBackup="false"` 설정
- [ ] `AndroidManifest.xml`에 WorkManager 기본 초기화 비활성화 `<provider>` 추가

### ProGuard

- [ ] `proguard-rules.pro`에 DeviceAdminReceiver keep 규칙 추가
- [ ] `proguard-rules.pro`에 Service, Worker keep 규칙 추가
- [ ] `proguard-rules.pro`에 kotlinx-serialization keep 규칙 추가
- [ ] `proguard-rules.pro`에 Retrofit keep 규칙 추가
- [ ] `proguard-rules.pro`에 OkHttp keep 규칙 추가
- [ ] `proguard-rules.pro`에 스택 트레이스 보존 규칙 추가

### 디렉토리 구조

- [ ] `receiver/`, `service/`, `worker/` 디렉토리 생성
- [ ] `policy/`, `policy/model/` 디렉토리 생성
- [ ] `installer/` 디렉토리 생성
- [ ] `network/`, `network/dto/` 디렉토리 생성
- [ ] `data/` 디렉토리 생성
- [ ] `ui/navigation/`, `ui/screen/`, `ui/component/` 디렉토리 생성
- [ ] `util/` 디렉토리 생성
- [ ] `res/xml/` 디렉토리 생성

### 빌드 확인

- [ ] `./gradlew :app:compileDebugKotlin` 성공
- [ ] `./gradlew :app:assembleDebug` APK 생성 확인
- [ ] `./gradlew :app:lintDebug` 심각한 오류 없음
- [ ] Git 커밋: `"Phase 1: 프로젝트 구조 설계 및 의존성 추가"`

---

> **이전:** [README (개요)](./README.md)  
> **다음:** [Phase 2: DeviceAdminReceiver 구현](./phase-2-device-admin-receiver.md)
