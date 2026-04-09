# Option B: Custom DPC (Device Policy Controller) 구현 가이드

---

## 1. 개요

이 문서는 Android Enterprise MDM(Mobile Device Management) 솔루션을 **Custom DPC(Device Policy Controller)** 방식으로 구현하는 전체 가이드입니다.

### Custom DPC란?

Custom DPC는 Google의 Android Management API(AMAPI)를 사용하지 않고, **DevicePolicyManager API를 직접 호출하는 자체 DPC 앱**을 개발하여 기기를 관리하는 방식입니다. 앱은 공장 초기화된 기기에서 QR 코드 프로비저닝을 통해 설치되며, **Device Owner** 권한을 획득하여 기기 전체를 제어합니다.

### 왜 Custom DPC인가?

- Google 서버에 **의존하지 않으므로** 오프라인/폐쇄망 환경에서도 동작합니다.
- Android Management API의 **Permissible Usage 제한**을 받지 않습니다.
- 관리 기기 수에 대한 **라이선스 비용이 없습니다.**
- Play Store가 필요 없으며, **S3 또는 GitHub Releases**에서 APK를 직접 다운로드하여 설치합니다.
- 원하는 정책과 기능만 선택적으로 구현하여 **경량화된 MDM**을 만들 수 있습니다.

### 패키지 정보

| 항목 | 값 |
|---|---|
| 패키지명 | `com.placen.androiddevicepolicy` |
| 언어 | Kotlin 2.2.10 |
| UI 프레임워크 | Jetpack Compose + Material 3 |
| minSdk | 28 (Android 9.0 Pie) |
| targetSdk | 36 |
| 빌드 시스템 | Gradle Kotlin DSL |
| AGP 버전 | 9.1.0 |
| Kotlin 버전 | 2.2.10 |

---

## 2. 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         관리자 영역 (Admin Zone)                         │
│                                                                         │
│  ┌─────────────────┐      ┌─────────────────┐      ┌────────────────┐  │
│  │   웹 관리 콘솔   │─────>│   백엔드 서버    │─────>│  FCM (Firebase)│  │
│  │   (React/Vue)   │<─────│   (REST API)    │      │  Cloud         │  │
│  │                 │      │                 │      │  Messaging     │  │
│  │  - 정책 설정     │      │  - 기기 등록     │      │                │  │
│  │  - 기기 목록     │      │  - 정책 CRUD    │      │  - 정책 푸시    │  │
│  │  - 상태 모니터링  │      │  - 상태 수집     │      │  - 명령 전달    │  │
│  └─────────────────┘      └────────┬────────┘      └───────┬────────┘  │
│                                    │                        │           │
│  ┌─────────────────┐               │                        │           │
│  │  APK 호스팅      │               │  ※ 관리 서버는         │           │
│  │                 │               │    선택 사항입니다.      │           │
│  │  - GitHub       │               │    서버 없이 앱 내부    │           │
│  │    Releases     │               │    하드코딩 정책으로    │           │
│  │  - AWS S3       │               │    운영 가능합니다.     │           │
│  │  - Firebase     │               │                        │           │
│  │    Hosting      │               │                        │           │
│  └────────┬────────┘               │                        │           │
└───────────┼────────────────────────┼────────────────────────┼───────────┘
            │ HTTPS                  │ HTTPS                  │ Push
            │ APK Download           │ REST API               │ Notification
            │                        │                        │
┌───────────┼────────────────────────┼────────────────────────┼───────────┐
│           ▼                        ▼                        ▼           │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                Custom DPC 앱 (Device Owner)                      │   │
│  │                                                                  │   │
│  │  ┌───────────────┐  ┌────────────────┐  ┌───────────────────┐   │   │
│  │  │ DPCReceiver   │  │ PolicyManager  │  │ PolicySyncWorker  │   │   │
│  │  │               │  │                │  │                   │   │   │
│  │  │ DeviceAdmin   │  │ DevicePolicy   │  │ WorkManager 기반  │   │   │
│  │  │ Receiver 구현  │  │ Manager API    │  │ 주기적 정책 동기화 │   │   │
│  │  │               │  │ 래퍼 클래스     │  │                   │   │   │
│  │  │ - onEnabled() │  │               │  │ - 서버 → 기기     │   │   │
│  │  │ - onDisabled()│  │ - 비밀번호     │  │ - 기기 → 서버     │   │   │
│  │  │ - onProfile   │  │ - 카메라/USB   │  │ - 상태 보고       │   │   │
│  │  │   Provisioning│  │ - 네트워크     │  │                   │   │   │
│  │  │   Complete()  │  │ - 키오스크     │  │                   │   │   │
│  │  └───────────────┘  └────────────────┘  └───────────────────┘   │   │
│  │                                                                  │   │
│  │  ┌───────────────┐  ┌────────────────┐  ┌───────────────────┐   │   │
│  │  │ AppInstaller  │  │ PolicyFCM      │  │ PolicyRepository  │   │   │
│  │  │               │  │ Service        │  │                   │   │   │
│  │  │ PackageInstall│  │                │  │ DataStore 기반    │   │   │
│  │  │ er API 활용   │  │ FCM Push 수신  │  │ 로컬 정책 캐시    │   │   │
│  │  │               │  │ 후 정책 갱신   │  │                   │   │   │
│  │  │ - APK 다운로드 │  │ 또는 명령 실행  │  │ - 정책 저장/로드  │   │   │
│  │  │ - 사일런트    │  │               │  │ - 오프라인 지원   │   │   │
│  │  │   설치/제거   │  │               │  │ - 변경 감지       │   │   │
│  │  └───────────────┘  └────────────────┘  └───────────────────┘   │   │
│  │                                                                  │   │
│  │  ┌───────────────┐  ┌────────────────┐                          │   │
│  │  │ AdminScreen   │  │ StatusReporter │                          │   │
│  │  │ (Compose UI)  │  │                │                          │   │
│  │  │               │  │ 기기 상태를     │                          │   │
│  │  │ 관리자 전용   │  │ 서버에 주기적   │                          │   │
│  │  │ 설정/상태     │  │ 보고            │                          │   │
│  │  │ 화면          │  │                │                          │   │
│  │  └───────────────┘  └────────────────┘                          │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│                            ▼ DevicePolicyManager API                    │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                       Android OS                                  │   │
│  │                                                                   │   │
│  │  - 비밀번호 정책 강제              - 앱 설치/제거 제어            │   │
│  │  - 카메라/USB/화면캡처 제한        - 키오스크(Lock Task) 모드     │   │
│  │  - Wi-Fi/VPN 네트워크 설정         - 시스템 업데이트 정책         │   │
│  │  - 기기 잠금/초기화/재부팅          - 사용자 제한 설정            │   │
│  │  - 블루투스/NFC 제어               - APN 설정                    │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                        Android 기기                                      │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 전체 흐름

### 프로비저닝 및 운영 흐름

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  공장    │    │  환영    │    │  QR 코드  │    │  APK     │    │  Device  │
│  초기화  │───>│  화면에서 │───>│  스캔    │───>│  다운로드 │───>│  Owner   │
│          │    │  7번 탭  │    │          │    │  + 설치  │    │  등록    │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └────┬─────┘
                                                                     │
                ┌──────────┐    ┌──────────┐    ┌──────────┐         │
                │  원격    │    │  추가 앱  │    │  초기    │         │
                │  관리    │<───│  사일런트 │<───│  정책    │<────────┘
                │  시작    │    │  설치     │    │  적용    │
                └──────────┘    └──────────┘    └──────────┘
```

아래는 각 단계를 상세히 설명합니다:

1. **공장 초기화 (Factory Reset)**
   - 기기를 공장 초기화하여 초기 설정 마법사(Setup Wizard)로 진입합니다.
   - 이미 사용 중인 기기는 설정 > 일반 > 초기화에서 수행합니다.

2. **QR 코드 프로비저닝 진입**
   - 환영 화면(Welcome Screen)에서 **빈 공간을 연속으로 7번 탭**합니다.
   - QR 코드 리더가 활성화됩니다.

3. **QR 코드 스캔**
   - QR 코드에는 DPC 앱의 다운로드 URL, 패키지명, 체크섬 등 프로비저닝 정보가 JSON 형태로 인코딩되어 있습니다.
   - QR 코드 JSON 예시:
     ```json
     {
       "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
         "com.placen.androiddevicepolicy/.receiver.DPCReceiver",
       "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
         "https://github.com/.../releases/download/v1.0.0/app-release.apk",
       "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
         "Base64UrlSafeEncodedSHA256ChecksumHere",
       "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true,
       "android.app.extra.PROVISIONING_WIFI_SSID": "Office-WiFi",
       "android.app.extra.PROVISIONING_WIFI_PASSWORD": "wifi-password"
     }
     ```

4. **APK 다운로드 및 설치**
   - Android OS가 QR 코드의 URL에서 APK를 다운로드합니다.
   - 체크섬을 검증한 후 자동으로 설치합니다.
   - APK는 GitHub Releases 또는 AWS S3 등 **공개 HTTPS URL**에 호스팅되어 있어야 합니다.

5. **Device Owner 등록**
   - 설치된 DPC 앱이 자동으로 Device Owner로 등록됩니다.
   - `DPCReceiver.onProfileProvisioningComplete()`가 호출됩니다.
   - 이 시점부터 DevicePolicyManager API의 모든 기능을 사용할 수 있습니다.

6. **초기 정책 적용**
   - Device Owner 등록 직후 `PolicyManager`가 사전 정의된 정책을 적용합니다.
   - 비밀번호 요구 사항, 카메라 비활성화, USB 제한 등 기본 보안 정책을 설정합니다.
   - 서버가 있는 경우 서버에서 정책을 가져와 적용합니다.

7. **추가 앱 사일런트 설치**
   - `AppInstaller`가 업무용 앱을 사일런트(무음) 설치합니다.
   - Device Owner 권한으로 사용자 동의 없이 APK를 설치/제거할 수 있습니다.
   - PackageInstaller API를 사용하여 세션 기반 설치를 수행합니다.

8. **원격 관리 시작**
   - `PolicySyncWorker`가 WorkManager를 통해 주기적으로 서버와 동기화합니다.
   - FCM Push를 통해 실시간 정책 변경 명령을 수신합니다.
   - `StatusReporter`가 기기 상태(배터리, 네트워크, 설치된 앱 등)를 서버에 보고합니다.

---

## 4. Phase 별 문서 인덱스

| Phase | 문서 | 주요 내용 | 핵심 산출물 |
|-------|------|-----------|-------------|
| Phase 1 | [프로젝트 구조 설계](./phase-1-project-setup.md) | 모듈 구성, 의존성 설정, 패키지 구조 설계, Gradle 빌드 구성 | 빌드 가능한 프로젝트 골격 |
| Phase 2 | [DeviceAdminReceiver 구현](./phase-2-device-admin-receiver.md) | AndroidManifest 설정, DPCReceiver 구현, device_admin_receiver.xml, 프로비저닝 처리 | QR 코드로 Device Owner 등록 가능 |
| Phase 3 | [정책 관리 구현](./phase-3-policy-management.md) | PolicyManager 래퍼, 정책 동기화, DataStore 캐싱, PolicySyncWorker | 비밀번호/카메라/키오스크 등 정책 적용 |
| Phase 4 | [추가 앱 설치 구현](./phase-4-app-installer.md) | PackageInstaller API, APK 다운로드, 설치 큐 관리, 설치 상태 추적 | 사일런트 앱 설치/제거 기능 |
| Phase 5 | [APK 호스팅 및 QR 코드 생성](./phase-5-apk-hosting-qr.md) | APK 서명, GitHub Releases/S3 배포, QR 코드 JSON 생성, CI/CD 파이프라인 | 프로비저닝 가능한 QR 코드 |
| Phase 6 | [자체 관리 서버 (선택)](./phase-6-management-server.md) | REST API 설계, FCM 연동, 웹 관리 콘솔, DB 스키마, 기기 등록/인증 | 원격 정책 관리 및 모니터링 시스템 |
| Phase 7 | [통합 테스트 및 디버깅](./phase-7-testing.md) | E2E 테스트 시나리오, adb 디버깅, 에뮬레이터 테스트, 프로덕션 체크리스트 | 검증 완료된 MDM 솔루션 |

---

## 5. 구현 일정 (예상)

### 전체 타임라인

| Phase | 내용 | 예상 기간 | 누적 기간 |
|-------|------|-----------|-----------|
| Phase 1 | 프로젝트 구조 설계 및 초기 설정 | 1일 | 1일 |
| Phase 2 | DeviceAdminReceiver 구현 및 프로비저닝 | 2~3일 | 3~4일 |
| Phase 3 | 정책 관리 (PolicyManager, 동기화, 캐싱) | 3~5일 | 6~9일 |
| Phase 4 | 사일런트 앱 설치 (다운로드, 설치, 큐 관리) | 2~3일 | 8~12일 |
| Phase 5 | APK 호스팅 및 QR 코드 생성 (서명, CI/CD) | 2~3일 | 10~15일 |
| Phase 6 | 자체 관리 서버 구축 **(선택)** | 1~2주 | 3~4주 |
| Phase 7 | 통합 테스트 및 디버깅 | 3~5일 | 4~5주 |
| **총 합계** | | | **약 4~6주** |

### 주차별 로드맵

```
Week 1  ──── Phase 1 (프로젝트 설정) + Phase 2 (DeviceAdminReceiver)
              └─ 첫 QR 코드 프로비저닝 테스트 목표

Week 2  ──── Phase 3 (정책 관리) 시작 + 진행
              └─ 핵심 정책(비밀번호, 카메라, 키오스크) 적용 확인

Week 3  ──── Phase 3 완료 + Phase 4 (앱 설치)
              └─ 사일런트 앱 설치/제거 동작 확인

Week 4  ──── Phase 5 (APK 호스팅 & QR) + 첫 E2E 프로비저닝 테스트
              └─ 실제 기기에서 QR → Device Owner → 정책 적용 → 앱 설치 전체 흐름 확인

Week 5~6 ─── Phase 6 (관리 서버) [선택]
              └─ REST API, FCM 연동, 웹 콘솔 구축

Week 6  ──── Phase 7 (통합 테스트)
              └─ 다양한 기기/OS 버전에서 안정성 검증
```

> **참고:** 관리 서버(Phase 6) 없이 앱 내부 하드코딩 정책만 사용하는 경우, Phase 6을 건너뛸 수 있으며 총 기간은 약 **3~4주**로 단축됩니다.

---

## 6. Android 12+ 제한 사항

Android 12(API 31) 이상에서 Custom DPC에 영향을 미치는 변경 사항과 대응 방안입니다.

### Deprecated API 및 대체 방법

| Deprecated API | 시점 | 대체 API | 비고 |
|----------------|------|----------|------|
| `setPasswordQuality()` | API 31 deprecated | `setRequiredPasswordComplexity()` | 복잡도 상수: `PASSWORD_COMPLEXITY_HIGH`, `MEDIUM`, `LOW`, `NONE` |
| `resetPassword()` | API 26 deprecated | `resetPasswordWithToken()` | 사전에 `setResetPasswordToken()`으로 토큰 설정 필요 |
| `setStorageEncryption()` | API 31 deprecated | 불필요 (Android 10+ 기본 암호화) | `isStorageEncrypted()` 확인만 수행 |
| `setCameraDisabled()` | 정상 동작 | - | Device Owner에서는 여전히 정상 동작 |
| `addUserRestriction()` | 정상 동작 | - | 대부분의 UserRestriction은 여전히 유효 |

### Android 12+ 주요 변경 사항

| 변경 사항 | 영향 | 대응 방안 |
|-----------|------|-----------|
| Custom DPC deprecation 선언 | Google이 AMAPI 전환을 공식 권장 | 단순 기기 관리 용도에는 Custom DPC 여전히 유효. 복잡한 요구 사항 시 AMAPI 검토 |
| 새로운 정책 API가 Custom DPC에 미제공 | 최신 정책(예: Wi-Fi 보안 타입 지정 등) 사용 불가 | 필요 시 하위 레벨 API로 직접 구현 |
| PendingIntent FLAG_IMMUTABLE 필수 | API 31+ 에서 PendingIntent 생성 시 필수 | 모든 PendingIntent에 `FLAG_IMMUTABLE` 또는 `FLAG_MUTABLE` 명시 |
| Foreground Service 타입 필수 | API 31+ 에서 foregroundServiceType 선언 필수 | AndroidManifest에 `foregroundServiceType` 속성 추가 |
| 정확한 알람 권한 | API 31+ 에서 `SCHEDULE_EXACT_ALARM` 권한 필요 | WorkManager 사용 권장 (정확한 알람 불필요) |
| 백그라운드 앱 제한 강화 | API 31+ 에서 백그라운드 서비스 시작 제한 | WorkManager, ForegroundService 활용 |

### 코드 레벨 대응 예시

```kotlin
// 비밀번호 정책 - API 레벨별 분기
fun setPasswordPolicy(dpm: DevicePolicyManager, admin: ComponentName) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        // Android 12+: setRequiredPasswordComplexity 사용
        dpm.setRequiredPasswordComplexity(PASSWORD_COMPLEXITY_HIGH)
    } else {
        // Android 11 이하: setPasswordQuality 사용
        @Suppress("DEPRECATION")
        dpm.setPasswordQuality(admin, DevicePolicyManager.PASSWORD_QUALITY_ALPHANUMERIC)
        @Suppress("DEPRECATION")
        dpm.setPasswordMinimumLength(admin, 8)
    }
}
```

> **핵심 결론:** 단순 기기 관리(키오스크 모드, 앱 설치 제어, 카메라 비활성화, 사용자 제한 등)에는 Custom DPC가 Android 14 이상에서도 **완벽하게 동작합니다.** Deprecated된 것은 일부 비밀번호 관련 API이며, 대체 API가 모두 제공됩니다.

---

## 7. 장점과 한계

### 장점

| 장점 | 상세 설명 |
|------|-----------|
| **Google 서버 독립** | 인터넷이 차단된 폐쇄망, 오프라인 환경에서도 기기 관리가 가능합니다. Google 서비스 장애에 영향받지 않습니다. |
| **사용 제한 없음** | Android Management API의 Permissible Usage 정책(교육, 엔터프라이즈 등 용도 제한)을 받지 않습니다. |
| **기기 수 제한 없음** | 라이선스 비용 없이 무제한 기기를 관리할 수 있습니다. EMM 솔루션 비용이 절약됩니다. |
| **완전한 커스터마이징** | 모든 코드를 직접 제어하므로, 특수한 업무 요구 사항에 맞게 자유롭게 기능을 구현할 수 있습니다. |
| **Play Store 불필요** | APK를 S3/GitHub에서 직접 배포하므로 Google Play Store 승인 절차가 필요 없습니다. |
| **빠른 프로토타이핑** | 필요한 정책만 선택적으로 구현하여 경량화된 MDM을 빠르게 만들 수 있습니다. |
| **데이터 주권** | 기기 관리 데이터가 자체 서버에만 저장되어 데이터 주권을 완전히 확보합니다. |

### 한계

| 한계 | 상세 설명 | 대응 방안 |
|------|-----------|-----------|
| **직접 개발/유지보수** | DPC 앱 코드를 자체적으로 개발하고 유지보수해야 합니다. | 테스트 자동화, CI/CD 파이프라인 구축 |
| **Android 12+ deprecated 경고** | Google이 Custom DPC를 deprecated로 선언했으며, 일부 API가 변경되었습니다. | `setRequiredPasswordComplexity()` 등 대체 API 사용 (섹션 6 참고) |
| **Play Protect 경고** | APK 사이드로딩 시 Google Play Protect 경고가 표시될 수 있습니다. | 프로비저닝 과정에서 자동 처리됨. 수동 설치 시 사용자 교육 필요 |
| **Zero-touch Enrollment 불가** | Google의 Zero-touch Enrollment은 AMAPI/승인된 EMM만 지원합니다. | QR 코드 프로비저닝으로 대체 (초기 설정 시 1회 스캔) |
| **보안 업데이트 자체 관리** | 보안 패치와 취약점 대응을 직접 수행해야 합니다. | 정기적인 보안 점검 일정 수립, 의존성 업데이트 자동화 |
| **서버 구축 필요 (원격 관리 시)** | 원격으로 정책을 변경하려면 자체 백엔드 서버가 필요합니다. | Firebase/AWS 서버리스 활용으로 운영 부담 최소화 |
| **최신 Android Enterprise 기능 제한** | Google이 새로 추가하는 정책 API 중 일부는 AMAPI 전용입니다. | 필요한 기능이 DevicePolicyManager에 있는지 사전 확인 |

---

## 8. 기술 스택 요약

### Android DPC 앱

| 구성 요소 | 기술 | 용도 |
|-----------|------|------|
| 언어 | Kotlin 2.2.10 | 앱 전체 |
| UI | Jetpack Compose + Material 3 | 관리자 설정 화면 |
| 네트워킹 | Retrofit 2 + OkHttp 4 | 서버 통신, APK 다운로드 |
| JSON 직렬화 | kotlinx-serialization | 정책 데이터 파싱 |
| 백그라운드 작업 | WorkManager | 정책 동기화, 상태 보고 |
| 로컬 저장 | DataStore Preferences | 정책 캐시, 설정 저장 |
| 푸시 알림 | Firebase Cloud Messaging | 실시간 정책 푸시 수신 |
| 빌드 | Gradle Kotlin DSL + AGP 9.1.0 | 프로젝트 빌드 |

### 관리 서버 (선택)

| 구성 요소 | 기술 | 용도 |
|-----------|------|------|
| 런타임 | Node.js + Express / Python + FastAPI | REST API 서버 |
| 데이터베이스 | PostgreSQL / SQLite | 기기/정책 데이터 저장 |
| 푸시 | Firebase Admin SDK | 기기로 명령/정책 전달 |
| 배포 | Docker / AWS ECS / Firebase | 서버 호스팅 |

---

## 9. 참고 자료

### 공식 문서

- [DevicePolicyManager API 레퍼런스](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- [Device Administration 가이드](https://developer.android.com/guide/topics/admin/device-admin)
- [Build a Device Policy Controller](https://developer.android.com/work/dpc/build-dpc)
- [Android Enterprise 공식 문서](https://developers.google.com/android/work)
- [PackageInstaller API 레퍼런스](https://developer.android.com/reference/android/content/pm/PackageInstaller)
- [DeviceAdminReceiver API 레퍼런스](https://developer.android.com/reference/android/app/admin/DeviceAdminReceiver)

### 레퍼런스 구현

- [Google TestDPC (공식 테스트용 DPC 앱)](https://github.com/googlesamples/android-testdpc)
- [TestDPC 소스 코드 분석 참고](https://cs.android.com/search?q=DeviceAdminReceiver)

### QR 코드 프로비저닝

- [Bayton DPC QR 코드 생성기](https://bayton.org/qr-generator-dpc/)
- [QR 코드 프로비저닝 JSON 포맷 예제](https://gist.github.com/bashenk/58c6dd883b177ee6e6ed1c533f3e8066)
- [Android QR Provisioning Extra 키 목록](https://developer.android.com/reference/android/app/admin/DevicePolicyManager#EXTRA_PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME)

### 기기 제조사별 추가 API

- [Samsung Knox SDK 문서](https://docs.samsungknox.com/dev/knox-sdk/)
- [Samsung Knox Platform for Enterprise](https://www.samsungknox.com/en/solutions/it-solutions/knox-platform-for-enterprise)

---

## 문서 구조

```
docs/option-b/
├── README.md                          ← 현재 문서 (개요 및 전체 인덱스)
├── phase-1-project-setup.md           # Phase 1: 프로젝트 구조 설계
├── phase-2-device-admin-receiver.md   # Phase 2: DeviceAdminReceiver 구현
├── phase-3-policy-management.md       # Phase 3: 정책 관리 구현
├── phase-4-app-installer.md           # Phase 4: 사일런트 앱 설치
├── phase-5-apk-hosting-qr.md         # Phase 5: APK 호스팅 & QR 코드
├── phase-6-management-server.md       # Phase 6: 관리 서버 구축 (선택)
└── phase-7-testing.md                 # Phase 7: 통합 테스트 & 디버깅
```

---

> **다음 단계:** [Phase 1: 프로젝트 구조 설계](./phase-1-project-setup.md)부터 시작하세요.
