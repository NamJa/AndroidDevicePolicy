# Phase 5: 기기 관리 기능 구현

> AMAPI 정책을 통한 기기 제어, 원격 명령 실행, Pub/Sub 실시간 모니터링, 웹 관리 콘솔 구축

## 목차

1. [AMAPI 정책 필드 전체 레퍼런스](#1-amapi-정책-필드-전체-레퍼런스)
2. [정책 템플릿](#2-정책-템플릿)
3. [기기 명령 구현](#3-기기-명령-구현)
4. [Pub/Sub 실시간 모니터링](#4-pubsub-실시간-모니터링)
5. [기기 상태 조회](#5-기기-상태-조회)
6. [웹 관리 콘솔 설계](#6-웹-관리-콘솔-설계)
7. [운영 고려사항](#7-운영-고려사항)
8. [Phase 5 완료 체크리스트](#8-phase-5-완료-체크리스트)

---

## 1. AMAPI 정책 필드 전체 레퍼런스

AMAPI 정책(Policy)은 JSON 형태로 정의하며, `enterprises/{enterpriseId}/policies/{policyId}` 리소스로 관리한다. 기기에 정책을 적용하면 Android Device Policy 앱이 해당 정책을 수신하여 즉시 반영한다.

> **참고:** 아래 필드 목록은 Android Management API v1 기준이다. Google은 주기적으로 새 필드를 추가하므로, [공식 Policy 레퍼런스](https://developers.google.com/android/management/reference/rest/v1/enterprises.policies)를 함께 참조할 것.

---

### 1.1 앱 관리 (applications)

`applications` 필드는 기기에 설치할 앱 목록과 각 앱의 설치 방식, 권한 정책, 관리 구성을 정의한다.

#### 필드 상세

| 필드 | 타입 | 설명 |
|---|---|---|
| `packageName` | string | 앱 패키지명 (예: `com.google.android.gm`) |
| `installType` | enum | 설치 유형 |
| `defaultPermissionPolicy` | enum | 런타임 권한 기본 정책 |
| `managedConfiguration` | object | 앱별 관리 구성 (key-value) |
| `disabled` | boolean | `true`이면 앱이 설치되어 있어도 비활성화 |
| `minimumVersionCode` | integer | 최소 버전 코드. 이 버전 미만이면 자동 업데이트 강제 |
| `delegatedScopes` | list | 위임 범위 (예: `CERT_INSTALL`, `MANAGED_CONFIGURATIONS`) |
| `managedConfigurationTemplate` | object | Managed Configurations iframe에서 설정한 템플릿 |
| `connectedWorkAndPersonalApp` | enum | Work-Personal 앱 연결 허용 여부 |
| `autoUpdateMode` | enum | 자동 업데이트 모드 |
| `extensionConfig` | object | 확장 앱 구성 (오프라인 정책 등) |

#### installType 값

| 값 | 설명 |
|---|---|
| `FORCE_INSTALLED` | 사용자가 제거 불가. 자동 설치 |
| `PREINSTALLED` | 미리 설치되지만 사용자가 제거 가능 |
| `BLOCKED` | 설치 차단. 이미 설치된 경우 제거 |
| `AVAILABLE` | Managed Google Play에서 사용 가능 (사용자 선택 설치) |
| `REQUIRED_FOR_SETUP` | 프로비저닝 과정에서 반드시 설치 완료 후 진행 |
| `KIOSK` | 키오스크 모드에서 실행될 앱. 하나의 앱만 KIOSK로 설정 가능 |

#### defaultPermissionPolicy 값

| 값 | 설명 |
|---|---|
| `PROMPT` | 사용자에게 권한 요청 (기본값) |
| `GRANT` | 자동으로 모든 런타임 권한 허용 |
| `DENY` | 자동으로 모든 런타임 권한 거부 |

#### autoUpdateMode 값

| 값 | 설명 |
|---|---|
| `AUTO_UPDATE_DEFAULT` | 기본 업데이트 정책 (Wi-Fi에서 자동) |
| `AUTO_UPDATE_POSTPONED` | 최대 90일간 업데이트 보류 |
| `AUTO_UPDATE_HIGH_PRIORITY` | 가능한 빨리 업데이트 적용 |

#### 완전한 JSON 예시

```json
{
  "applications": [
    {
      "packageName": "com.example.myapp",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT",
      "minimumVersionCode": 100,
      "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY",
      "managedConfiguration": {
        "server_url": "https://api.example.com",
        "api_key": "your-api-key",
        "enable_debug": false,
        "sync_interval_minutes": 30
      }
    },
    {
      "packageName": "com.google.android.chrome",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT",
      "managedConfiguration": {
        "URLBlocklist": ["*"],
        "URLAllowlist": [
          "https://company.com/*",
          "https://mail.google.com/*"
        ],
        "HomepageLocation": "https://company.com",
        "IncognitoModeAvailability": 1
      }
    },
    {
      "packageName": "com.android.vending",
      "installType": "BLOCKED"
    },
    {
      "packageName": "com.example.optionalapp",
      "installType": "AVAILABLE",
      "defaultPermissionPolicy": "PROMPT"
    }
  ]
}
```

---

### 1.2 비밀번호 요구사항 (passwordRequirements)

기기 또는 Work Profile의 잠금 비밀번호 정책을 정의한다.

#### 필드 상세

| 필드 | 타입 | 설명 |
|---|---|---|
| `passwordMinimumLength` | integer | 비밀번호 최소 길이 (1~16) |
| `passwordQuality` | enum | 비밀번호 복잡도 수준 |
| `passwordMinimumLetters` | integer | 최소 문자(알파벳) 수 |
| `passwordMinimumNumeric` | integer | 최소 숫자 수 |
| `passwordMinimumSymbols` | integer | 최소 특수문자 수 |
| `passwordMinimumUpperCase` | integer | 최소 대문자 수 |
| `passwordMinimumLowerCase` | integer | 최소 소문자 수 |
| `passwordMinimumNonLetter` | integer | 최소 비문자(숫자+특수) 수 |
| `passwordHistoryLength` | integer | 이전 비밀번호 재사용 금지 횟수 (1~100) |
| `maximumFailedPasswordsForWipe` | integer | 연속 실패 시 공장 초기화 (0=비활성) |
| `passwordExpirationTimeout` | string | 비밀번호 만료 기간 (예: `"7776000s"` = 90일) |
| `requirePasswordUnlock` | enum | 잠금 후 비밀번호 요구 시점 |

#### passwordQuality 값

| 값 | 설명 |
|---|---|
| `PASSWORD_QUALITY_UNSPECIFIED` | 미지정 |
| `BIOMETRIC_WEAK` | 생체인식 허용 (지문, 얼굴) |
| `SOMETHING` | 패턴, PIN, 비밀번호 중 하나 |
| `NUMERIC` | 숫자 PIN 이상 |
| `NUMERIC_COMPLEX` | 반복/순차 금지 숫자 PIN (1111, 1234 불가) |
| `ALPHABETIC` | 알파벳 포함 비밀번호 이상 |
| `ALPHANUMERIC` | 알파벳 + 숫자 조합 |
| `COMPLEX` | 커스텀 복잡도 (아래 minimumXxx 필드 참조) |

#### requirePasswordUnlock 값

| 값 | 설명 |
|---|---|
| `USE_DEFAULT_DEVICE_TIMEOUT` | 기기 기본 타임아웃 사용 |
| `REQUIRE_EVERY_DAY` | 매일 최소 1회 비밀번호 입력 필수 |

#### 완전한 JSON 예시

```json
{
  "passwordRequirements": {
    "passwordQuality": "COMPLEX",
    "passwordMinimumLength": 8,
    "passwordMinimumLetters": 2,
    "passwordMinimumUpperCase": 1,
    "passwordMinimumLowerCase": 1,
    "passwordMinimumNumeric": 2,
    "passwordMinimumSymbols": 1,
    "passwordMinimumNonLetter": 3,
    "passwordHistoryLength": 5,
    "maximumFailedPasswordsForWipe": 10,
    "passwordExpirationTimeout": "7776000s",
    "requirePasswordUnlock": "REQUIRE_EVERY_DAY"
  }
}
```

> **Work Profile 참고:** `workProfilePasswordRequirements`를 별도로 설정하면 Work Profile에만 적용되는 비밀번호 정책을 만들 수 있다. 이 경우 기기 자체 비밀번호와 Work Profile 비밀번호가 분리된다.

---

### 1.3 화면 잠금 (keyguardDisabledFeatures)

잠금 화면에서 비활성화할 기능을 지정한다.

#### 값 목록

| 값 | 설명 |
|---|---|
| `CAMERA` | 잠금 화면에서 카메라 비활성화 |
| `NOTIFICATIONS_UNREDACTED` | 잠금 화면에서 알림 내용 숨김 |
| `TRUST_AGENTS` | Smart Lock 등 신뢰 에이전트 비활성화 |
| `DISABLE_FINGERPRINT` | 지문 잠금 해제 비활성화 |
| `DISABLE_REMOTE_INPUT` | 잠금 화면에서 알림 직접 답장 비활성화 |
| `FACE` | 얼굴 인식 잠금 해제 비활성화 |
| `IRIS` | 홍채 인식 잠금 해제 비활성화 |
| `BIOMETRICS` | 모든 생체인식 잠금 해제 비활성화 |
| `SHORTCUTS` | 잠금 화면 바로가기 비활성화 |
| `ALL_FEATURES` | 위 모든 기능 비활성화 |

#### 완전한 JSON 예시

```json
{
  "keyguardDisabledFeatures": [
    "CAMERA",
    "NOTIFICATIONS_UNREDACTED",
    "TRUST_AGENTS",
    "DISABLE_FINGERPRINT"
  ]
}
```

---

### 1.4 기기 제한 (Device Restrictions)

기기의 하드웨어/소프트웨어 기능을 제한하는 Boolean 필드들이다.

#### 필드 상세

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `factoryResetDisabled` | boolean | false | 공장 초기화 차단 |
| `cameraDisabled` | boolean | false | 카메라 사용 차단 |
| `screenCaptureDisabled` | boolean | false | 화면 캡처 차단 |
| `statusBarDisabled` | boolean | false | 상태바 비활성화 (알림, 빠른 설정 접근 불가) |
| `bluetoothDisabled` | boolean | false | 블루투스 비활성화 |
| `bluetoothContactSharingDisabled` | boolean | false | 블루투스 연락처 공유 차단 |
| `bluetoothConfigDisabled` | boolean | false | 블루투스 설정 변경 차단 |
| `usbDataAccessDisabled` | boolean | false | USB를 통한 데이터 전송 차단 (충전은 가능) |
| `usbFileTransferDisabled` | boolean | false | USB 파일 전송 비활성화 |
| `cellBroadcastsConfigDisabled` | boolean | false | 셀 브로드캐스트 설정 변경 차단 |
| `mountPhysicalMediaDisabled` | boolean | false | 물리적 외부 미디어 (SD카드 등) 마운트 차단 |
| `adjustVolumeDisabled` | boolean | false | 볼륨 조절 비활성화 |
| `addUserDisabled` | boolean | false | 사용자 추가 비활성화 |
| `removeUserDisabled` | boolean | false | 사용자 삭제 비활성화 |
| `createWindowsDisabled` | boolean | false | 앱 외 윈도우 생성 비활성화 |
| `outgoingCallsDisabled` | boolean | false | 발신 통화 차단 |
| `smsDisabled` | boolean | false | SMS 전송/수신 차단 |
| `dataRoamingDisabled` | boolean | false | 데이터 로밍 비활성화 |
| `locationMode` | enum | - | 위치 모드 (아래 참조) |
| `shareLocationDisabled` | boolean | false | 위치 공유 비활성화 |
| `outgoingBeamDisabled` | boolean | false | NFC 빔 비활성화 |
| `funDisabled` | boolean | false | Easter egg 비활성화 |
| `installAppsDisabled` | boolean | false | 앱 설치 비활성화 |
| `uninstallAppsDisabled` | boolean | false | 앱 제거 비활성화 |
| `modifyAccountsDisabled` | boolean | false | 계정 추가/삭제 비활성화 |
| `safeBootDisabled` | boolean | false | 안전 모드 부팅 차단 |
| `networkResetDisabled` | boolean | false | 네트워크 설정 초기화 차단 |
| `setWallpaperDisabled` | boolean | false | 배경화면 변경 비활성화 |
| `setUserIconDisabled` | boolean | false | 사용자 아이콘 변경 비활성화 |
| `credentialsConfigDisabled` | boolean | false | 인증서 설정 변경 차단 |
| `keyguardDisabled` | boolean | false | 잠금 화면 자체 비활성화 (주의: 보안 위험) |
| `maximumTimeToLock` | string | - | 화면 자동 잠금까지 최대 시간 (밀리초, 예: `"60000"` = 1분) |
| `skipFirstUseHintsEnabled` | boolean | false | 첫 사용 힌트 건너뛰기 |
| `privateKeySelectionEnabled` | boolean | false | 개인 키 선택 UI 허용 |
| `encryptionPolicy` | enum | - | 암호화 정책 |
| `permittedAccessibilityServices` | object | - | 허용된 접근성 서비스 목록 |
| `permittedInputMethods` | object | - | 허용된 입력 방식 목록 |

#### locationMode 값

| 값 | 설명 |
|---|---|
| `LOCATION_USER_CHOICE` | 사용자가 위치 설정 제어 가능 |
| `LOCATION_ENFORCED` | 위치 강제 활성화 |
| `LOCATION_DISABLED` | 위치 강제 비활성화 |

#### encryptionPolicy 값

| 값 | 설명 |
|---|---|
| `ENCRYPTION_POLICY_UNSPECIFIED` | 미지정 |
| `ENABLED_WITHOUT_PASSWORD` | 암호화 활성화 (비밀번호 없이) |
| `ENABLED_WITH_PASSWORD` | 암호화 + 비밀번호 필수 |

#### 완전한 JSON 예시

```json
{
  "factoryResetDisabled": true,
  "cameraDisabled": false,
  "screenCaptureDisabled": true,
  "statusBarDisabled": false,
  "bluetoothDisabled": false,
  "bluetoothContactSharingDisabled": true,
  "usbDataAccessDisabled": true,
  "cellBroadcastsConfigDisabled": true,
  "mountPhysicalMediaDisabled": true,
  "adjustVolumeDisabled": false,
  "dataRoamingDisabled": true,
  "smsDisabled": false,
  "outgoingCallsDisabled": false,
  "locationMode": "LOCATION_ENFORCED",
  "shareLocationDisabled": false,
  "modifyAccountsDisabled": true,
  "safeBootDisabled": true,
  "networkResetDisabled": true,
  "maximumTimeToLock": "300000",
  "encryptionPolicy": "ENABLED_WITH_PASSWORD",
  "skipFirstUseHintsEnabled": true
}
```

---

### 1.5 네트워크 (Network)

Wi-Fi, 네트워크 관련 정책 필드이다.

#### 필드 상세

| 필드 | 타입 | 설명 |
|---|---|---|
| `networkEscapeHatchEnabled` | boolean | 정책 적용 실패 시 네트워크 설정을 열어 연결 재시도 허용 |
| `wifiConfigsLockdownEnabled` | boolean | 정책으로 설정된 Wi-Fi만 사용 가능 (사용자 추가 불가) |
| `openNetworkConfiguration` | object | [ONC(Open Network Configuration)](https://chromium.googlesource.com/chromium/src/+/main/components/onc/docs/onc_spec.md) 형식의 네트워크 설정 |
| `wifiConfigDisabled` | boolean | Wi-Fi 설정 변경 차단 |
| `tetheringConfigDisabled` | boolean | 테더링 설정 변경 차단 |
| `vpnConfigDisabled` | boolean | VPN 설정 변경 차단 |
| `recommendedGlobalProxy` | object | 전역 HTTP 프록시 설정 |
| `alwaysOnVpnPackage` | object | Always-On VPN 패키지 설정 |

#### alwaysOnVpnPackage 구조

| 필드 | 타입 | 설명 |
|---|---|---|
| `packageName` | string | VPN 앱 패키지명 |
| `lockdownEnabled` | boolean | VPN 외 네트워크 트래픽 차단 |

#### openNetworkConfiguration (ONC) JSON 예시

```json
{
  "openNetworkConfiguration": {
    "NetworkConfigurations": [
      {
        "GUID": "company-wifi-main",
        "Name": "CompanyWiFi",
        "Type": "WiFi",
        "WiFi": {
          "SSID": "Company-Secure",
          "Security": "WPA-EAP",
          "AutoConnect": true,
          "EAP": {
            "Outer": "PEAP",
            "Inner": "MSCHAPv2",
            "Identity": "${USER}",
            "Password": "${PASSWORD}",
            "ServerCARefs": ["company-ca-cert"],
            "DomainSuffixMatch": ["company.com"]
          }
        }
      },
      {
        "GUID": "company-wifi-guest",
        "Name": "CompanyGuest",
        "Type": "WiFi",
        "WiFi": {
          "SSID": "Company-Guest",
          "Security": "WPA-PSK",
          "Passphrase": "guest-password-2024",
          "AutoConnect": false
        }
      }
    ],
    "Certificates": [
      {
        "GUID": "company-ca-cert",
        "Type": "Authority",
        "X509": "MIID...base64_encoded_certificate..."
      }
    ]
  },
  "wifiConfigsLockdownEnabled": true,
  "networkEscapeHatchEnabled": true
}
```

#### 전역 프록시 및 VPN 예시

```json
{
  "recommendedGlobalProxy": {
    "host": "proxy.company.com",
    "port": 8080,
    "excludedHosts": [
      "*.company.com",
      "localhost",
      "10.0.0.0/8"
    ]
  },
  "alwaysOnVpnPackage": {
    "packageName": "com.example.vpnclient",
    "lockdownEnabled": true
  }
}
```

---

### 1.6 시스템 업데이트 (systemUpdate)

OTA(Over-The-Air) 시스템 업데이트 정책을 정의한다.

#### 필드 상세

| 필드 | 타입 | 설명 |
|---|---|---|
| `type` | enum | 업데이트 정책 유형 |
| `startMinutes` | integer | WINDOWED일 때 시작 시간 (0시부터 분 단위, 0~1439) |
| `endMinutes` | integer | WINDOWED일 때 종료 시간 (0~1439) |
| `freezePeriods` | list | 업데이트 동결 기간 (최대 90일, 연 1회) |

#### type 값

| 값 | 설명 |
|---|---|
| `SYSTEM_UPDATE_TYPE_UNSPECIFIED` | 미지정 (기기 기본 동작) |
| `AUTOMATIC` | 업데이트가 사용 가능하면 즉시 자동 설치 |
| `WINDOWED` | 지정한 시간 창 내에서만 업데이트 설치 |
| `POSTPONE` | 최대 30일까지 업데이트 보류 |

#### freezePeriods 구조

| 필드 | 타입 | 설명 |
|---|---|---|
| `startDate` | object | `{ "month": 12, "day": 20 }` 형식 |
| `endDate` | object | `{ "month": 1, "day": 5 }` 형식 |

#### 완전한 JSON 예시

```json
{
  "systemUpdate": {
    "type": "WINDOWED",
    "startMinutes": 120,
    "endMinutes": 300
  }
}
```

> 위 예시: 매일 02:00~05:00 사이에만 시스템 업데이트 설치

```json
{
  "systemUpdate": {
    "type": "AUTOMATIC",
    "freezePeriods": [
      {
        "startDate": { "month": 12, "day": 20 },
        "endDate": { "month": 1, "day": 5 }
      }
    ]
  }
}
```

> 위 예시: 기본 자동 업데이트이나, 12월 20일~1월 5일은 업데이트 동결 (연말연시)

#### 기타 시스템 설정

```json
{
  "autoDateAndTimeZone": "AUTO_DATE_AND_TIME_ZONE_ENFORCED",
  "systemUpdate": {
    "type": "WINDOWED",
    "startMinutes": 60,
    "endMinutes": 240
  }
}
```

#### autoDateAndTimeZone 값

| 값 | 설명 |
|---|---|
| `AUTO_DATE_AND_TIME_ZONE_UNSPECIFIED` | 미지정 |
| `AUTO_DATE_AND_TIME_ZONE_USER_CHOICE` | 사용자 선택 |
| `AUTO_DATE_AND_TIME_ZONE_ENFORCED` | 자동 날짜/시간대 강제 |

---

### 1.7 키오스크 모드 (Kiosk)

기기를 단일 앱 또는 제한된 앱 세트로 잠그는 키오스크 모드 설정이다.

#### kioskCustomLauncherEnabled

| 필드 | 타입 | 설명 |
|---|---|---|
| `kioskCustomLauncherEnabled` | boolean | `true`이면 커스텀 런처 활성화. `KIOSK` installType인 앱만 표시 |

#### kioskCustomization 필드 상세

| 필드 | 타입 | 값 | 설명 |
|---|---|---|---|
| `powerButtonActions` | enum | `POWER_BUTTON_AVAILABLE`, `POWER_BUTTON_BLOCKED` | 전원 버튼 동작 |
| `statusBar` | enum | `NOTIFICATIONS_AND_SYSTEM_INFO_ENABLED`, `NOTIFICATIONS_AND_SYSTEM_INFO_DISABLED`, `SYSTEM_INFO_ONLY` | 상태바 표시 |
| `systemNavigation` | enum | `NAVIGATION_ENABLED`, `NAVIGATION_DISABLED`, `HOME_BUTTON_ONLY` | 시스템 내비게이션 바 |
| `systemErrorWarnings` | enum | `ERROR_AND_WARNINGS_ENABLED`, `ERROR_AND_WARNINGS_MUTED` | 시스템 오류 경고 |
| `deviceSettings` | enum | `SETTINGS_ACCESS_ALLOWED`, `SETTINGS_ACCESS_BLOCKED` | 기기 설정 접근 |

#### 완전한 JSON 예시

```json
{
  "kioskCustomLauncherEnabled": true,
  "kioskCustomization": {
    "powerButtonActions": "POWER_BUTTON_AVAILABLE",
    "statusBar": "SYSTEM_INFO_ONLY",
    "systemNavigation": "HOME_BUTTON_ONLY",
    "systemErrorWarnings": "ERROR_AND_WARNINGS_MUTED",
    "deviceSettings": "SETTINGS_ACCESS_BLOCKED"
  },
  "applications": [
    {
      "packageName": "com.example.kioskapp",
      "installType": "KIOSK",
      "defaultPermissionPolicy": "GRANT"
    },
    {
      "packageName": "com.example.settingsapp",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT"
    }
  ]
}
```

> **주의:** `kioskCustomLauncherEnabled: true`로 설정하면, `installType`이 `KIOSK`인 앱만 홈 화면에 표시된다. `FORCE_INSTALLED` 앱은 설치되지만 런처에 아이콘이 표시되지 않는다 (백그라운드에서 동작).

---

### 1.8 사용자 제한 (userRestrictions - 고급)

AMAPI에서 직접 제공하지 않는 세밀한 UserRestriction은 `advancedSecurityOverrides`와 정책 필드 조합으로 달성한다.

#### advancedSecurityOverrides

| 필드 | 타입 | 설명 |
|---|---|---|
| `untrustedAppsPolicy` | enum | 신뢰할 수 없는 앱 설치 정책 |
| `googlePlayProtectVerifyApps` | enum | Google Play Protect 앱 검증 |
| `developerSettings` | enum | 개발자 옵션 |
| `commonCriteriaMode` | enum | Common Criteria 모드 |
| `personalAppsThatCanReadWorkNotifications` | list | Work 알림을 읽을 수 있는 개인 앱 |
| `mtePolicy` | enum | Memory Tagging Extension 정책 |

#### untrustedAppsPolicy 값

| 값 | 설명 |
|---|---|
| `UNTRUSTED_APPS_POLICY_UNSPECIFIED` | 미지정 |
| `DISALLOW_INSTALL` | 출처 불명 앱 설치 차단 |
| `ALLOW_INSTALL_IN_PERSONAL_PROFILE_ONLY` | 개인 프로필에서만 허용 |
| `ALLOW_INSTALL_DEVICE_WIDE` | 기기 전체에서 허용 |

#### developerSettings 값

| 값 | 설명 |
|---|---|
| `DEVELOPER_SETTINGS_UNSPECIFIED` | 미지정 |
| `DEVELOPER_SETTINGS_DISABLED` | 개발자 옵션 비활성화 |
| `DEVELOPER_SETTINGS_ALLOWED` | 개발자 옵션 허용 |

#### 완전한 JSON 예시

```json
{
  "advancedSecurityOverrides": {
    "untrustedAppsPolicy": "DISALLOW_INSTALL",
    "googlePlayProtectVerifyApps": "VERIFY_APPS_ENFORCED",
    "developerSettings": "DEVELOPER_SETTINGS_DISABLED",
    "commonCriteriaMode": "COMMON_CRITERIA_MODE_ENABLED"
  }
}
```

---

### 1.9 기타 주요 정책 필드

#### 화면/디스플레이

```json
{
  "maximumTimeToLock": "300000",
  "stayOnPluggedModes": ["AC", "USB", "WIRELESS"],
  "screenBrightnessMode": "BRIGHTNESS_AUTOMATIC",
  "screenTimeoutMode": "SCREEN_TIMEOUT_ENFORCED"
}
```

#### 앱 자동 권한 부여

```json
{
  "permissionGrants": [
    {
      "permission": "android.permission.READ_PHONE_STATE",
      "policy": "GRANT"
    },
    {
      "permission": "android.permission.ACCESS_FINE_LOCATION",
      "policy": "GRANT"
    },
    {
      "permission": "android.permission.CAMERA",
      "policy": "DENY"
    }
  ]
}
```

#### 컴플라이언스 규칙

```json
{
  "complianceRules": [
    {
      "nonComplianceDetailCondition": {
        "settingName": "passwordQuality",
        "nonComplianceReason": "USER_ACTION"
      },
      "apiLevelCondition": {
        "minApiLevel": 30
      },
      "disableApps": true
    }
  ],
  "policyEnforcementRules": [
    {
      "settingName": "passwordRequirements",
      "blockAction": {
        "blockAfterDays": 3,
        "blockScope": "BLOCK_SCOPE_WORK_PROFILE"
      },
      "wipeAction": {
        "wipeAfterDays": 10,
        "preserveFrp": true
      }
    }
  ]
}
```

> **policyEnforcementRules 설명:**
> - `blockAction`: 정책 미준수 후 N일 뒤 Work Profile 또는 기기 차단
> - `wipeAction`: 정책 미준수 후 N일 뒤 기기 초기화 (FRP 보존 옵션 포함)

#### 교차 프로필 정책 (Work Profile용)

```json
{
  "crossProfilePolicies": {
    "showWorkContactsInPersonalProfile": "CROSS_PROFILE_CONTACTS_ALLOWED",
    "crossProfileCopyPaste": "CROSS_PROFILE_COPY_PASTE_DISALLOWED",
    "crossProfileDataSharing": "CROSS_PROFILE_DATA_SHARING_DISALLOWED",
    "workProfileWidgetsDefault": "WORK_PROFILE_WIDGETS_DISALLOWED"
  }
}
```

---

## 2. 정책 템플릿

아래는 실무에서 바로 사용할 수 있는 정책 템플릿이다. 각 시나리오에 맞게 수정하여 적용한다.

---

### 2.1 완전 잠금 기기 (키오스크 모드) 정책

> 디지털 사이니지, POS 단말기, 전용 업무 기기 등에 적합한 정책

```json
{
  "name": "enterprises/{enterpriseId}/policies/kiosk-locked",
  "applications": [
    {
      "packageName": "com.example.kioskapp",
      "installType": "KIOSK",
      "defaultPermissionPolicy": "GRANT",
      "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY",
      "minimumVersionCode": 100
    },
    {
      "packageName": "com.example.devicemanager",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT"
    },
    {
      "packageName": "com.google.android.gms",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT"
    }
  ],
  "kioskCustomLauncherEnabled": true,
  "kioskCustomization": {
    "powerButtonActions": "POWER_BUTTON_AVAILABLE",
    "statusBar": "SYSTEM_INFO_ONLY",
    "systemNavigation": "NAVIGATION_DISABLED",
    "systemErrorWarnings": "ERROR_AND_WARNINGS_MUTED",
    "deviceSettings": "SETTINGS_ACCESS_BLOCKED"
  },
  "passwordRequirements": {
    "passwordQuality": "SOMETHING",
    "passwordMinimumLength": 6,
    "maximumFailedPasswordsForWipe": 20
  },
  "factoryResetDisabled": true,
  "safeBootDisabled": true,
  "statusBarDisabled": true,
  "cameraDisabled": true,
  "screenCaptureDisabled": true,
  "bluetoothDisabled": false,
  "usbDataAccessDisabled": true,
  "mountPhysicalMediaDisabled": true,
  "adjustVolumeDisabled": true,
  "addUserDisabled": true,
  "modifyAccountsDisabled": true,
  "installAppsDisabled": true,
  "uninstallAppsDisabled": true,
  "setWallpaperDisabled": true,
  "networkResetDisabled": true,
  "dataRoamingDisabled": true,
  "locationMode": "LOCATION_ENFORCED",
  "autoDateAndTimeZone": "AUTO_DATE_AND_TIME_ZONE_ENFORCED",
  "systemUpdate": {
    "type": "WINDOWED",
    "startMinutes": 120,
    "endMinutes": 300
  },
  "advancedSecurityOverrides": {
    "untrustedAppsPolicy": "DISALLOW_INSTALL",
    "googlePlayProtectVerifyApps": "VERIFY_APPS_ENFORCED",
    "developerSettings": "DEVELOPER_SETTINGS_DISABLED"
  },
  "keyguardDisabledFeatures": [
    "ALL_FEATURES"
  ],
  "maximumTimeToLock": "60000",
  "stayOnPluggedModes": ["AC", "USB"],
  "skipFirstUseHintsEnabled": true,
  "networkEscapeHatchEnabled": true
}
```

---

### 2.2 일반 업무용 기기 정책 (Fully Managed)

> 회사 소유 기기를 직원에게 지급하여 업무에 사용하는 경우

```json
{
  "name": "enterprises/{enterpriseId}/policies/work-device-standard",
  "applications": [
    {
      "packageName": "com.example.companyapp",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT",
      "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY",
      "managedConfiguration": {
        "server_url": "https://api.company.com",
        "company_code": "CORP001"
      }
    },
    {
      "packageName": "com.google.android.gm",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT"
    },
    {
      "packageName": "com.google.android.apps.docs",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT"
    },
    {
      "packageName": "com.google.android.chrome",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT",
      "managedConfiguration": {
        "HomepageLocation": "https://company.com",
        "SafeBrowsingProtectionLevel": 2
      }
    },
    {
      "packageName": "com.slack",
      "installType": "AVAILABLE",
      "defaultPermissionPolicy": "PROMPT"
    },
    {
      "packageName": "com.microsoft.teams",
      "installType": "AVAILABLE",
      "defaultPermissionPolicy": "PROMPT"
    }
  ],
  "passwordRequirements": {
    "passwordQuality": "ALPHANUMERIC",
    "passwordMinimumLength": 8,
    "passwordHistoryLength": 5,
    "maximumFailedPasswordsForWipe": 10,
    "passwordExpirationTimeout": "7776000s",
    "requirePasswordUnlock": "REQUIRE_EVERY_DAY"
  },
  "factoryResetDisabled": true,
  "cameraDisabled": false,
  "screenCaptureDisabled": false,
  "statusBarDisabled": false,
  "bluetoothDisabled": false,
  "usbDataAccessDisabled": false,
  "mountPhysicalMediaDisabled": false,
  "dataRoamingDisabled": true,
  "locationMode": "LOCATION_USER_CHOICE",
  "modifyAccountsDisabled": false,
  "autoDateAndTimeZone": "AUTO_DATE_AND_TIME_ZONE_ENFORCED",
  "systemUpdate": {
    "type": "WINDOWED",
    "startMinutes": 0,
    "endMinutes": 360
  },
  "advancedSecurityOverrides": {
    "untrustedAppsPolicy": "DISALLOW_INSTALL",
    "googlePlayProtectVerifyApps": "VERIFY_APPS_ENFORCED",
    "developerSettings": "DEVELOPER_SETTINGS_DISABLED"
  },
  "keyguardDisabledFeatures": [
    "TRUST_AGENTS",
    "NOTIFICATIONS_UNREDACTED"
  ],
  "maximumTimeToLock": "300000",
  "encryptionPolicy": "ENABLED_WITH_PASSWORD",
  "skipFirstUseHintsEnabled": true,
  "networkEscapeHatchEnabled": true,
  "complianceRules": [
    {
      "apiLevelCondition": {
        "minApiLevel": 30
      },
      "disableApps": false
    }
  ],
  "policyEnforcementRules": [
    {
      "settingName": "passwordRequirements",
      "blockAction": {
        "blockAfterDays": 3,
        "blockScope": "BLOCK_SCOPE_WORK_PROFILE"
      },
      "wipeAction": {
        "wipeAfterDays": 30,
        "preserveFrp": true
      }
    }
  ]
}
```

---

### 2.3 BYOD (Work Profile) 정책

> 직원 개인 기기에 Work Profile을 생성하여 업무 앱을 격리 관리하는 경우

```json
{
  "name": "enterprises/{enterpriseId}/policies/byod-work-profile",
  "applications": [
    {
      "packageName": "com.example.companyapp",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT",
      "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY"
    },
    {
      "packageName": "com.google.android.gm",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT"
    },
    {
      "packageName": "com.google.android.apps.docs",
      "installType": "AVAILABLE",
      "defaultPermissionPolicy": "PROMPT"
    },
    {
      "packageName": "com.slack",
      "installType": "AVAILABLE",
      "defaultPermissionPolicy": "PROMPT"
    }
  ],
  "workProfilePasswordRequirements": {
    "passwordQuality": "NUMERIC_COMPLEX",
    "passwordMinimumLength": 6,
    "passwordHistoryLength": 3,
    "maximumFailedPasswordsForWipe": 10,
    "requirePasswordUnlock": "REQUIRE_EVERY_DAY"
  },
  "crossProfilePolicies": {
    "showWorkContactsInPersonalProfile": "CROSS_PROFILE_CONTACTS_ALLOWED",
    "crossProfileCopyPaste": "CROSS_PROFILE_COPY_PASTE_DISALLOWED",
    "crossProfileDataSharing": "CROSS_PROFILE_DATA_SHARING_DISALLOWED",
    "workProfileWidgetsDefault": "WORK_PROFILE_WIDGETS_DISALLOWED"
  },
  "screenCaptureDisabled": true,
  "cameraDisabled": false,
  "locationMode": "LOCATION_USER_CHOICE",
  "autoDateAndTimeZone": "AUTO_DATE_AND_TIME_ZONE_USER_CHOICE",
  "systemUpdate": {
    "type": "AUTOMATIC"
  },
  "advancedSecurityOverrides": {
    "untrustedAppsPolicy": "ALLOW_INSTALL_IN_PERSONAL_PROFILE_ONLY",
    "googlePlayProtectVerifyApps": "VERIFY_APPS_ENFORCED",
    "developerSettings": "DEVELOPER_SETTINGS_DISABLED"
  },
  "keyguardDisabledFeatures": [
    "TRUST_AGENTS"
  ],
  "maximumTimeToLock": "300000",
  "personalUsagePolicies": {
    "cameraDisabled": false,
    "screenCaptureDisabled": false,
    "maxDaysWithWorkOff": 7,
    "personalPlayStoreMode": "PLAY_STORE_MODE_UNSPECIFIED",
    "personalApplications": [
      {
        "packageName": "com.example.blockedapp",
        "installType": "BLOCKED"
      }
    ]
  },
  "policyEnforcementRules": [
    {
      "settingName": "passwordRequirements",
      "blockAction": {
        "blockAfterDays": 1,
        "blockScope": "BLOCK_SCOPE_WORK_PROFILE"
      },
      "wipeAction": {
        "wipeAfterDays": 14,
        "preserveFrp": false
      }
    }
  ]
}
```

> **personalUsagePolicies 참고:**
> - `maxDaysWithWorkOff`: Work Profile을 끈 상태로 유지 가능한 최대 일수 (초과 시 개인 프로필 차단)
> - `personalApplications`: 개인 프로필에서 차단할 앱 목록

---

### 2.4 최소 보안 정책

> 최소한의 보안만 적용하는 경우 (테스트, 초기 배포 등)

```json
{
  "name": "enterprises/{enterpriseId}/policies/minimal-security",
  "applications": [
    {
      "packageName": "com.example.companyapp",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT"
    }
  ],
  "passwordRequirements": {
    "passwordQuality": "SOMETHING",
    "passwordMinimumLength": 4
  },
  "factoryResetDisabled": false,
  "cameraDisabled": false,
  "screenCaptureDisabled": false,
  "statusBarDisabled": false,
  "locationMode": "LOCATION_USER_CHOICE",
  "autoDateAndTimeZone": "AUTO_DATE_AND_TIME_ZONE_USER_CHOICE",
  "systemUpdate": {
    "type": "AUTOMATIC"
  },
  "advancedSecurityOverrides": {
    "googlePlayProtectVerifyApps": "VERIFY_APPS_ENFORCED"
  },
  "maximumTimeToLock": "600000",
  "networkEscapeHatchEnabled": true,
  "skipFirstUseHintsEnabled": true
}
```

---

### 2.5 정책 적용 Python 코드

```python
"""
정책 템플릿을 AMAPI에 적용하는 유틸리티

사용법:
    python apply_policy.py --template kiosk --policy-id my-kiosk-policy
"""

import json
import os
import logging
from google.oauth2 import service_account
from googleapiclient.discovery import build

logger = logging.getLogger(__name__)

SCOPES = ['https://www.googleapis.com/auth/androidmanagement']
SERVICE_ACCOUNT_FILE = os.getenv('SERVICE_ACCOUNT_KEY_PATH', 'service-account-key.json')
ENTERPRISE_NAME = os.getenv('ENTERPRISE_NAME')  # enterprises/LC...


def get_amapi_service():
    """AMAPI 서비스 클라이언트 생성"""
    credentials = service_account.Credentials.from_service_account_file(
        SERVICE_ACCOUNT_FILE, scopes=SCOPES
    )
    return build('androidmanagement', 'v1', credentials=credentials)


def load_policy_template(template_name: str) -> dict:
    """정책 템플릿 JSON 파일 로드

    Args:
        template_name: 'kiosk', 'work-standard', 'byod', 'minimal' 중 하나

    Returns:
        정책 JSON dict
    """
    template_dir = os.path.join(os.path.dirname(__file__), 'templates')
    template_file = os.path.join(template_dir, f'{template_name}.json')

    with open(template_file, 'r') as f:
        policy = json.load(f)

    return policy


def create_or_update_policy(policy_id: str, policy_body: dict) -> dict:
    """정책 생성 또는 업데이트 (PATCH - 멱등)

    Args:
        policy_id: 정책 ID (예: 'kiosk-locked')
        policy_body: 정책 JSON

    Returns:
        생성/업데이트된 정책 응답
    """
    service = get_amapi_service()
    policy_name = f'{ENTERPRISE_NAME}/policies/{policy_id}'

    # name 필드는 AMAPI가 자동 설정하므로 body에서 제거
    policy_body.pop('name', None)

    result = service.enterprises().policies().patch(
        name=policy_name,
        body=policy_body
    ).execute()

    logger.info(f"정책 적용 완료: {policy_name}")
    logger.info(f"  앱 수: {len(result.get('applications', []))}")
    logger.info(f"  키오스크 모드: {result.get('kioskCustomLauncherEnabled', False)}")

    return result


def list_policies() -> list:
    """전체 정책 목록 조회"""
    service = get_amapi_service()

    result = service.enterprises().policies().list(
        parent=ENTERPRISE_NAME
    ).execute()

    policies = result.get('policies', [])
    logger.info(f"총 {len(policies)}개 정책 조회됨")

    for p in policies:
        name = p.get('name', '')
        app_count = len(p.get('applications', []))
        kiosk = p.get('kioskCustomLauncherEnabled', False)
        logger.info(f"  - {name} (앱: {app_count}, 키오스크: {kiosk})")

    return policies


def delete_policy(policy_id: str) -> None:
    """정책 삭제

    Args:
        policy_id: 정책 ID

    주의: 이 정책을 사용하는 기기가 있으면 해당 기기는 정책 미적용 상태가 된다.
    """
    service = get_amapi_service()
    policy_name = f'{ENTERPRISE_NAME}/policies/{policy_id}'

    service.enterprises().policies().delete(
        name=policy_name
    ).execute()

    logger.info(f"정책 삭제 완료: {policy_name}")


def migrate_device_policy(device_name: str, new_policy_id: str) -> dict:
    """기기의 정책을 변경 (마이그레이션)

    Args:
        device_name: 기기 전체 이름 (enterprises/.../devices/...)
        new_policy_id: 새 정책 ID

    Returns:
        업데이트된 기기 정보
    """
    service = get_amapi_service()
    new_policy_name = f'{ENTERPRISE_NAME}/policies/{new_policy_id}'

    result = service.enterprises().devices().patch(
        name=device_name,
        updateMask='policyName',
        body={
            'policyName': new_policy_name
        }
    ).execute()

    logger.info(f"기기 정책 변경: {device_name} -> {new_policy_id}")
    return result


# --- 실행 예시 ---
if __name__ == '__main__':
    import argparse

    parser = argparse.ArgumentParser(description='정책 관리 CLI')
    subparsers = parser.add_subparsers(dest='command')

    # 정책 적용
    apply_parser = subparsers.add_parser('apply', help='정책 적용')
    apply_parser.add_argument('--template', required=True,
                              choices=['kiosk', 'work-standard', 'byod', 'minimal'])
    apply_parser.add_argument('--policy-id', required=True, help='정책 ID')

    # 정책 목록
    subparsers.add_parser('list', help='정책 목록 조회')

    # 정책 삭제
    del_parser = subparsers.add_parser('delete', help='정책 삭제')
    del_parser.add_argument('--policy-id', required=True)

    # 기기 정책 변경
    migrate_parser = subparsers.add_parser('migrate', help='기기 정책 변경')
    migrate_parser.add_argument('--device', required=True, help='기기 이름')
    migrate_parser.add_argument('--policy-id', required=True, help='새 정책 ID')

    args = parser.parse_args()
    logging.basicConfig(level=logging.INFO)

    if args.command == 'apply':
        template = load_policy_template(args.template)
        create_or_update_policy(args.policy_id, template)
    elif args.command == 'list':
        list_policies()
    elif args.command == 'delete':
        delete_policy(args.policy_id)
    elif args.command == 'migrate':
        migrate_device_policy(args.device, args.policy_id)
    else:
        parser.print_help()
```

---

## 3. 기기 명령 구현

AMAPI는 `enterprises.devices.issueCommand` 메서드를 통해 기기에 원격 명령을 보낼 수 있다. 명령은 비동기적으로 실행되며, `operations` 리소스를 통해 결과를 확인한다.

---

### 3.1 명령 모듈 기본 구조

```python
"""
device_commands.py - 기기 원격 명령 모듈

지원 명령:
    - LOCK: 기기 잠금
    - RESET_PASSWORD: 비밀번호 재설정
    - REBOOT: 재부팅
    - WIPE: 공장 초기화 (데이터 삭제)
"""

import os
import time
import logging
from typing import Optional
from google.oauth2 import service_account
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError

logger = logging.getLogger(__name__)

SCOPES = ['https://www.googleapis.com/auth/androidmanagement']
SERVICE_ACCOUNT_FILE = os.getenv('SERVICE_ACCOUNT_KEY_PATH', 'service-account-key.json')
ENTERPRISE_NAME = os.getenv('ENTERPRISE_NAME')


class DeviceCommandError(Exception):
    """기기 명령 실행 오류"""
    pass


class DeviceCommandService:
    """기기 원격 명령 서비스"""

    def __init__(self):
        credentials = service_account.Credentials.from_service_account_file(
            SERVICE_ACCOUNT_FILE, scopes=SCOPES
        )
        self.service = build('androidmanagement', 'v1', credentials=credentials)

    def _issue_command(self, device_name: str, command_body: dict) -> dict:
        """공통 명령 발행 메서드

        Args:
            device_name: 기기 전체 이름
                         예: 'enterprises/LC.../devices/3a4b5c...'
            command_body: 명령 본문

        Returns:
            Operation 응답 dict

        Raises:
            DeviceCommandError: 명령 발행 실패 시
        """
        try:
            result = self.service.enterprises().devices().issueCommand(
                name=device_name,
                body=command_body
            ).execute()

            operation_name = result.get('name', '')
            logger.info(
                f"명령 발행 성공: {command_body.get('type', 'UNKNOWN')} "
                f"-> {device_name}"
            )
            logger.info(f"  Operation: {operation_name}")

            return result

        except HttpError as e:
            error_msg = (
                f"명령 발행 실패: {command_body.get('type', 'UNKNOWN')} "
                f"-> {device_name}: {e}"
            )
            logger.error(error_msg)
            raise DeviceCommandError(error_msg) from e

    # ------------------------------------------------------------------
    # 3.2 LOCK (원격 잠금)
    # ------------------------------------------------------------------

    def lock_device(self, device_name: str) -> dict:
        """기기 원격 잠금

        화면을 즉시 잠금 상태로 전환한다.
        비밀번호가 설정되어 있으면 비밀번호 입력 화면이 표시된다.

        Args:
            device_name: 기기 전체 이름

        Returns:
            Operation 응답

        사용 시나리오:
            - 기기 분실 신고 시
            - 보안 위반 감지 시
            - 퇴근 시간 후 강제 잠금
        """
        command = {
            'type': 'LOCK'
        }

        logger.info(f"기기 잠금 명령 발행: {device_name}")
        return self._issue_command(device_name, command)

    # ------------------------------------------------------------------
    # 3.3 RESET_PASSWORD (비밀번호 재설정)
    # ------------------------------------------------------------------

    def reset_password(
        self,
        device_name: str,
        new_password: Optional[str] = None,
        flags: Optional[list] = None
    ) -> dict:
        """기기 비밀번호 재설정

        기기의 잠금 비밀번호를 새 비밀번호로 변경하거나 제거한다.

        Args:
            device_name: 기기 전체 이름
            new_password: 새 비밀번호 (None이면 비밀번호 제거)
            flags: 추가 플래그 리스트
                - 'REQUIRE_ENTRY': 사용자가 다음 잠금 해제 시 반드시 입력
                - 'DO_NOT_ASK_CREDENTIALS_ON_BOOT': 부팅 시 입력 불필요
                - 'LOCK_NOW': 즉시 잠금

        Returns:
            Operation 응답

        주의:
            - Android 8.0+ (API 26+)에서는 기기가 잠금 상태가 아닌 경우에만 동작
            - Work Profile에서는 Work Profile 비밀번호만 변경
            - passwordQuality 정책을 만족해야 함
        """
        command = {
            'type': 'RESET_PASSWORD',
            'newPassword': new_password or '',
            'resetPasswordFlags': flags or ['REQUIRE_ENTRY', 'LOCK_NOW']
        }

        logger.info(f"비밀번호 재설정 명령 발행: {device_name}")
        logger.info(
            f"  새 비밀번호: {'(설정됨)' if new_password else '(제거)'}"
        )
        logger.info(f"  플래그: {command['resetPasswordFlags']}")

        return self._issue_command(device_name, command)

    # ------------------------------------------------------------------
    # 3.4 REBOOT (원격 재부팅)
    # ------------------------------------------------------------------

    def reboot_device(self, device_name: str) -> dict:
        """기기 원격 재부팅

        기기를 강제로 재부팅한다.

        Args:
            device_name: 기기 전체 이름

        Returns:
            Operation 응답

        주의:
            - Fully Managed 기기에서만 동작 (Work Profile에서는 불가)
            - Android 7.0+ (API 24+) 필요
            - 사용자에게 사전 경고 없이 즉시 재부팅됨
        """
        command = {
            'type': 'REBOOT'
        }

        logger.info(f"기기 재부팅 명령 발행: {device_name}")
        return self._issue_command(device_name, command)

    # ------------------------------------------------------------------
    # 3.5 WIPE (공장 초기화) - 주의 필요
    # ------------------------------------------------------------------

    def wipe_device(
        self,
        device_name: str,
        wipe_data_flags: Optional[list] = None,
        wipe_reason_message: Optional[str] = None
    ) -> dict:
        """기기 공장 초기화 (데이터 삭제)

        ┌─────────────────────────────────────────────┐
        │  경고: 이 명령은 되돌릴 수 없습니다!           │
        │  기기의 모든 데이터가 영구 삭제됩니다.          │
        └─────────────────────────────────────────────┘

        기기를 공장 출하 상태로 초기화한다.
        모든 사용자 데이터, 앱, 설정이 삭제된다.

        Args:
            device_name: 기기 전체 이름
            wipe_data_flags: 추가 플래그
                - 'WIPE_EXTERNAL_STORAGE': 외부 저장소(SD카드)도 삭제
                - 'PRESERVE_RESET_PROTECTION_DATA': FRP 데이터 보존
            wipe_reason_message: 초기화 이유 메시지 (기기에 표시)

        Returns:
            Operation 응답

        사용 시나리오:
            - 기기 분실/도난 후 데이터 보호
            - 직원 퇴사 시 기기 회수 전 데이터 삭제
            - 기기 재배포 전 초기화

        Work Profile인 경우:
            - Work Profile만 삭제됨 (기기 전체 초기화가 아님)
            - 개인 데이터는 보존됨
        """
        # AMAPI에서 WIPE는 devices.delete()를 사용
        # issueCommand가 아닌 별도 메서드

        logger.warning(
            f"!!! 기기 초기화 (WIPE) 실행: {device_name} !!!"
        )
        if wipe_reason_message:
            logger.warning(f"  사유: {wipe_reason_message}")

        try:
            # AMAPI에서 기기 삭제 = 초기화
            # wipeDataFlags: WIPE_EXTERNAL_STORAGE, PRESERVE_RESET_PROTECTION_DATA
            wipe_flags = wipe_data_flags or []
            result = self.service.enterprises().devices().delete(
                name=device_name,
                wipeDataFlags=wipe_flags,
            ).execute()

            logger.warning(f"기기 초기화 명령 전송 완료: {device_name}")
            return result

        except HttpError as e:
            error_msg = f"기기 초기화 실패: {device_name}: {e}"
            logger.error(error_msg)
            raise DeviceCommandError(error_msg) from e

    # ------------------------------------------------------------------
    # 3.6 명령 상태 확인 (Operations)
    # ------------------------------------------------------------------

    def get_operation_status(self, operation_name: str) -> dict:
        """명령 실행 결과(Operation) 조회

        issueCommand 응답의 'name' 필드를 사용하여
        명령 실행 상태를 확인한다.

        Args:
            operation_name: Operation 이름
                            예: 'enterprises/LC.../devices/.../operations/...'

        Returns:
            Operation 상태 dict:
            {
                'name': 'enterprises/.../operations/...',
                'done': True/False,
                'metadata': { ... },
                'response': { ... },  # done=True일 때
                'error': { ... }      # 실패 시
            }
        """
        result = self.service.enterprises().devices().operations().get(
            name=operation_name
        ).execute()

        done = result.get('done', False)
        logger.info(f"Operation 상태: {operation_name}")
        logger.info(f"  완료: {done}")

        if done:
            if 'error' in result:
                error = result['error']
                logger.error(
                    f"  오류: [{error.get('code')}] {error.get('message')}"
                )
            else:
                logger.info("  성공적으로 완료")

        return result

    def wait_for_operation(
        self,
        operation_name: str,
        timeout_seconds: int = 300,
        poll_interval: int = 5
    ) -> dict:
        """명령 완료 대기 (폴링)

        Args:
            operation_name: Operation 이름
            timeout_seconds: 최대 대기 시간 (초)
            poll_interval: 폴링 간격 (초)

        Returns:
            최종 Operation 상태

        Raises:
            TimeoutError: 타임아웃 시
        """
        start_time = time.time()

        while True:
            result = self.get_operation_status(operation_name)

            if result.get('done', False):
                return result

            elapsed = time.time() - start_time
            if elapsed >= timeout_seconds:
                raise TimeoutError(
                    f"Operation 타임아웃 ({timeout_seconds}초): "
                    f"{operation_name}"
                )

            remaining = timeout_seconds - elapsed
            logger.info(
                f"  대기 중... ({elapsed:.0f}초 경과, "
                f"남은 시간: {remaining:.0f}초)"
            )
            time.sleep(poll_interval)

    def list_operations(self, device_name: str) -> list:
        """기기의 모든 Operation 목록 조회

        Args:
            device_name: 기기 전체 이름

        Returns:
            Operation 목록
        """
        result = self.service.enterprises().devices().operations().list(
            name=f'{device_name}/operations'
        ).execute()

        operations = result.get('operations', [])
        logger.info(
            f"기기 {device_name}의 Operation: {len(operations)}개"
        )

        for op in operations:
            done = op.get('done', False)
            status = '완료' if done else '진행중'
            logger.info(f"  - {op.get('name')} [{status}]")

        return operations
```

---

### 3.7 Flask 라우트 연동 (REST API)

```python
"""
routes/commands.py - 기기 명령 REST API 엔드포인트
"""

from flask import Blueprint, request, jsonify
import logging

# device_commands.py에서 가져옴
from app.services.device_commands import DeviceCommandService, DeviceCommandError
from app.models.device import Device
from app.models.audit_log import AuditLog
from app import db

logger = logging.getLogger(__name__)
commands_bp = Blueprint('commands', __name__, url_prefix='/api/v1/commands')

cmd_service = DeviceCommandService()


@commands_bp.before_request
def log_command_request():
    """명령 요청 감사 로그 기록"""
    logger.info(
        f"명령 요청: {request.method} {request.path} "
        f"by {request.remote_addr}"
    )


@commands_bp.route('/lock', methods=['POST'])
def lock_device():
    """기기 잠금

    Request Body:
        {
            "device_name": "enterprises/LC.../devices/3a4b5c...",
            "reason": "분실 신고" (선택)
        }

    Response:
        {
            "success": true,
            "operation": "enterprises/.../operations/...",
            "message": "기기 잠금 명령이 전송되었습니다."
        }
    """
    data = request.get_json()
    device_name = data.get('device_name')

    if not device_name:
        return jsonify({'error': 'device_name이 필요합니다.'}), 400

    try:
        result = cmd_service.lock_device(device_name)

        # 감사 로그 기록
        audit = AuditLog(
            action='LOCK',
            device_name=device_name,
            reason=data.get('reason', ''),
            operator=request.headers.get('X-Operator', 'unknown'),
            operation_name=result.get('name', ''),
            status='SENT'
        )
        db.session.add(audit)
        db.session.commit()

        return jsonify({
            'success': True,
            'operation': result.get('name'),
            'message': '기기 잠금 명령이 전송되었습니다.'
        })

    except DeviceCommandError as e:
        return jsonify({'error': str(e)}), 500


@commands_bp.route('/reset-password', methods=['POST'])
def reset_password():
    """비밀번호 재설정

    Request Body:
        {
            "device_name": "enterprises/LC.../devices/3a4b5c...",
            "new_password": "newPass123!",  (선택, 없으면 비밀번호 제거)
            "flags": ["REQUIRE_ENTRY", "LOCK_NOW"]  (선택)
        }
    """
    data = request.get_json()
    device_name = data.get('device_name')

    if not device_name:
        return jsonify({'error': 'device_name이 필요합니다.'}), 400

    try:
        result = cmd_service.reset_password(
            device_name,
            new_password=data.get('new_password'),
            flags=data.get('flags')
        )

        audit = AuditLog(
            action='RESET_PASSWORD',
            device_name=device_name,
            operator=request.headers.get('X-Operator', 'unknown'),
            operation_name=result.get('name', ''),
            status='SENT'
        )
        db.session.add(audit)
        db.session.commit()

        return jsonify({
            'success': True,
            'operation': result.get('name'),
            'message': '비밀번호 재설정 명령이 전송되었습니다.'
        })

    except DeviceCommandError as e:
        return jsonify({'error': str(e)}), 500


@commands_bp.route('/reboot', methods=['POST'])
def reboot_device():
    """기기 재부팅

    Request Body:
        {
            "device_name": "enterprises/LC.../devices/3a4b5c...",
            "reason": "시스템 업데이트 적용" (선택)
        }
    """
    data = request.get_json()
    device_name = data.get('device_name')

    if not device_name:
        return jsonify({'error': 'device_name이 필요합니다.'}), 400

    try:
        result = cmd_service.reboot_device(device_name)

        audit = AuditLog(
            action='REBOOT',
            device_name=device_name,
            reason=data.get('reason', ''),
            operator=request.headers.get('X-Operator', 'unknown'),
            operation_name=result.get('name', ''),
            status='SENT'
        )
        db.session.add(audit)
        db.session.commit()

        return jsonify({
            'success': True,
            'operation': result.get('name'),
            'message': '기기 재부팅 명령이 전송되었습니다.'
        })

    except DeviceCommandError as e:
        return jsonify({'error': str(e)}), 500


@commands_bp.route('/wipe', methods=['POST'])
def wipe_device():
    """기기 공장 초기화 (주의: 되돌릴 수 없음!)

    Request Body:
        {
            "device_name": "enterprises/LC.../devices/3a4b5c...",
            "wipe_external_storage": false,  (선택)
            "preserve_frp": true,            (선택)
            "reason": "직원 퇴사"             (필수)
            "confirm": true                  (필수 - 이중 확인)
        }
    """
    data = request.get_json()
    device_name = data.get('device_name')
    reason = data.get('reason')
    confirm = data.get('confirm', False)

    if not device_name:
        return jsonify({'error': 'device_name이 필요합니다.'}), 400

    if not reason:
        return jsonify({'error': '초기화 사유(reason)는 필수입니다.'}), 400

    if not confirm:
        return jsonify({
            'error': '기기 초기화를 확인하려면 confirm: true를 포함해 주세요. '
                     '이 작업은 되돌릴 수 없습니다.'
        }), 400

    # wipe_data_flags 구성
    wipe_flags = []
    if data.get('wipe_external_storage', False):
        wipe_flags.append('WIPE_EXTERNAL_STORAGE')
    if data.get('preserve_frp', True):
        wipe_flags.append('PRESERVE_RESET_PROTECTION_DATA')

    try:
        result = cmd_service.wipe_device(
            device_name,
            wipe_data_flags=wipe_flags,
            wipe_reason_message=reason
        )

        audit = AuditLog(
            action='WIPE',
            device_name=device_name,
            reason=reason,
            operator=request.headers.get('X-Operator', 'unknown'),
            operation_name='N/A (device deleted)',
            status='SENT',
            details=f'flags: {wipe_flags}'
        )
        db.session.add(audit)
        db.session.commit()

        return jsonify({
            'success': True,
            'message': '기기 초기화 명령이 전송되었습니다. 이 작업은 되돌릴 수 없습니다.'
        })

    except DeviceCommandError as e:
        return jsonify({'error': str(e)}), 500


@commands_bp.route('/operations/<path:operation_name>', methods=['GET'])
def get_operation(operation_name):
    """명령 실행 상태 조회

    URL Params:
        operation_name: Operation 전체 이름
                        예: enterprises/LC.../devices/.../operations/...

    Response:
        {
            "name": "...",
            "done": true,
            "metadata": { ... },
            "response": { ... }
        }
    """
    try:
        result = cmd_service.get_operation_status(operation_name)
        return jsonify(result)
    except Exception as e:
        return jsonify({'error': str(e)}), 500
```

---

### 3.8 명령 실행 사용 예시

```python
"""
명령 실행 예시 스크립트
"""

from app.services.device_commands import DeviceCommandService

cmd = DeviceCommandService()
device = 'enterprises/LC01234567/devices/3a4b5c6d7e8f'

# 1. 기기 잠금
lock_op = cmd.lock_device(device)
print(f"잠금 Operation: {lock_op['name']}")

# 2. Operation 완료 대기
final = cmd.wait_for_operation(lock_op['name'], timeout_seconds=60)
if final.get('done'):
    if 'error' in final:
        print(f"잠금 실패: {final['error']}")
    else:
        print("잠금 성공!")

# 3. 비밀번호 재설정
reset_op = cmd.reset_password(
    device,
    new_password='Temp1234!',
    flags=['REQUIRE_ENTRY', 'LOCK_NOW']
)

# 4. 재부팅
reboot_op = cmd.reboot_device(device)

# 5. 초기화 (주의!)
# wipe_result = cmd.wipe_device(
#     device,
#     wipe_data_flags=['PRESERVE_RESET_PROTECTION_DATA'],
#     wipe_reason_message='기기 분실 신고'
# )
```

---

## 4. Pub/Sub 실시간 모니터링

AMAPI는 Google Cloud Pub/Sub를 통해 기기 이벤트를 실시간으로 Push한다. Enterprise를 생성할 때 설정한 Pub/Sub 토픽으로 메시지가 발행되며, 이를 구독하여 기기 상태 변화, 정책 위반, 명령 결과 등을 실시간으로 처리한다.

---

### 4.1 Pub/Sub 구독자 구현

```python
"""
pubsub_subscriber.py - AMAPI 이벤트 실시간 수신 처리

AMAPI Enterprise 생성 시 pubsubTopic을 설정하면,
Google이 기기 이벤트를 해당 토픽에 Publish한다.
이 모듈은 해당 토픽을 Subscribe하여 이벤트를 처리한다.

사용법:
    python pubsub_subscriber.py

환경변수:
    GOOGLE_CLOUD_PROJECT: GCP 프로젝트 ID
    PUBSUB_SUBSCRIPTION: Pub/Sub 구독 이름
    GOOGLE_APPLICATION_CREDENTIALS: 서비스 계정 키 경로
"""

import os
import json
import signal
import sys
import logging
from datetime import datetime
from concurrent.futures import TimeoutError as FuturesTimeoutError

from google.cloud import pubsub_v1
from google.api_core import retry

logger = logging.getLogger(__name__)
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(name)s: %(message)s'
)

# 환경변수
PROJECT_ID = os.getenv('GOOGLE_CLOUD_PROJECT')
SUBSCRIPTION_ID = os.getenv('PUBSUB_SUBSCRIPTION', 'amapi-events-sub')


class AMAPIEventProcessor:
    """AMAPI Pub/Sub 이벤트 처리기"""

    def __init__(self):
        self.subscriber = pubsub_v1.SubscriberClient()
        self.subscription_path = self.subscriber.subscription_path(
            PROJECT_ID, SUBSCRIPTION_ID
        )
        self.streaming_pull_future = None

        # 이벤트 핸들러 매핑
        self._handlers = {
            'ENROLLMENT': self._handle_enrollment,
            'STATUS_REPORT': self._handle_status_report,
            'COMMAND': self._handle_command,
            'COMPLIANCE': self._handle_compliance,
            'USAGE_LOGS': self._handle_usage_logs,
        }

    def start(self, timeout: int = None):
        """이벤트 수신 시작

        Args:
            timeout: 수신 제한 시간 (초). None이면 무한 대기.
        """
        flow_control = pubsub_v1.types.FlowControl(
            max_messages=100,          # 동시 처리 메시지 수
            max_bytes=10 * 1024 * 1024  # 10MB
        )

        self.streaming_pull_future = self.subscriber.subscribe(
            self.subscription_path,
            callback=self._on_message,
            flow_control=flow_control
        )

        logger.info(
            f"Pub/Sub 구독 시작: {self.subscription_path}"
        )
        logger.info("이벤트 수신 대기 중... (Ctrl+C로 종료)")

        # Graceful shutdown 등록
        signal.signal(signal.SIGTERM, self._shutdown)
        signal.signal(signal.SIGINT, self._shutdown)

        try:
            self.streaming_pull_future.result(timeout=timeout)
        except FuturesTimeoutError:
            logger.info("타임아웃으로 구독 종료")
            self.stop()
        except Exception as e:
            logger.error(f"구독 오류: {e}")
            self.stop()
            raise

    def stop(self):
        """이벤트 수신 중지"""
        if self.streaming_pull_future:
            self.streaming_pull_future.cancel()
            self.streaming_pull_future.result()  # 정리 대기
        logger.info("Pub/Sub 구독 종료")

    def _shutdown(self, signum, frame):
        """시그널 핸들러 - Graceful shutdown"""
        logger.info(f"시그널 {signum} 수신, 종료 중...")
        self.stop()
        sys.exit(0)

    def _on_message(self, message: pubsub_v1.subscriber.message.Message):
        """메시지 수신 콜백

        Pub/Sub 메시지 구조:
        {
            "data": base64 인코딩된 JSON,
            "attributes": {
                "notificationType": "ENROLLMENT" | "STATUS_REPORT" | ...
            },
            "messageId": "...",
            "publishTime": "2024-01-01T00:00:00Z"
        }

        data 디코딩 후 JSON 구조 (예시):
        {
            "enrollmentEvent": { ... },         // ENROLLMENT
            "statusReportEvent": { ... },       // STATUS_REPORT
            "commandEvent": { ... },            // COMMAND
            "newlyNonCompliantEvent": { ... },   // COMPLIANCE
            "usageLogEvent": { ... }            // USAGE_LOGS
        }
        """
        try:
            # 메시지 파싱
            data = json.loads(message.data.decode('utf-8'))
            notification_type = message.attributes.get(
                'notificationType', 'UNKNOWN'
            )
            publish_time = message.publish_time

            logger.info(
                f"이벤트 수신: {notification_type} "
                f"(messageId: {message.message_id})"
            )
            logger.debug(f"  데이터: {json.dumps(data, indent=2)}")

            # 이벤트 타입별 핸들러 호출
            handler = self._handlers.get(
                notification_type,
                self._handle_unknown
            )
            handler(data, notification_type, publish_time)

            # 메시지 ACK (처리 완료)
            message.ack()
            logger.info(f"메시지 ACK 완료: {message.message_id}")

        except json.JSONDecodeError as e:
            logger.error(f"JSON 파싱 오류: {e}")
            logger.error(f"  원본 데이터: {message.data}")
            # 파싱 불가능한 메시지는 ACK하여 재처리 방지
            message.ack()

        except Exception as e:
            logger.error(f"메시지 처리 오류: {e}", exc_info=True)
            # NACK하여 재처리 시도 (일정 시간 후 재전달)
            message.nack()

    # ------------------------------------------------------------------
    # 4.2 이벤트 타입별 처리
    # ------------------------------------------------------------------

    def _handle_enrollment(self, data: dict, event_type: str, timestamp):
        """ENROLLMENT 이벤트 처리 - 기기 등록/해제

        data 구조:
        {
            "enrollmentEvent": {
                "deviceName": "enterprises/LC.../devices/...",
                "managementMode": "DEVICE_OWNER",
                "policyName": "enterprises/LC.../policies/...",
                "enrollmentType": "ENROLLMENT"  또는 "UNENROLLMENT"
            }
        }
        """
        event = data.get('enrollmentEvent', {})
        device_name = event.get('deviceName', '')
        enrollment_type = event.get('enrollmentType', 'UNKNOWN')
        management_mode = event.get('managementMode', '')
        policy_name = event.get('policyName', '')

        logger.info(f"--- 등록 이벤트 ---")
        logger.info(f"  기기: {device_name}")
        logger.info(f"  유형: {enrollment_type}")
        logger.info(f"  관리 모드: {management_mode}")
        logger.info(f"  정책: {policy_name}")

        if enrollment_type == 'ENROLLMENT':
            self._save_device_enrollment(
                device_name, management_mode, policy_name, timestamp
            )
            self._send_notification(
                title='새 기기 등록',
                message=(
                    f"기기가 등록되었습니다.\n"
                    f"기기: {device_name}\n"
                    f"모드: {management_mode}"
                ),
                level='info'
            )

        elif enrollment_type == 'UNENROLLMENT':
            self._save_device_unenrollment(device_name, timestamp)
            self._send_notification(
                title='기기 등록 해제',
                message=f"기기가 등록 해제되었습니다.\n기기: {device_name}",
                level='warning'
            )

    def _handle_status_report(self, data: dict, event_type: str, timestamp):
        """STATUS_REPORT 이벤트 처리 - 기기 상태 보고

        data 구조:
        {
            "statusReportEvent": {
                "deviceName": "enterprises/LC.../devices/...",
                "resourceEvent": {
                    "resourceType": "DEVICE",
                    "event": "RESOURCE_UPDATED"
                }
            }
        }
        """
        event = data.get('statusReportEvent', {})
        device_name = event.get('deviceName', '')
        resource_event = event.get('resourceEvent', {})

        logger.info(f"--- 상태 보고 이벤트 ---")
        logger.info(f"  기기: {device_name}")
        logger.info(f"  리소스: {resource_event.get('resourceType')}")
        logger.info(f"  이벤트: {resource_event.get('event')}")

        # 기기 상태 갱신을 위해 devices.get API 호출
        self._refresh_device_status(device_name)

    def _handle_command(self, data: dict, event_type: str, timestamp):
        """COMMAND 이벤트 처리 - 명령 실행 결과

        data 구조:
        {
            "commandEvent": {
                "deviceName": "enterprises/LC.../devices/...",
                "commandType": "LOCK" | "RESET_PASSWORD" | "REBOOT",
                "createTime": "2024-01-01T00:00:00Z",
                "commandState": "COMMAND_SENT" | "COMMAND_EXECUTED"
                                | "COMMAND_FAILED" | "COMMAND_EXPIRED"
            }
        }
        """
        event = data.get('commandEvent', {})
        device_name = event.get('deviceName', '')
        command_type = event.get('commandType', '')
        command_state = event.get('commandState', '')

        logger.info(f"--- 명령 이벤트 ---")
        logger.info(f"  기기: {device_name}")
        logger.info(f"  명령: {command_type}")
        logger.info(f"  상태: {command_state}")

        # 감사 로그 업데이트
        self._update_audit_log(device_name, command_type, command_state)

        # 실패한 명령 알림
        if command_state in ('COMMAND_FAILED', 'COMMAND_EXPIRED'):
            self._send_notification(
                title=f'명령 실행 실패: {command_type}',
                message=(
                    f"기기 명령이 실패했습니다.\n"
                    f"기기: {device_name}\n"
                    f"명령: {command_type}\n"
                    f"상태: {command_state}"
                ),
                level='error'
            )

    def _handle_compliance(self, data: dict, event_type: str, timestamp):
        """COMPLIANCE 이벤트 처리 - 정책 준수 위반

        data 구조:
        {
            "newlyNonCompliantEvent": {
                "deviceName": "enterprises/LC.../devices/...",
                "nonComplianceDetails": [
                    {
                        "settingName": "passwordQuality",
                        "nonComplianceReason": "USER_ACTION",
                        "currentValue": "NUMERIC",
                        "installationFailureReason": ""
                    }
                ]
            }
        }
        """
        event = data.get('newlyNonCompliantEvent', {})
        device_name = event.get('deviceName', '')
        details = event.get('nonComplianceDetails', [])

        logger.warning(f"--- 정책 위반 이벤트 ---")
        logger.warning(f"  기기: {device_name}")

        violation_messages = []
        for detail in details:
            setting = detail.get('settingName', '')
            reason = detail.get('nonComplianceReason', '')
            current_value = detail.get('currentValue', '')

            logger.warning(
                f"  위반 항목: {setting} "
                f"(사유: {reason}, 현재값: {current_value})"
            )
            violation_messages.append(
                f"- {setting}: {reason} (현재값: {current_value})"
            )

        # DB에 위반 기록 저장
        self._save_compliance_violation(device_name, details, timestamp)

        # 알림 발송
        self._send_notification(
            title='정책 위반 감지',
            message=(
                f"기기 정책 위반이 감지되었습니다.\n"
                f"기기: {device_name}\n"
                f"위반 항목:\n" +
                '\n'.join(violation_messages)
            ),
            level='warning'
        )

    def _handle_usage_logs(self, data: dict, event_type: str, timestamp):
        """USAGE_LOGS 이벤트 처리 - 사용 로그

        data 구조:
        {
            "usageLogEvent": {
                "deviceName": "enterprises/LC.../devices/...",
                "event": {
                    "eventType": "ADB_SHELL_COMMAND" | "APP_PROCESS_START"
                                 | "KEYGUARD_DISMISSED" | ...,
                    "eventTime": "2024-01-01T00:00:00Z",
                    ...
                }
            }
        }
        """
        event = data.get('usageLogEvent', {})
        device_name = event.get('deviceName', '')
        log_event = event.get('event', {})
        event_type_name = log_event.get('eventType', 'UNKNOWN')

        logger.info(f"--- 사용 로그 이벤트 ---")
        logger.info(f"  기기: {device_name}")
        logger.info(f"  이벤트 타입: {event_type_name}")

        self._save_usage_log(device_name, log_event, timestamp)

    def _handle_unknown(self, data: dict, event_type: str, timestamp):
        """알 수 없는 이벤트 타입 처리"""
        logger.warning(f"알 수 없는 이벤트 타입: {event_type}")
        logger.warning(f"  데이터: {json.dumps(data, indent=2)}")

    # ------------------------------------------------------------------
    # 4.3 DB 저장 메서드
    # ------------------------------------------------------------------

    def _save_device_enrollment(
        self,
        device_name: str,
        management_mode: str,
        policy_name: str,
        timestamp
    ):
        """기기 등록 정보 DB 저장"""
        from app import create_app, db
        from app.models.device import Device

        app = create_app()
        with app.app_context():
            device = Device.query.filter_by(
                device_name=device_name
            ).first()

            if device:
                device.state = 'ACTIVE'
                device.applied_policy_name = policy_name
                device.enrollment_time = timestamp
            else:
                device = Device(
                    device_name=device_name,
                    state='ACTIVE',
                    applied_policy_name=policy_name,
                    enrollment_time=timestamp
                )
                db.session.add(device)

            db.session.commit()
            logger.info(f"기기 등록 정보 DB 저장: {device_name}")

    def _save_device_unenrollment(self, device_name: str, timestamp):
        """기기 등록 해제 정보 DB 저장"""
        from app import create_app, db
        from app.models.device import Device

        app = create_app()
        with app.app_context():
            device = Device.query.filter_by(
                device_name=device_name
            ).first()

            if device:
                device.state = 'DELETED'
                db.session.commit()
                logger.info(
                    f"기기 등록 해제 DB 업데이트: {device_name}"
                )

    def _save_compliance_violation(
        self,
        device_name: str,
        details: list,
        timestamp
    ):
        """정책 위반 DB 저장"""
        from app import create_app, db
        from app.models.compliance_event import ComplianceEvent

        app = create_app()
        with app.app_context():
            for detail in details:
                event = ComplianceEvent(
                    device_name=device_name,
                    setting_name=detail.get('settingName', ''),
                    non_compliance_reason=detail.get(
                        'nonComplianceReason', ''
                    ),
                    current_value=str(
                        detail.get('currentValue', '')
                    ),
                    detected_at=timestamp
                )
                db.session.add(event)

            db.session.commit()
            logger.info(
                f"정책 위반 {len(details)}건 DB 저장: {device_name}"
            )

    def _save_usage_log(self, device_name: str, log_event: dict, timestamp):
        """사용 로그 DB 저장"""
        from app import create_app, db
        from app.models.usage_log import UsageLog

        app = create_app()
        with app.app_context():
            log = UsageLog(
                device_name=device_name,
                event_type=log_event.get('eventType', ''),
                event_data=json.dumps(log_event),
                event_time=timestamp
            )
            db.session.add(log)
            db.session.commit()

    def _update_audit_log(
        self,
        device_name: str,
        command_type: str,
        command_state: str
    ):
        """감사 로그 상태 업데이트"""
        from app import create_app, db
        from app.models.audit_log import AuditLog

        app = create_app()
        with app.app_context():
            audit = AuditLog.query.filter_by(
                device_name=device_name,
                action=command_type,
                status='SENT'
            ).order_by(AuditLog.created_at.desc()).first()

            if audit:
                audit.status = command_state
                db.session.commit()

    def _refresh_device_status(self, device_name: str):
        """기기 상태 갱신 (devices.get API 호출)"""
        try:
            from app.services.device_status import DeviceStatusService

            status_service = DeviceStatusService()
            status_service.sync_device_status(device_name)
        except Exception as e:
            logger.error(
                f"기기 상태 갱신 실패: {device_name}: {e}"
            )

    # ------------------------------------------------------------------
    # 4.4 알림 발송 (Slack / 이메일)
    # ------------------------------------------------------------------

    def _send_notification(
        self,
        title: str,
        message: str,
        level: str = 'info'
    ):
        """알림 발송 (Slack + 이메일 웹훅)

        Args:
            title: 알림 제목
            message: 알림 내용
            level: 'info', 'warning', 'error'
        """
        # Slack 알림
        self._send_slack_notification(title, message, level)

        # 이메일 알림 (error 수준일 때만)
        if level == 'error':
            self._send_email_notification(title, message)

    def _send_slack_notification(
        self,
        title: str,
        message: str,
        level: str
    ):
        """Slack 웹훅으로 알림 발송"""
        import requests

        slack_webhook_url = os.getenv('SLACK_WEBHOOK_URL')
        if not slack_webhook_url:
            logger.debug("SLACK_WEBHOOK_URL 미설정, Slack 알림 건너뜀")
            return

        # 수준별 색상/이모지
        level_config = {
            'info': {'color': '#36a64f', 'emoji': ':white_check_mark:'},
            'warning': {'color': '#ff9900', 'emoji': ':warning:'},
            'error': {'color': '#ff0000', 'emoji': ':rotating_light:'},
        }
        config = level_config.get(level, level_config['info'])

        payload = {
            'attachments': [
                {
                    'color': config['color'],
                    'title': f"{config['emoji']} {title}",
                    'text': message,
                    'footer': 'AMAPI Device Management',
                    'ts': int(datetime.now().timestamp())
                }
            ]
        }

        try:
            response = requests.post(
                slack_webhook_url,
                json=payload,
                timeout=10
            )
            if response.status_code == 200:
                logger.info(f"Slack 알림 발송 성공: {title}")
            else:
                logger.warning(
                    f"Slack 알림 발송 실패: "
                    f"HTTP {response.status_code}"
                )
        except requests.exceptions.RequestException as e:
            logger.error(f"Slack 알림 발송 오류: {e}")

    def _send_email_notification(self, title: str, message: str):
        """이메일 웹훅 알림 발송 (SendGrid, Mailgun 등)"""
        import requests

        email_webhook_url = os.getenv('EMAIL_WEBHOOK_URL')
        if not email_webhook_url:
            logger.debug("EMAIL_WEBHOOK_URL 미설정, 이메일 알림 건너뜀")
            return

        admin_emails = os.getenv(
            'ADMIN_EMAILS', 'admin@company.com'
        ).split(',')

        payload = {
            'to': admin_emails,
            'subject': f'[MDM Alert] {title}',
            'body': message,
            'priority': 'high'
        }

        try:
            response = requests.post(
                email_webhook_url,
                json=payload,
                timeout=10
            )
            if response.status_code in (200, 202):
                logger.info(
                    f"이메일 알림 발송 성공: {title} -> "
                    f"{', '.join(admin_emails)}"
                )
            else:
                logger.warning(
                    f"이메일 알림 발송 실패: "
                    f"HTTP {response.status_code}"
                )
        except requests.exceptions.RequestException as e:
            logger.error(f"이메일 알림 발송 오류: {e}")


# --- 메인 실행 ---
if __name__ == '__main__':
    processor = AMAPIEventProcessor()
    processor.start()
```

---

### 4.5 Pub/Sub 토픽 및 구독 설정 (gcloud CLI)

Pub/Sub 토픽과 구독은 Enterprise 생성 시 자동 생성되거나, 별도로 구성한다.

```bash
# 1. Pub/Sub 토픽 확인 (Enterprise 생성 시 자동 연결된 토픽)
#    Enterprise의 pubsubTopic 필드에서 확인
#    예: projects/my-project/topics/amapi-events

# 2. 구독 생성
gcloud pubsub subscriptions create amapi-events-sub \
    --topic=projects/my-project/topics/amapi-events \
    --ack-deadline=60 \
    --message-retention-duration=7d \
    --expiration-period=never

# 3. Dead Letter 토픽 (선택) - 처리 실패 메시지 보관
gcloud pubsub topics create amapi-events-dead-letter

gcloud pubsub subscriptions update amapi-events-sub \
    --dead-letter-topic=projects/my-project/topics/amapi-events-dead-letter \
    --max-delivery-attempts=5

# 4. 구독 상태 확인
gcloud pubsub subscriptions describe amapi-events-sub

# 5. 미처리 메시지 수 확인
gcloud pubsub subscriptions pull amapi-events-sub --auto-ack --limit=1
```

---

### 4.6 Enterprise에 Pub/Sub 토픽 설정 (Python)

```python
"""Enterprise에 Pub/Sub 토픽을 설정하여 이벤트 수신 활성화"""

def enable_pubsub_notifications(
    enterprise_name: str,
    pubsub_topic: str
):
    """Enterprise의 Pub/Sub 알림 활성화

    Args:
        enterprise_name: Enterprise 이름 (예: 'enterprises/LC...')
        pubsub_topic: Pub/Sub 토픽
                      (예: 'projects/my-project/topics/amapi-events')

    Note:
        Enterprise 생성 시 이미 설정했다면 이 과정은 불필요하다.
        변경이 필요할 때 사용한다.
    """
    service = get_amapi_service()

    # Pub/Sub 알림 활성화를 위한 Enterprise 업데이트
    result = service.enterprises().patch(
        name=enterprise_name,
        updateMask='pubsubTopic,enabledNotificationTypes',
        body={
            'pubsubTopic': pubsub_topic,
            'enabledNotificationTypes': [
                'ENROLLMENT',
                'STATUS_REPORT',
                'COMMAND',
                'COMPLIANCE',
                'USAGE_LOGS'
            ]
        }
    ).execute()

    print(f"Pub/Sub 알림 활성화 완료")
    print(f"  토픽: {result.get('pubsubTopic')}")
    print(f"  활성 이벤트: {result.get('enabledNotificationTypes')}")

    return result
```

---

### 4.7 Supervisor / systemd 설정 (프로덕션)

Pub/Sub 구독자를 백그라운드 서비스로 안정적으로 운영하려면 프로세스 관리자를 사용한다.

#### systemd 서비스 파일

```ini
# /etc/systemd/system/amapi-pubsub.service

[Unit]
Description=AMAPI Pub/Sub Event Subscriber
After=network.target postgresql.service

[Service]
Type=simple
User=emm
Group=emm
WorkingDirectory=/opt/emm-server
Environment=GOOGLE_CLOUD_PROJECT=my-project
Environment=PUBSUB_SUBSCRIPTION=amapi-events-sub
Environment=GOOGLE_APPLICATION_CREDENTIALS=/opt/emm-server/service-account.json
ExecStart=/opt/emm-server/venv/bin/python pubsub_subscriber.py
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
# 서비스 등록 및 시작
sudo systemctl daemon-reload
sudo systemctl enable amapi-pubsub
sudo systemctl start amapi-pubsub

# 로그 확인
sudo journalctl -u amapi-pubsub -f
```

---

## 5. 기기 상태 조회

### 5.1 devices.get API 응답 필드 상세

`enterprises.devices.get` API로 기기의 상세 상태를 조회할 수 있다. 응답에는 하드웨어 정보, 소프트웨어 상태, 네트워크, 배터리, 설치 앱, 정책 준수 상태 등이 포함된다.

#### 주요 응답 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `name` | string | 기기 리소스 이름 |
| `state` | enum | 기기 상태 (`ACTIVE`, `DISABLED`, `DELETED`, `PROVISIONING`) |
| `appliedState` | enum | 실제 적용된 상태 |
| `policyName` | string | 적용된 정책 이름 |
| `appliedPolicyName` | string | 실제 기기에 적용된 정책 |
| `appliedPolicyVersion` | string | 적용된 정책 버전 |
| `enrollmentTime` | string | 등록 시간 (RFC 3339) |
| `lastStatusReportTime` | string | 마지막 상태 보고 시간 |
| `lastPolicySyncTime` | string | 마지막 정책 동기화 시간 |
| `policyCompliant` | boolean | 정책 준수 여부 |
| `nonComplianceDetails` | list | 정책 미준수 상세 |
| `managementMode` | enum | 관리 모드 (`DEVICE_OWNER`, `PROFILE_OWNER`) |
| `ownership` | enum | 소유권 (`COMPANY_OWNED`, `PERSONALLY_OWNED`) |
| `userName` | string | 기기 사용자 이름 |

#### hardwareInfo (하드웨어 정보)

| 필드 | 타입 | 설명 |
|---|---|---|
| `brand` | string | 브랜드 (예: Samsung) |
| `hardware` | string | 하드웨어 이름 |
| `deviceBasebandVersion` | string | 베이스밴드 버전 |
| `manufacturer` | string | 제조사 |
| `model` | string | 모델명 (예: SM-G991N) |
| `serialNumber` | string | 시리얼 번호 |
| `skinShutdownTemperatures` | list | 과열 차단 온도 |
| `skinThrottlingTemperatures` | list | 과열 쓰로틀링 온도 |
| `gpuShutdownTemperatures` | list | GPU 차단 온도 |
| `gpuThrottlingTemperatures` | list | GPU 쓰로틀링 온도 |
| `cpuShutdownTemperatures` | list | CPU 차단 온도 |
| `cpuThrottlingTemperatures` | list | CPU 쓰로틀링 온도 |
| `batteryShutdownTemperatures` | list | 배터리 차단 온도 |
| `batteryThrottlingTemperatures` | list | 배터리 쓰로틀링 온도 |
| `enterpriseSpecificId` | string | Enterprise 전용 기기 ID |

#### softwareInfo (소프트웨어 정보)

| 필드 | 타입 | 설명 |
|---|---|---|
| `androidVersion` | string | Android 버전 (예: "13") |
| `androidDevicePolicyVersionCode` | integer | ADP 앱 버전 코드 |
| `androidDevicePolicyVersionName` | string | ADP 앱 버전 이름 |
| `androidBuildNumber` | string | 빌드 번호 |
| `deviceKernelVersion` | string | 커널 버전 |
| `bootloaderVersion` | string | 부트로더 버전 |
| `androidBuildTime` | string | 빌드 시간 |
| `securityPatchLevel` | string | 보안 패치 레벨 (예: "2024-01-01") |
| `primaryLanguageCode` | string | 기본 언어 (예: "ko") |
| `deviceBuildSignature` | string | 빌드 서명 |
| `systemUpdateInfo` | object | 보류 중인 시스템 업데이트 정보 |

#### networkInfo (네트워크 정보)

| 필드 | 타입 | 설명 |
|---|---|---|
| `imei` | string | IMEI 번호 |
| `meid` | string | MEID 번호 |
| `wifiMacAddress` | string | Wi-Fi MAC 주소 |
| `networkOperatorName` | string | 통신사 이름 |
| `telephonyInfos` | list | SIM/통신 정보 리스트 |

#### memoryInfo (메모리 정보)

| 필드 | 타입 | 설명 |
|---|---|---|
| `totalRam` | string | 전체 RAM (bytes) |
| `totalInternalStorage` | string | 전체 내부 스토리지 (bytes) |

#### memoryEvents (메모리 이벤트)

| 필드 | 타입 | 설명 |
|---|---|---|
| `eventType` | enum | `RAM_MEASURED`, `INTERNAL_STORAGE_MEASURED`, `EXTERNAL_STORAGE_DETECTED/REMOVED` |
| `createTime` | string | 이벤트 시간 |
| `byteCount` | string | 바이트 수 (사용 가능 용량) |

#### powerManagementEvents (배터리 이벤트)

| 필드 | 타입 | 설명 |
|---|---|---|
| `eventType` | enum | `BATTERY_LEVEL_COLLECTED`, `POWER_CONNECTED/DISCONNECTED`, `SHUTDOWN`, `BOOT_COMPLETED` |
| `createTime` | string | 이벤트 시간 |
| `batteryLevel` | float | 배터리 수준 (0.0~1.0) |

#### applicationReports (설치된 앱 목록)

| 필드 | 타입 | 설명 |
|---|---|---|
| `packageName` | string | 패키지명 |
| `displayName` | string | 표시 이름 |
| `versionName` | string | 버전 이름 |
| `versionCode` | integer | 버전 코드 |
| `state` | enum | `INSTALLED`, `REMOVED` 등 |
| `applicationSource` | enum | `SYSTEM_APP_FACTORY_VERSION`, `SYSTEM_APP_UPDATED_VERSION`, `INSTALLED_FROM_PLAY_STORE` |
| `packageSha256Hash` | string | APK SHA-256 해시 |
| `signingKeyCertFingerprints` | list | 서명 키 지문 |
| `installerPackageName` | string | 설치 관리자 패키지명 |

#### nonComplianceDetails (정책 미준수 상세)

| 필드 | 타입 | 설명 |
|---|---|---|
| `settingName` | string | 미준수 설정 이름 |
| `nonComplianceReason` | enum | 미준수 사유 |
| `packageName` | string | 관련 앱 패키지명 (앱 정책 위반 시) |
| `fieldPath` | string | 정책 필드 경로 |
| `currentValue` | any | 현재 값 |
| `installationFailureReason` | enum | 앱 설치 실패 사유 |

#### nonComplianceReason 값

| 값 | 설명 |
|---|---|
| `API_LEVEL` | API 레벨이 요구사항 미달 |
| `MANAGEMENT_MODE` | 관리 모드가 요구사항 미달 |
| `USER_ACTION` | 사용자가 설정을 변경함 |
| `INVALID_VALUE` | 정책 값이 유효하지 않음 |
| `APP_NOT_INSTALLED` | 필수 앱이 설치되지 않음 |
| `UNSUPPORTED` | 기기가 해당 설정을 지원하지 않음 |
| `APP_INSTALLED` | 차단된 앱이 설치되어 있음 |
| `PENDING` | 설정 적용 대기 중 |
| `APP_INCOMPATIBLE` | 앱이 기기와 호환되지 않음 |
| `APP_NOT_UPDATED` | 앱이 최소 버전 미달 |

---

### 5.2 기기 상태 조회 Python 코드

```python
"""
device_status.py - 기기 상태 조회 및 대시보드 데이터 수집 서비스
"""

import os
import json
import logging
from datetime import datetime, timezone, timedelta
from typing import Optional

from google.oauth2 import service_account
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError

logger = logging.getLogger(__name__)

SCOPES = ['https://www.googleapis.com/auth/androidmanagement']
SERVICE_ACCOUNT_FILE = os.getenv('SERVICE_ACCOUNT_KEY_PATH', 'service-account-key.json')
ENTERPRISE_NAME = os.getenv('ENTERPRISE_NAME')


class DeviceStatusService:
    """기기 상태 조회 서비스"""

    def __init__(self):
        credentials = service_account.Credentials.from_service_account_file(
            SERVICE_ACCOUNT_FILE, scopes=SCOPES
        )
        self.service = build(
            'androidmanagement', 'v1', credentials=credentials
        )

    # ------------------------------------------------------------------
    # 기기 상세 조회
    # ------------------------------------------------------------------

    def get_device(self, device_name: str) -> dict:
        """기기 상세 정보 조회

        Args:
            device_name: 기기 전체 이름
                         예: 'enterprises/LC.../devices/...'

        Returns:
            기기 상세 정보 dict
        """
        result = self.service.enterprises().devices().get(
            name=device_name
        ).execute()

        logger.info(f"기기 조회: {device_name}")
        return result

    def list_devices(
        self,
        page_size: int = 100,
        page_token: str = None
    ) -> dict:
        """전체 기기 목록 조회 (페이지네이션)

        Args:
            page_size: 페이지 크기 (최대 100)
            page_token: 다음 페이지 토큰

        Returns:
            {
                'devices': [...],
                'nextPageToken': '...'  // 다음 페이지가 있으면
            }
        """
        kwargs = {
            'parent': ENTERPRISE_NAME,
            'pageSize': page_size,
        }
        if page_token:
            kwargs['pageToken'] = page_token

        result = self.service.enterprises().devices().list(
            **kwargs
        ).execute()

        devices = result.get('devices', [])
        logger.info(f"기기 목록 조회: {len(devices)}대")

        return result

    def list_all_devices(self) -> list:
        """전체 기기 목록 조회 (페이지네이션 자동 처리)

        Returns:
            전체 기기 리스트
        """
        all_devices = []
        page_token = None

        while True:
            result = self.list_devices(
                page_size=100,
                page_token=page_token
            )
            all_devices.extend(result.get('devices', []))

            page_token = result.get('nextPageToken')
            if not page_token:
                break

        logger.info(f"전체 기기 수: {len(all_devices)}대")
        return all_devices

    # ------------------------------------------------------------------
    # 하드웨어 / 소프트웨어 정보 파싱
    # ------------------------------------------------------------------

    def parse_device_info(self, device: dict) -> dict:
        """기기 정보를 대시보드용 포맷으로 변환

        Args:
            device: devices.get API 응답

        Returns:
            정리된 기기 정보 dict
        """
        hw = device.get('hardwareInfo', {})
        sw = device.get('softwareInfo', {})
        net = device.get('networkInfo', {})
        mem = device.get('memoryInfo', {})

        return {
            'name': device.get('name', ''),
            'state': device.get('state', 'UNKNOWN'),
            'policy_compliant': device.get('policyCompliant', None),
            'management_mode': device.get('managementMode', ''),
            'ownership': device.get('ownership', ''),
            'enrollment_time': device.get('enrollmentTime', ''),
            'last_status_report': device.get(
                'lastStatusReportTime', ''
            ),
            'last_policy_sync': device.get(
                'lastPolicySyncTime', ''
            ),
            'applied_policy': device.get('appliedPolicyName', ''),
            'user_name': device.get('userName', ''),

            # 하드웨어
            'hardware': {
                'brand': hw.get('brand', ''),
                'manufacturer': hw.get('manufacturer', ''),
                'model': hw.get('model', ''),
                'serial_number': hw.get('serialNumber', ''),
            },

            # 소프트웨어
            'software': {
                'android_version': sw.get('androidVersion', ''),
                'security_patch_level': sw.get(
                    'securityPatchLevel', ''
                ),
                'build_number': sw.get('androidBuildNumber', ''),
                'adp_version': sw.get(
                    'androidDevicePolicyVersionName', ''
                ),
                'kernel_version': sw.get(
                    'deviceKernelVersion', ''
                ),
                'language': sw.get('primaryLanguageCode', ''),
            },

            # 네트워크
            'network': {
                'imei': net.get('imei', ''),
                'wifi_mac': net.get('wifiMacAddress', ''),
                'operator': net.get('networkOperatorName', ''),
            },

            # 메모리
            'memory': {
                'total_ram_bytes': int(
                    mem.get('totalRam', 0)
                ),
                'total_storage_bytes': int(
                    mem.get('totalInternalStorage', 0)
                ),
                'total_ram_gb': round(
                    int(mem.get('totalRam', 0))
                    / (1024**3), 1
                ),
                'total_storage_gb': round(
                    int(mem.get('totalInternalStorage', 0))
                    / (1024**3), 1
                ),
            },
        }

    # ------------------------------------------------------------------
    # 배터리 상태
    # ------------------------------------------------------------------

    def get_battery_status(self, device: dict) -> dict:
        """배터리 상태 추출

        Args:
            device: devices.get API 응답

        Returns:
            배터리 상태 dict
        """
        power_events = device.get('powerManagementEvents', [])

        battery_level = None
        last_charge_time = None
        is_charging = False

        # 최신 이벤트부터 역순으로 확인
        for event in reversed(power_events):
            event_type = event.get('eventType', '')

            if (event_type == 'BATTERY_LEVEL_COLLECTED'
                    and battery_level is None):
                battery_level = event.get('batteryLevel', 0)

            elif event_type == 'POWER_CONNECTED':
                is_charging = True
                if not last_charge_time:
                    last_charge_time = event.get('createTime', '')

            elif event_type == 'POWER_DISCONNECTED':
                is_charging = False

        return {
            'battery_level': (
                round(battery_level * 100) if battery_level else None
            ),
            'is_charging': is_charging,
            'last_charge_time': last_charge_time,
            'low_battery': (
                battery_level is not None and battery_level < 0.2
            ),
        }

    # ------------------------------------------------------------------
    # 스토리지 상태
    # ------------------------------------------------------------------

    def get_storage_status(self, device: dict) -> dict:
        """스토리지 상태 추출

        Args:
            device: devices.get API 응답

        Returns:
            스토리지 상태 dict
        """
        mem_info = device.get('memoryInfo', {})
        mem_events = device.get('memoryEvents', [])

        total_storage = int(mem_info.get('totalInternalStorage', 0))
        available_storage = None

        # 가장 최근 INTERNAL_STORAGE_MEASURED 이벤트에서 가용 용량 확인
        for event in reversed(mem_events):
            if event.get('eventType') == 'INTERNAL_STORAGE_MEASURED':
                available_storage = int(
                    event.get('byteCount', 0)
                )
                break

        used_storage = (
            (total_storage - available_storage)
            if available_storage is not None
            else None
        )

        return {
            'total_bytes': total_storage,
            'available_bytes': available_storage,
            'used_bytes': used_storage,
            'total_gb': round(total_storage / (1024**3), 1),
            'available_gb': (
                round(available_storage / (1024**3), 1)
                if available_storage else None
            ),
            'used_gb': (
                round(used_storage / (1024**3), 1)
                if used_storage else None
            ),
            'usage_percent': (
                round(used_storage / total_storage * 100, 1)
                if used_storage and total_storage
                else None
            ),
            'low_storage': (
                available_storage is not None
                and available_storage < 1 * 1024**3  # 1GB 미만
            ),
        }

    # ------------------------------------------------------------------
    # 설치된 앱 목록
    # ------------------------------------------------------------------

    def get_installed_apps(self, device: dict) -> list:
        """설치된 앱 목록 추출

        Args:
            device: devices.get API 응답

        Returns:
            설치된 앱 리스트
        """
        reports = device.get('applicationReports', [])
        apps = []

        for report in reports:
            if report.get('state') != 'INSTALLED':
                continue

            apps.append({
                'package_name': report.get('packageName', ''),
                'display_name': report.get('displayName', ''),
                'version_name': report.get('versionName', ''),
                'version_code': report.get('versionCode', 0),
                'source': report.get('applicationSource', ''),
                'installer': report.get(
                    'installerPackageName', ''
                ),
            })

        # 이름순 정렬
        apps.sort(key=lambda x: x['display_name'].lower())

        return apps

    # ------------------------------------------------------------------
    # 정책 준수 상태
    # ------------------------------------------------------------------

    def get_compliance_status(self, device: dict) -> dict:
        """정책 준수 상태 추출

        Args:
            device: devices.get API 응답

        Returns:
            정책 준수 상태 dict
        """
        is_compliant = device.get('policyCompliant', False)
        details = device.get('nonComplianceDetails', [])

        violations = []
        for detail in details:
            violations.append({
                'setting': detail.get('settingName', ''),
                'reason': detail.get(
                    'nonComplianceReason', ''
                ),
                'package': detail.get('packageName', ''),
                'field_path': detail.get('fieldPath', ''),
                'current_value': detail.get(
                    'currentValue', ''
                ),
                'install_failure': detail.get(
                    'installationFailureReason', ''
                ),
            })

        return {
            'compliant': is_compliant,
            'violation_count': len(violations),
            'violations': violations,
        }

    # ------------------------------------------------------------------
    # 대시보드 데이터 수집
    # ------------------------------------------------------------------

    def collect_dashboard_data(self) -> dict:
        """대시보드에 표시할 전체 데이터 수집

        Returns:
            대시보드 데이터 dict:
            {
                'summary': { ... },
                'devices': [ ... ],
                'alerts': [ ... ],
                'compliance': { ... }
            }
        """
        all_devices_raw = self.list_all_devices()

        devices = []
        alerts = []
        state_counts = {}
        compliant_count = 0
        non_compliant_count = 0
        total_violations = 0

        for raw_device in all_devices_raw:
            device_info = self.parse_device_info(raw_device)
            battery = self.get_battery_status(raw_device)
            storage = self.get_storage_status(raw_device)
            compliance = self.get_compliance_status(raw_device)
            app_count = len(
                raw_device.get('applicationReports', [])
            )

            device_data = {
                **device_info,
                'battery': battery,
                'storage': storage,
                'compliance': compliance,
                'installed_app_count': app_count,
            }
            devices.append(device_data)

            # 상태별 카운트
            state = device_info['state']
            state_counts[state] = state_counts.get(state, 0) + 1

            # 정책 준수 카운트
            if compliance['compliant']:
                compliant_count += 1
            else:
                non_compliant_count += 1
                total_violations += compliance['violation_count']

            # 알림 수집
            if battery.get('low_battery'):
                alerts.append({
                    'type': 'LOW_BATTERY',
                    'level': 'warning',
                    'device': device_info['name'],
                    'model': device_info['hardware']['model'],
                    'message': (
                        f"배터리 부족: "
                        f"{battery['battery_level']}%"
                    ),
                })

            if storage.get('low_storage'):
                alerts.append({
                    'type': 'LOW_STORAGE',
                    'level': 'warning',
                    'device': device_info['name'],
                    'model': device_info['hardware']['model'],
                    'message': (
                        f"저장 공간 부족: "
                        f"{storage.get('available_gb', '?')}GB 남음"
                    ),
                })

            if not compliance['compliant']:
                for v in compliance['violations']:
                    alerts.append({
                        'type': 'NON_COMPLIANT',
                        'level': 'error',
                        'device': device_info['name'],
                        'model': device_info['hardware']['model'],
                        'message': (
                            f"정책 위반: {v['setting']} "
                            f"({v['reason']})"
                        ),
                    })

            # 오래된 동기화 감지
            last_sync = device_info.get('last_status_report')
            if last_sync:
                try:
                    sync_time = datetime.fromisoformat(
                        last_sync.replace('Z', '+00:00')
                    )
                    age = datetime.now(timezone.utc) - sync_time
                    if age > timedelta(hours=24):
                        alerts.append({
                            'type': 'STALE_DEVICE',
                            'level': 'warning',
                            'device': device_info['name'],
                            'model': (
                                device_info['hardware']['model']
                            ),
                            'message': (
                                f"마지막 동기화: "
                                f"{age.days}일 {age.seconds//3600}"
                                f"시간 전"
                            ),
                        })
                except (ValueError, TypeError):
                    pass

        total_devices = len(devices)
        compliance_rate = (
            round(compliant_count / total_devices * 100, 1)
            if total_devices > 0
            else 0
        )

        dashboard = {
            'summary': {
                'total_devices': total_devices,
                'state_counts': state_counts,
                'compliant_count': compliant_count,
                'non_compliant_count': non_compliant_count,
                'compliance_rate': compliance_rate,
                'total_violations': total_violations,
                'alert_count': len(alerts),
                'collected_at': datetime.now(
                    timezone.utc
                ).isoformat(),
            },
            'devices': devices,
            'alerts': sorted(
                alerts,
                key=lambda x: (
                    {'error': 0, 'warning': 1, 'info': 2}
                    .get(x['level'], 3)
                )
            ),
            'compliance': {
                'rate': compliance_rate,
                'compliant': compliant_count,
                'non_compliant': non_compliant_count,
            },
        }

        logger.info(
            f"대시보드 데이터 수집 완료: "
            f"기기 {total_devices}대, "
            f"알림 {len(alerts)}건, "
            f"준수율 {compliance_rate}%"
        )

        return dashboard

    # ------------------------------------------------------------------
    # DB 동기화
    # ------------------------------------------------------------------

    def sync_device_status(self, device_name: str):
        """단일 기기 상태를 DB에 동기화

        Args:
            device_name: 기기 전체 이름
        """
        from app import create_app, db
        from app.models.device import Device

        raw = self.get_device(device_name)
        info = self.parse_device_info(raw)
        battery = self.get_battery_status(raw)
        storage = self.get_storage_status(raw)
        compliance = self.get_compliance_status(raw)

        app = create_app()
        with app.app_context():
            device = Device.query.filter_by(
                device_name=device_name
            ).first()

            if not device:
                device = Device(device_name=device_name)
                db.session.add(device)

            device.state = info['state']
            device.policy_compliant = compliance['compliant']
            device.policy_name = info['applied_policy']
            device.brand = info['hardware']['brand']
            device.model = info['hardware']['model']
            device.serial_number = info['hardware']['serial_number']
            device.android_version = info['software']['android_version']
            device.security_patch = info['software']['security_patch_level']
            device.battery_level = battery.get('battery_level')
            device.storage_available_gb = storage.get('available_gb')
            device.last_sync = datetime.now(timezone.utc)

            db.session.commit()
            logger.info(f"기기 상태 DB 동기화 완료: {device_name}")

    def sync_all_devices(self):
        """전체 기기 상태 DB 동기화"""
        all_devices = self.list_all_devices()

        for raw_device in all_devices:
            device_name = raw_device.get('name', '')
            try:
                self.sync_device_status(device_name)
            except Exception as e:
                logger.error(
                    f"기기 동기화 실패: {device_name}: {e}"
                )
                continue

        logger.info(
            f"전체 기기 동기화 완료: {len(all_devices)}대"
        )
```

---

### 5.3 Flask 라우트 (기기 상태 API)

```python
"""
routes/devices.py - 기기 상태 REST API 엔드포인트
"""

from flask import Blueprint, request, jsonify
import logging

from app.services.device_status import DeviceStatusService

logger = logging.getLogger(__name__)
devices_bp = Blueprint(
    'devices', __name__, url_prefix='/api/v1/devices'
)

status_service = DeviceStatusService()


@devices_bp.route('/', methods=['GET'])
def list_devices():
    """기기 목록 조회

    Query Params:
        page_size: 페이지 크기 (기본 100, 최대 100)
        page_token: 다음 페이지 토큰
    """
    page_size = request.args.get('page_size', 100, type=int)
    page_token = request.args.get('page_token', None)

    result = status_service.list_devices(
        page_size=min(page_size, 100),
        page_token=page_token
    )

    # 대시보드용 포맷으로 변환
    devices = []
    for raw in result.get('devices', []):
        info = status_service.parse_device_info(raw)
        battery = status_service.get_battery_status(raw)
        storage = status_service.get_storage_status(raw)
        compliance = status_service.get_compliance_status(raw)

        devices.append({
            **info,
            'battery': battery,
            'storage': storage,
            'compliance': compliance,
        })

    return jsonify({
        'devices': devices,
        'nextPageToken': result.get('nextPageToken'),
        'count': len(devices),
    })


@devices_bp.route('/<path:device_name>', methods=['GET'])
def get_device(device_name):
    """기기 상세 조회

    URL Params:
        device_name: 기기 전체 이름 (URL 인코딩)
    """
    raw = status_service.get_device(device_name)
    info = status_service.parse_device_info(raw)
    battery = status_service.get_battery_status(raw)
    storage = status_service.get_storage_status(raw)
    apps = status_service.get_installed_apps(raw)
    compliance = status_service.get_compliance_status(raw)

    return jsonify({
        **info,
        'battery': battery,
        'storage': storage,
        'installed_apps': apps,
        'compliance': compliance,
    })


@devices_bp.route('/dashboard', methods=['GET'])
def dashboard():
    """대시보드 데이터 조회"""
    data = status_service.collect_dashboard_data()
    return jsonify(data)


@devices_bp.route('/sync', methods=['POST'])
def sync_all():
    """전체 기기 상태 DB 동기화 (수동 트리거)"""
    status_service.sync_all_devices()
    return jsonify({
        'success': True,
        'message': '전체 기기 상태 동기화가 완료되었습니다.'
    })
```

---

## 6. 웹 관리 콘솔 설계

### 6.1 프론트엔드 기술 스택

| 항목 | 선택 | 대안 | 근거 |
|---|---|---|---|
| **프레임워크** | React 18+ | Vue 3 | 생태계 크기, 커뮤니티 지원 |
| **언어** | TypeScript | - | 타입 안전성 |
| **상태 관리** | Zustand | Redux Toolkit, Pinia (Vue) | 경량, 간결한 API |
| **UI 라이브러리** | Ant Design | MUI, Shadcn/UI | 관리 콘솔에 적합한 컴포넌트 풍부 |
| **테이블** | TanStack Table | AG Grid | 유연성, 가상화 지원 |
| **차트** | Recharts | Chart.js, ECharts | React 네이티브, 선언적 |
| **HTTP 클라이언트** | Axios + React Query | SWR | 캐싱, 재시도, 뮤테이션 |
| **라우터** | React Router v6 | - | 사실상 표준 |
| **폼** | React Hook Form | Formik | 성능, 경량 |
| **JSON 에디터** | Monaco Editor | CodeMirror | VS Code 기반, JSON 스키마 지원 |
| **QR 코드** | qrcode.react | react-qr-code | 유지보수 활발 |
| **빌드** | Vite | - | 빠른 개발 서버, HMR |
| **배포** | Nginx (정적) | Cloud Run | 백엔드와 분리 배포 |

#### 프로젝트 구조

```
emm-console/
├── public/
│   └── favicon.ico
├── src/
│   ├── api/
│   │   ├── client.ts              # Axios 인스턴스
│   │   ├── devices.ts             # 기기 API 호출
│   │   ├── policies.ts            # 정책 API 호출
│   │   ├── commands.ts            # 명령 API 호출
│   │   └── enrollment.ts          # 등록 토큰 API 호출
│   ├── components/
│   │   ├── common/
│   │   │   ├── Layout.tsx         # 전체 레이아웃
│   │   │   ├── Sidebar.tsx        # 사이드바 네비게이션
│   │   │   ├── Header.tsx         # 헤더 (로그인 정보, 알림)
│   │   │   └── ErrorBoundary.tsx  # 에러 경계
│   │   ├── dashboard/
│   │   │   ├── StatCards.tsx       # 요약 카드
│   │   │   ├── ComplianceChart.tsx # 준수율 차트
│   │   │   ├── DeviceStateChart.tsx# 기기 상태 차트
│   │   │   ├── AlertList.tsx       # 최근 알림
│   │   │   └── RecentEvents.tsx    # 최근 이벤트
│   │   ├── devices/
│   │   │   ├── DeviceTable.tsx     # 기기 목록 테이블
│   │   │   ├── DeviceDetail.tsx    # 기기 상세 정보
│   │   │   ├── DeviceInfo.tsx      # 하드웨어/소프트웨어 정보
│   │   │   ├── DeviceApps.tsx      # 설치된 앱 목록
│   │   │   ├── DeviceCommands.tsx  # 원격 명령 패널
│   │   │   ├── DeviceLogs.tsx      # 기기 이벤트 로그
│   │   │   └── DeviceFilters.tsx   # 검색/필터 컴포넌트
│   │   ├── policies/
│   │   │   ├── PolicyList.tsx      # 정책 목록
│   │   │   ├── PolicyEditor.tsx    # 정책 편집기
│   │   │   ├── PolicyJsonEditor.tsx# JSON 직접 편집
│   │   │   ├── PolicyFormEditor.tsx# 폼 기반 편집
│   │   │   └── PolicyTemplates.tsx # 템플릿 선택
│   │   ├── enrollment/
│   │   │   ├── TokenGenerator.tsx  # 등록 토큰 생성
│   │   │   └── QRCodeDisplay.tsx   # QR 코드 표시
│   │   └── settings/
│   │       ├── ApiSettings.tsx     # API 설정
│   │       └── NotificationSettings.tsx # 알림 설정
│   ├── hooks/
│   │   ├── useDevices.ts           # 기기 관련 커스텀 훅
│   │   ├── usePolicies.ts         # 정책 관련 커스텀 훅
│   │   └── useCommands.ts         # 명령 관련 커스텀 훅
│   ├── pages/
│   │   ├── DashboardPage.tsx       # 대시보드 페이지
│   │   ├── DevicesPage.tsx         # 기기 목록 페이지
│   │   ├── DeviceDetailPage.tsx    # 기기 상세 페이지
│   │   ├── PoliciesPage.tsx        # 정책 관리 페이지
│   │   ├── PolicyEditPage.tsx      # 정책 편집 페이지
│   │   ├── EnrollmentPage.tsx      # QR 코드 생성 페이지
│   │   └── SettingsPage.tsx        # 설정 페이지
│   ├── store/
│   │   └── useAppStore.ts          # Zustand 스토어
│   ├── types/
│   │   ├── device.ts               # 기기 타입 정의
│   │   ├── policy.ts              # 정책 타입 정의
│   │   └── api.ts                 # API 응답 타입
│   ├── utils/
│   │   ├── formatters.ts          # 날짜, 바이트 등 포맷
│   │   └── validators.ts         # 정책 JSON 유효성 검증
│   ├── App.tsx                    # 앱 루트
│   └── main.tsx                   # 엔트리 포인트
├── package.json
├── tsconfig.json
├── vite.config.ts
└── .env
```

---

### 6.2 주요 화면 구성

#### 6.2.1 대시보드

대시보드는 전체 기기 관리 현황을 한눈에 파악할 수 있는 메인 화면이다.

| 구성 요소 | 내용 |
|---|---|
| **요약 카드** | 전체 기기 수, 활성 기기 수, 정책 준수율, 최근 24시간 알림 수 |
| **기기 상태 차트** | 파이 차트 - ACTIVE / DISABLED / PROVISIONING 비율 |
| **정책 준수 차트** | 게이지 차트 - 전체 준수율 % |
| **추세 그래프** | 라인 차트 - 최근 30일 기기 수 변화, 정책 준수율 변화 |
| **최근 알림** | 배터리 부족, 저장 공간 부족, 정책 위반, 연결 끊김 등 |
| **최근 이벤트** | 기기 등록/해제, 명령 실행, 정책 변경 타임라인 |

```typescript
// src/pages/DashboardPage.tsx
import React from 'react';
import { Row, Col, Spin, Alert } from 'antd';
import { useQuery } from '@tanstack/react-query';
import { fetchDashboardData } from '../api/devices';
import { StatCards } from '../components/dashboard/StatCards';
import { ComplianceChart } from '../components/dashboard/ComplianceChart';
import { DeviceStateChart } from '../components/dashboard/DeviceStateChart';
import { AlertList } from '../components/dashboard/AlertList';
import { RecentEvents } from '../components/dashboard/RecentEvents';

export const DashboardPage: React.FC = () => {
  const { data, isLoading, error } = useQuery({
    queryKey: ['dashboard'],
    queryFn: fetchDashboardData,
    refetchInterval: 60_000, // 1분마다 자동 갱신
  });

  if (isLoading) return <Spin size="large" />;
  if (error) return <Alert type="error" message="데이터 로드 실패" />;
  if (!data) return null;

  return (
    <div style={{ padding: 24 }}>
      <h1>대시보드</h1>

      {/* 요약 카드 */}
      <StatCards summary={data.summary} />

      <Row gutter={[16, 16]} style={{ marginTop: 16 }}>
        {/* 기기 상태 차트 */}
        <Col span={12}>
          <DeviceStateChart stateCounts={data.summary.state_counts} />
        </Col>

        {/* 정책 준수율 차트 */}
        <Col span={12}>
          <ComplianceChart compliance={data.compliance} />
        </Col>
      </Row>

      <Row gutter={[16, 16]} style={{ marginTop: 16 }}>
        {/* 최근 알림 */}
        <Col span={14}>
          <AlertList alerts={data.alerts} />
        </Col>

        {/* 최근 이벤트 */}
        <Col span={10}>
          <RecentEvents events={data.recent_events} />
        </Col>
      </Row>
    </div>
  );
};
```

#### 6.2.2 기기 목록

| 기능 | 설명 |
|---|---|
| **검색** | 기기명, 모델명, 시리얼번호, 사용자 이름으로 텍스트 검색 |
| **필터** | 상태(ACTIVE/DISABLED), 정책, 브랜드, 모델, 정책 준수 여부 |
| **정렬** | 등록일, 마지막 동기화, 배터리, 이름 등 |
| **일괄 작업** | 체크박스 선택 후 일괄 잠금, 일괄 재부팅, 정책 변경 |
| **상태 표시** | 색상 배지로 상태, 배터리, 정책 준수 시각화 |
| **페이지네이션** | 서버 사이드 페이지네이션 (100개 단위) |

```typescript
// src/components/devices/DeviceTable.tsx (주요 컬럼 정의)
import type { ColumnsType } from 'antd/es/table';
import { Tag, Badge, Progress, Button, Space } from 'antd';

interface DeviceRow {
  name: string;
  hardware: { brand: string; model: string; serial_number: string };
  software: { android_version: string; security_patch_level: string };
  state: string;
  battery: { battery_level: number | null; is_charging: boolean };
  compliance: { compliant: boolean; violation_count: number };
  last_status_report: string;
  applied_policy: string;
}

const columns: ColumnsType<DeviceRow> = [
  {
    title: '모델',
    key: 'model',
    render: (_, record) => (
      <div>
        <strong>{record.hardware.brand} {record.hardware.model}</strong>
        <br />
        <small style={{ color: '#888' }}>
          SN: {record.hardware.serial_number}
        </small>
      </div>
    ),
    sorter: true,
  },
  {
    title: '상태',
    dataIndex: 'state',
    key: 'state',
    render: (state: string) => {
      const colorMap: Record<string, string> = {
        ACTIVE: 'green',
        DISABLED: 'red',
        PROVISIONING: 'blue',
        DELETED: 'default',
      };
      return <Tag color={colorMap[state] || 'default'}>{state}</Tag>;
    },
    filters: [
      { text: 'ACTIVE', value: 'ACTIVE' },
      { text: 'DISABLED', value: 'DISABLED' },
      { text: 'PROVISIONING', value: 'PROVISIONING' },
    ],
  },
  {
    title: 'Android',
    key: 'android',
    render: (_, record) => (
      <div>
        <span>v{record.software.android_version}</span>
        <br />
        <small>{record.software.security_patch_level}</small>
      </div>
    ),
  },
  {
    title: '배터리',
    key: 'battery',
    render: (_, record) => {
      const level = record.battery.battery_level;
      if (level === null) return <span>-</span>;
      const status = record.battery.is_charging ? 'active' : 'normal';
      const color = level < 20 ? '#ff4d4f' : level < 50 ? '#faad14' : '#52c41a';
      return (
        <Progress
          percent={level}
          size="small"
          strokeColor={color}
          status={status}
          format={(pct) => `${pct}%`}
        />
      );
    },
    sorter: (a, b) =>
      (a.battery.battery_level ?? 0) - (b.battery.battery_level ?? 0),
  },
  {
    title: '정책 준수',
    key: 'compliance',
    render: (_, record) => {
      if (record.compliance.compliant) {
        return <Badge status="success" text="준수" />;
      }
      return (
        <Badge
          status="error"
          text={`위반 ${record.compliance.violation_count}건`}
        />
      );
    },
    filters: [
      { text: '준수', value: true },
      { text: '위반', value: false },
    ],
  },
  {
    title: '정책',
    dataIndex: 'applied_policy',
    key: 'policy',
    render: (policy: string) => {
      const policyId = policy.split('/').pop();
      return <Tag>{policyId}</Tag>;
    },
  },
  {
    title: '마지막 동기화',
    dataIndex: 'last_status_report',
    key: 'lastSync',
    render: (time: string) => {
      if (!time) return '-';
      const date = new Date(time);
      const now = new Date();
      const diffHours = Math.floor(
        (now.getTime() - date.getTime()) / (1000 * 60 * 60)
      );
      const color = diffHours > 24 ? 'red' : diffHours > 6 ? 'orange' : 'inherit';
      return (
        <span style={{ color }}>
          {date.toLocaleDateString('ko-KR')}{' '}
          {date.toLocaleTimeString('ko-KR')}
        </span>
      );
    },
    sorter: true,
  },
  {
    title: '작업',
    key: 'actions',
    render: (_, record) => (
      <Space>
        <Button size="small" href={`/devices/${encodeURIComponent(record.name)}`}>
          상세
        </Button>
      </Space>
    ),
  },
];
```

#### 6.2.3 기기 상세

기기 상세 페이지는 탭으로 구성한다.

| 탭 | 내용 |
|---|---|
| **기본 정보** | 하드웨어, 소프트웨어, 네트워크 정보 카드 |
| **상태** | 배터리 추이, 스토리지 사용량, 연결 상태 |
| **설치된 앱** | 설치된 앱 목록 테이블 (이름, 버전, 설치 출처) |
| **정책 준수** | 준수 상태, 위반 항목 상세, 적용된 정책 링크 |
| **명령** | 잠금, 재부팅, 비밀번호 재설정, 초기화 버튼 + 실행 이력 |
| **이벤트 로그** | 기기 관련 이벤트 타임라인 |

#### 6.2.4 정책 편집기

| 모드 | 설명 |
|---|---|
| **폼 UI** | 카테고리별 폼 (앱, 비밀번호, 제한, 네트워크, 키오스크) - 초보자에게 적합 |
| **JSON 에디터** | Monaco Editor 기반 JSON 직접 편집 - 고급 사용자에게 적합 |
| **템플릿** | 사전 정의된 템플릿에서 시작하여 수정 |
| **비교** | 두 정책의 diff 비교 |

```typescript
// src/components/policies/PolicyEditor.tsx (개요)
import React, { useState } from 'react';
import { Tabs, Button, Space, message, Modal } from 'antd';
import Editor from '@monaco-editor/react';
import { PolicyFormEditor } from './PolicyFormEditor';

interface PolicyEditorProps {
  policyId: string;
  initialPolicy: object;
  onSave: (policy: object) => Promise<void>;
}

export const PolicyEditor: React.FC<PolicyEditorProps> = ({
  policyId,
  initialPolicy,
  onSave,
}) => {
  const [policy, setPolicy] = useState(initialPolicy);
  const [jsonText, setJsonText] = useState(
    JSON.stringify(initialPolicy, null, 2)
  );
  const [activeTab, setActiveTab] = useState('form');
  const [saving, setSaving] = useState(false);

  const handleJsonChange = (value: string | undefined) => {
    if (!value) return;
    setJsonText(value);
    try {
      const parsed = JSON.parse(value);
      setPolicy(parsed);
    } catch {
      // JSON 파싱 오류는 무시 (사용자가 편집 중일 수 있음)
    }
  };

  const handleFormChange = (updatedPolicy: object) => {
    setPolicy(updatedPolicy);
    setJsonText(JSON.stringify(updatedPolicy, null, 2));
  };

  const handleSave = async () => {
    setSaving(true);
    try {
      await onSave(policy);
      message.success('정책이 저장되었습니다.');
    } catch (err) {
      message.error('정책 저장에 실패했습니다.');
    } finally {
      setSaving(false);
    }
  };

  return (
    <div>
      <Space style={{ marginBottom: 16 }}>
        <Button type="primary" onClick={handleSave} loading={saving}>
          저장
        </Button>
        <Button onClick={() => {
          Modal.confirm({
            title: '정책 초기화',
            content: '변경 사항을 모두 되돌리시겠습니까?',
            onOk: () => {
              setPolicy(initialPolicy);
              setJsonText(JSON.stringify(initialPolicy, null, 2));
            },
          });
        }}>
          초기화
        </Button>
      </Space>

      <Tabs
        activeKey={activeTab}
        onChange={setActiveTab}
        items={[
          {
            key: 'form',
            label: '폼 편집',
            children: (
              <PolicyFormEditor
                policy={policy}
                onChange={handleFormChange}
              />
            ),
          },
          {
            key: 'json',
            label: 'JSON 편집',
            children: (
              <Editor
                height="600px"
                language="json"
                value={jsonText}
                onChange={handleJsonChange}
                options={{
                  minimap: { enabled: false },
                  fontSize: 14,
                  formatOnPaste: true,
                  tabSize: 2,
                }}
              />
            ),
          },
        ]}
      />
    </div>
  );
};
```

#### 6.2.5 QR 코드 생성기

```typescript
// src/components/enrollment/QRCodeDisplay.tsx
import React, { useState } from 'react';
import { Card, Select, Button, Spin, message } from 'antd';
import { QRCodeSVG } from 'qrcode.react';
import { useQuery, useMutation } from '@tanstack/react-query';
import { fetchPolicies, createEnrollmentToken } from '../api/enrollment';

export const QRCodeDisplay: React.FC = () => {
  const [selectedPolicy, setSelectedPolicy] = useState<string>('');
  const [qrData, setQrData] = useState<string>('');

  const { data: policies } = useQuery({
    queryKey: ['policies'],
    queryFn: fetchPolicies,
  });

  const createToken = useMutation({
    mutationFn: createEnrollmentToken,
    onSuccess: (data) => {
      setQrData(data.qr_value);
      message.success('QR 코드가 생성되었습니다.');
    },
    onError: () => {
      message.error('QR 코드 생성에 실패했습니다.');
    },
  });

  const handleGenerate = () => {
    if (!selectedPolicy) {
      message.warning('정책을 선택해 주세요.');
      return;
    }
    createToken.mutate({ policyId: selectedPolicy });
  };

  return (
    <Card title="기기 등록 QR 코드 생성">
      <div style={{ marginBottom: 16 }}>
        <Select
          style={{ width: 300 }}
          placeholder="정책 선택"
          value={selectedPolicy || undefined}
          onChange={setSelectedPolicy}
          options={policies?.map((p: any) => ({
            label: p.name.split('/').pop(),
            value: p.name.split('/').pop(),
          }))}
        />
        <Button
          type="primary"
          onClick={handleGenerate}
          loading={createToken.isPending}
          style={{ marginLeft: 8 }}
        >
          QR 코드 생성
        </Button>
      </div>

      {qrData && (
        <div style={{ textAlign: 'center', marginTop: 24 }}>
          <QRCodeSVG
            value={qrData}
            size={300}
            level="M"
            includeMargin
          />
          <p style={{ marginTop: 8, color: '#888' }}>
            기기 초기 설정 화면에서 이 QR 코드를 스캔하세요
          </p>
        </div>
      )}
    </Card>
  );
};
```

---

### 6.3 REST API 엔드포인트 정리

#### 기기 관리

| 메서드 | 경로 | 설명 |
|---|---|---|
| `GET` | `/api/v1/devices/` | 기기 목록 조회 |
| `GET` | `/api/v1/devices/dashboard` | 대시보드 요약 데이터 |
| `GET` | `/api/v1/devices/<device_name>` | 기기 상세 조회 |
| `POST` | `/api/v1/devices/sync` | 전체 기기 상태 DB 동기화 |
| `PATCH` | `/api/v1/devices/<device_name>/policy` | 기기 정책 변경 |

#### 기기 명령

| 메서드 | 경로 | 설명 |
|---|---|---|
| `POST` | `/api/v1/commands/lock` | 기기 잠금 |
| `POST` | `/api/v1/commands/reset-password` | 비밀번호 재설정 |
| `POST` | `/api/v1/commands/reboot` | 기기 재부팅 |
| `POST` | `/api/v1/commands/wipe` | 기기 초기화 (confirm 필수) |
| `GET` | `/api/v1/commands/operations/<op_name>` | 명령 실행 상태 조회 |

#### 정책 관리

| 메서드 | 경로 | 설명 |
|---|---|---|
| `GET` | `/api/v1/policies/` | 정책 목록 조회 |
| `GET` | `/api/v1/policies/<policy_id>` | 정책 상세 조회 |
| `PUT` | `/api/v1/policies/<policy_id>` | 정책 생성/업데이트 |
| `DELETE` | `/api/v1/policies/<policy_id>` | 정책 삭제 |
| `GET` | `/api/v1/policies/templates` | 정책 템플릿 목록 |
| `GET` | `/api/v1/policies/templates/<template_name>` | 템플릿 상세 조회 |

#### 등록 토큰

| 메서드 | 경로 | 설명 |
|---|---|---|
| `POST` | `/api/v1/enrollment/tokens` | 등록 토큰 + QR 생성 |
| `GET` | `/api/v1/enrollment/tokens` | 토큰 목록 |
| `DELETE` | `/api/v1/enrollment/tokens/<token_id>` | 토큰 삭제 (만료 처리) |

#### 감사 로그

| 메서드 | 경로 | 설명 |
|---|---|---|
| `GET` | `/api/v1/audit-logs/` | 감사 로그 조회 (필터, 페이지네이션) |
| `GET` | `/api/v1/audit-logs/device/<device_name>` | 특정 기기 감사 로그 |

---

## 7. 운영 고려사항

### 7.1 쿼터 관리 (API 호출 제한)

AMAPI는 분당 호출 수(QPM), 일일 호출 수(QPD) 제한이 있다. 쿼터를 초과하면 `429 Too Many Requests` 응답이 반환된다.

#### 쿼터 현황

| API 메서드 | 기본 QPM | 기본 QPD | 비고 |
|---|---|---|---|
| `enterprises.devices.list` | 60 | 1,000 | 기기 목록 조회 |
| `enterprises.devices.get` | 600 | 10,000 | 기기 상세 조회 |
| `enterprises.devices.issueCommand` | 60 | 1,000 | 명령 발행 |
| `enterprises.devices.delete` | 60 | 1,000 | 기기 삭제(초기화) |
| `enterprises.policies.patch` | 60 | 1,000 | 정책 업데이트 |
| `enterprises.enrollmentTokens.create` | 60 | 1,000 | 등록 토큰 생성 |

> **주의:** 정확한 쿼터 수치는 Google이 변경할 수 있다. [GCP API 콘솔](https://console.cloud.google.com/apis/api/androidmanagement.googleapis.com/quotas)에서 실제 쿼터를 확인할 것.

#### 쿼터 관리 구현

```python
"""
rate_limiter.py - API 호출 쿼터 관리
"""

import time
import threading
import logging
from collections import defaultdict
from functools import wraps

logger = logging.getLogger(__name__)


class RateLimiter:
    """토큰 버킷 기반 API 쿼터 관리기

    분당(QPM) 제한을 관리하여 429 오류를 방지한다.
    """

    def __init__(self):
        self._buckets: dict[str, dict] = {}
        self._lock = threading.Lock()

        # 메서드별 QPM 설정
        self._limits = {
            'devices.list': 60,
            'devices.get': 600,
            'devices.issueCommand': 60,
            'devices.delete': 60,
            'policies.patch': 60,
            'enrollmentTokens.create': 60,
            'default': 60,
        }

    def _get_bucket(self, method: str) -> dict:
        """메서드별 토큰 버킷 조회/생성"""
        if method not in self._buckets:
            limit = self._limits.get(method, self._limits['default'])
            self._buckets[method] = {
                'tokens': limit,
                'max_tokens': limit,
                'last_refill': time.time(),
                'refill_interval': 60.0,  # 1분
            }
        return self._buckets[method]

    def acquire(self, method: str, timeout: float = 30.0) -> bool:
        """토큰 획득 (호출 허가)

        Args:
            method: API 메서드 이름
            timeout: 최대 대기 시간 (초)

        Returns:
            True if acquired, False if timeout
        """
        start = time.time()

        while time.time() - start < timeout:
            with self._lock:
                bucket = self._get_bucket(method)

                # 토큰 리필 계산
                now = time.time()
                elapsed = now - bucket['last_refill']
                if elapsed >= bucket['refill_interval']:
                    bucket['tokens'] = bucket['max_tokens']
                    bucket['last_refill'] = now

                # 토큰 사용
                if bucket['tokens'] > 0:
                    bucket['tokens'] -= 1
                    return True

            # 토큰 없으면 대기
            sleep_time = min(1.0, timeout - (time.time() - start))
            if sleep_time > 0:
                logger.warning(
                    f"API 쿼터 제한 대기 중: {method} "
                    f"(남은 토큰: 0)"
                )
                time.sleep(sleep_time)

        logger.error(f"API 쿼터 타임아웃: {method}")
        return False

    def get_remaining(self, method: str) -> int:
        """남은 토큰 수 조회"""
        with self._lock:
            bucket = self._get_bucket(method)
            return bucket['tokens']


# 글로벌 인스턴스
rate_limiter = RateLimiter()


def rate_limited(method: str):
    """API 호출 쿼터 데코레이터

    사용 예:
        @rate_limited('devices.list')
        def list_devices():
            ...
    """
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            if not rate_limiter.acquire(method):
                raise Exception(
                    f'API 쿼터 초과: {method}'
                )
            return func(*args, **kwargs)
        return wrapper
    return decorator
```

#### 지수 백오프 재시도

```python
"""
retry.py - 429 응답 시 지수 백오프 재시도
"""

import time
import random
import logging
from functools import wraps
from googleapiclient.errors import HttpError

logger = logging.getLogger(__name__)


def retry_with_backoff(
    max_retries: int = 5,
    base_delay: float = 1.0,
    max_delay: float = 60.0
):
    """지수 백오프 재시도 데코레이터

    429 (Too Many Requests) 또는 5xx 오류 시 재시도한다.
    지터(jitter)를 추가하여 Thundering Herd 문제를 방지한다.

    Args:
        max_retries: 최대 재시도 횟수
        base_delay: 기본 대기 시간 (초)
        max_delay: 최대 대기 시간 (초)
    """
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except HttpError as e:
                    status = e.resp.status

                    # 재시도 가능한 오류만 처리
                    if status not in (429, 500, 502, 503, 504):
                        raise

                    if attempt == max_retries:
                        logger.error(
                            f"최대 재시도 초과 ({max_retries}회): "
                            f"{func.__name__}"
                        )
                        raise

                    # 지수 백오프 + 지터
                    delay = min(
                        base_delay * (2 ** attempt)
                        + random.uniform(0, 1),
                        max_delay
                    )

                    logger.warning(
                        f"HTTP {status} 오류, "
                        f"{delay:.1f}초 후 재시도 "
                        f"({attempt + 1}/{max_retries}): "
                        f"{func.__name__}"
                    )
                    time.sleep(delay)

            return None  # 도달하지 않음
        return wrapper
    return decorator
```

---

### 7.2 로깅 및 감사 추적

#### 감사 로그 DB 모델

```python
"""
models/audit_log.py - 감사 로그 모델
"""

from datetime import datetime, timezone
from app import db


class AuditLog(db.Model):
    """감사 로그 - 모든 관리 행위를 기록"""

    __tablename__ = 'audit_logs'

    id = db.Column(db.Integer, primary_key=True)

    # 행위 정보
    action = db.Column(
        db.String(50), nullable=False, index=True
    )  # LOCK, WIPE, POLICY_UPDATE, ENROLL, ...
    device_name = db.Column(
        db.String(200), nullable=True, index=True
    )
    policy_name = db.Column(db.String(200), nullable=True)

    # 실행자 정보
    operator = db.Column(
        db.String(100), nullable=False, default='system'
    )
    operator_ip = db.Column(db.String(45), nullable=True)

    # 상세 정보
    reason = db.Column(db.Text, nullable=True)
    details = db.Column(db.Text, nullable=True)  # JSON 문자열
    operation_name = db.Column(db.String(300), nullable=True)

    # 상태
    status = db.Column(
        db.String(30), nullable=False, default='SENT'
    )  # SENT, COMMAND_EXECUTED, COMMAND_FAILED, ...

    # 타임스탬프
    created_at = db.Column(
        db.DateTime, nullable=False,
        default=lambda: datetime.now(timezone.utc)
    )
    updated_at = db.Column(
        db.DateTime, nullable=True,
        onupdate=lambda: datetime.now(timezone.utc)
    )

    def to_dict(self):
        return {
            'id': self.id,
            'action': self.action,
            'device_name': self.device_name,
            'operator': self.operator,
            'reason': self.reason,
            'status': self.status,
            'operation_name': self.operation_name,
            'created_at': (
                self.created_at.isoformat() if self.created_at else None
            ),
        }


class ComplianceEvent(db.Model):
    """정책 준수 위반 이벤트"""

    __tablename__ = 'compliance_events'

    id = db.Column(db.Integer, primary_key=True)
    device_name = db.Column(
        db.String(200), nullable=False, index=True
    )
    setting_name = db.Column(db.String(100), nullable=False)
    non_compliance_reason = db.Column(
        db.String(50), nullable=False
    )
    current_value = db.Column(db.String(200), nullable=True)
    detected_at = db.Column(
        db.DateTime, nullable=False,
        default=lambda: datetime.now(timezone.utc)
    )
    resolved_at = db.Column(db.DateTime, nullable=True)

    def to_dict(self):
        return {
            'id': self.id,
            'device_name': self.device_name,
            'setting_name': self.setting_name,
            'non_compliance_reason': self.non_compliance_reason,
            'current_value': self.current_value,
            'detected_at': (
                self.detected_at.isoformat()
                if self.detected_at else None
            ),
            'resolved_at': (
                self.resolved_at.isoformat()
                if self.resolved_at else None
            ),
        }


class UsageLog(db.Model):
    """기기 사용 로그"""

    __tablename__ = 'usage_logs'

    id = db.Column(db.Integer, primary_key=True)
    device_name = db.Column(
        db.String(200), nullable=False, index=True
    )
    event_type = db.Column(
        db.String(50), nullable=False, index=True
    )
    event_data = db.Column(db.Text, nullable=True)  # JSON
    event_time = db.Column(
        db.DateTime, nullable=False,
        default=lambda: datetime.now(timezone.utc)
    )
```

#### 로깅 설정

```python
"""
logging_config.py - 구조화된 로깅 설정
"""

import logging
import logging.handlers
import json
from datetime import datetime, timezone


class JSONFormatter(logging.Formatter):
    """JSON 구조화 로그 포맷터"""

    def format(self, record):
        log_entry = {
            'timestamp': datetime.now(
                timezone.utc
            ).isoformat(),
            'level': record.levelname,
            'logger': record.name,
            'message': record.getMessage(),
            'module': record.module,
            'function': record.funcName,
            'line': record.lineno,
        }

        if record.exc_info and record.exc_info[1]:
            log_entry['exception'] = {
                'type': type(record.exc_info[1]).__name__,
                'message': str(record.exc_info[1]),
            }

        return json.dumps(log_entry, ensure_ascii=False)


def setup_logging(log_level: str = 'INFO'):
    """로깅 설정

    - 콘솔: 사람이 읽기 쉬운 형식
    - 파일: JSON 구조화 (로그 수집 도구와 연동)
    - 감사 로그: 별도 파일
    """
    root_logger = logging.getLogger()
    root_logger.setLevel(getattr(logging, log_level))

    # 콘솔 핸들러
    console = logging.StreamHandler()
    console.setFormatter(logging.Formatter(
        '%(asctime)s [%(levelname)s] %(name)s: %(message)s'
    ))
    root_logger.addHandler(console)

    # JSON 파일 핸들러 (일별 로테이션)
    json_handler = logging.handlers.TimedRotatingFileHandler(
        'logs/emm-server.log',
        when='midnight',
        backupCount=30,
        encoding='utf-8'
    )
    json_handler.setFormatter(JSONFormatter())
    root_logger.addHandler(json_handler)

    # 감사 로그 핸들러 (별도 파일)
    audit_logger = logging.getLogger('audit')
    audit_handler = logging.handlers.TimedRotatingFileHandler(
        'logs/audit.log',
        when='midnight',
        backupCount=90,
        encoding='utf-8'
    )
    audit_handler.setFormatter(JSONFormatter())
    audit_logger.addHandler(audit_handler)

    return root_logger
```

---

### 7.3 백업/복구 전략

| 항목 | 전략 | 주기 |
|---|---|---|
| **DB (PostgreSQL)** | `pg_dump` → Cloud Storage 업로드 | 매일 (일일 백업), 1시간마다 (WAL 아카이브) |
| **서비스 계정 키** | Secret Manager에 보관, 로컬 파일은 최소화 | 키 로테이션: 90일마다 |
| **정책 JSON** | Git 저장소에 버전 관리 | 변경 시마다 커밋 |
| **Pub/Sub 메시지** | Dead Letter Queue + Cloud Storage 아카이브 | 실시간 |
| **감사 로그** | 별도 파일 + DB + 외부 로그 서비스 (선택) | 90일 보관 |
| **설정 파일** | `.env` 제외, Terraform/Docker Compose 버전 관리 | 변경 시마다 |

#### DB 백업 스크립트

```bash
#!/bin/bash
# backup_db.sh - PostgreSQL 백업

BACKUP_DIR="/backup/db"
BUCKET="gs://my-project-emm-backups/db"
DATE=$(date +%Y%m%d_%H%M%S)
FILENAME="emm_backup_${DATE}.sql.gz"

# 백업 생성
pg_dump -h localhost -U emm_user emm_db | gzip > "${BACKUP_DIR}/${FILENAME}"

# Cloud Storage 업로드
gsutil cp "${BACKUP_DIR}/${FILENAME}" "${BUCKET}/${FILENAME}"

# 로컬 30일 이상 백업 삭제
find "${BACKUP_DIR}" -name "*.sql.gz" -mtime +30 -delete

# Cloud Storage 90일 이상 백업 삭제 (Lifecycle Rule 권장)
echo "백업 완료: ${FILENAME}"
```

#### 정책 버전 관리

```python
"""
policy_versioning.py - 정책 변경 이력 관리
"""

import json
import hashlib
from datetime import datetime, timezone
from app import db


class PolicyVersion(db.Model):
    """정책 버전 이력"""

    __tablename__ = 'policy_versions'

    id = db.Column(db.Integer, primary_key=True)
    policy_id = db.Column(
        db.String(100), nullable=False, index=True
    )
    version = db.Column(db.Integer, nullable=False)
    policy_json = db.Column(db.Text, nullable=False)
    policy_hash = db.Column(
        db.String(64), nullable=False
    )  # SHA-256
    changed_by = db.Column(
        db.String(100), nullable=False, default='system'
    )
    change_reason = db.Column(db.Text, nullable=True)
    created_at = db.Column(
        db.DateTime, nullable=False,
        default=lambda: datetime.now(timezone.utc)
    )

    @staticmethod
    def save_version(
        policy_id: str,
        policy_body: dict,
        changed_by: str = 'system',
        reason: str = None
    ):
        """정책 새 버전 저장"""
        policy_json = json.dumps(
            policy_body, sort_keys=True, indent=2
        )
        policy_hash = hashlib.sha256(
            policy_json.encode()
        ).hexdigest()

        # 이전 버전과 동일하면 저장하지 않음
        latest = PolicyVersion.query.filter_by(
            policy_id=policy_id
        ).order_by(
            PolicyVersion.version.desc()
        ).first()

        if latest and latest.policy_hash == policy_hash:
            return latest  # 변경 없음

        new_version = (latest.version + 1) if latest else 1

        version = PolicyVersion(
            policy_id=policy_id,
            version=new_version,
            policy_json=policy_json,
            policy_hash=policy_hash,
            changed_by=changed_by,
            change_reason=reason,
        )
        db.session.add(version)
        db.session.commit()

        return version
```

---

### 7.4 보안

#### 7.4.1 서비스 계정 키 관리

| 방법 | 설명 | 권장도 |
|---|---|---|
| **Workload Identity Federation** | 서비스 계정 키 파일 없이 인증. GKE, Cloud Run 등에서 사용 | 가장 권장 |
| **Secret Manager** | GCP Secret Manager에 키 저장, 런타임에 로드 | 권장 |
| **환경변수** | `GOOGLE_APPLICATION_CREDENTIALS` 환경변수로 키 경로 지정 | 개발용 |
| **파일 직접 배치** | 서버에 JSON 키 파일 배치 | 최소한만 사용 |

```python
"""
Secret Manager를 통한 서비스 계정 키 로드
"""

from google.cloud import secretmanager
import json
import tempfile
import os


def load_service_account_key_from_secret_manager(
    project_id: str,
    secret_id: str = 'amapi-service-account-key',
    version: str = 'latest'
) -> str:
    """Secret Manager에서 서비스 계정 키를 로드하여 임시 파일로 저장

    Returns:
        임시 키 파일 경로
    """
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/{project_id}/secrets/{secret_id}/versions/{version}"

    response = client.access_secret_version(request={"name": name})
    key_data = response.payload.data.decode("UTF-8")

    # 임시 파일에 저장
    temp_file = tempfile.NamedTemporaryFile(
        mode='w',
        suffix='.json',
        delete=False
    )
    temp_file.write(key_data)
    temp_file.close()

    os.environ['GOOGLE_APPLICATION_CREDENTIALS'] = temp_file.name

    return temp_file.name
```

#### 7.4.2 API 인증 (관리 콘솔 보호)

```python
"""
auth_middleware.py - 관리 콘솔 API 인증 미들웨어
"""

from functools import wraps
from flask import request, jsonify, g
import jwt
import os
import logging

logger = logging.getLogger(__name__)

JWT_SECRET = os.getenv('JWT_SECRET', 'change-this-in-production')
JWT_ALGORITHM = 'HS256'


def require_auth(f):
    """JWT 인증 미들웨어

    요청 헤더에 유효한 JWT 토큰이 있어야 접근 가능하다.

    Header:
        Authorization: Bearer <token>
    """
    @wraps(f)
    def decorated(*args, **kwargs):
        token = None

        # Authorization 헤더에서 토큰 추출
        auth_header = request.headers.get('Authorization', '')
        if auth_header.startswith('Bearer '):
            token = auth_header.split(' ')[1]

        if not token:
            return jsonify({
                'error': '인증 토큰이 필요합니다.'
            }), 401

        try:
            payload = jwt.decode(
                token, JWT_SECRET, algorithms=[JWT_ALGORITHM]
            )
            g.current_user = payload
        except jwt.ExpiredSignatureError:
            return jsonify({
                'error': '토큰이 만료되었습니다.'
            }), 401
        except jwt.InvalidTokenError:
            return jsonify({
                'error': '유효하지 않은 토큰입니다.'
            }), 401

        return f(*args, **kwargs)

    return decorated


def require_role(role: str):
    """역할 기반 접근 제어 미들웨어

    사용 예:
        @require_auth
        @require_role('admin')
        def wipe_device():
            ...
    """
    def decorator(f):
        @wraps(f)
        def decorated(*args, **kwargs):
            user = getattr(g, 'current_user', None)
            if not user:
                return jsonify({'error': '인증이 필요합니다.'}), 401

            user_role = user.get('role', 'viewer')
            role_hierarchy = {
                'viewer': 0,
                'operator': 1,
                'admin': 2,
                'superadmin': 3,
            }

            if role_hierarchy.get(user_role, 0) < role_hierarchy.get(role, 0):
                return jsonify({
                    'error': f'{role} 이상의 권한이 필요합니다.'
                }), 403

            return f(*args, **kwargs)
        return decorated
    return decorator
```

#### 7.4.3 HTTPS 및 보안 헤더

```python
"""
security_headers.py - 보안 헤더 설정
"""

from flask import Flask


def configure_security(app: Flask):
    """보안 관련 설정 적용"""

    @app.after_request
    def add_security_headers(response):
        # HTTPS 강제
        response.headers['Strict-Transport-Security'] = (
            'max-age=31536000; includeSubDomains'
        )
        # XSS 방어
        response.headers['X-Content-Type-Options'] = 'nosniff'
        response.headers['X-Frame-Options'] = 'DENY'
        response.headers['X-XSS-Protection'] = '1; mode=block'
        # CSP
        response.headers['Content-Security-Policy'] = (
            "default-src 'self'; "
            "script-src 'self'; "
            "style-src 'self' 'unsafe-inline'; "
            "img-src 'self' data:; "
            "connect-src 'self'"
        )
        # Referrer
        response.headers['Referrer-Policy'] = 'strict-origin-when-cross-origin'
        # Cache
        if '/api/' in str(response.headers.get('Location', '')):
            response.headers['Cache-Control'] = (
                'no-store, no-cache, must-revalidate'
            )

        return response
```

#### 7.4.4 보안 체크리스트

| 항목 | 설명 | 상태 |
|---|---|---|
| HTTPS 필수 | 모든 통신 TLS 1.2+ 이상 | [ ] |
| 서비스 계정 키 보호 | Secret Manager 또는 Workload Identity 사용 | [ ] |
| JWT 시크릿 | 강력한 랜덤 값 사용, 환경변수 관리 | [ ] |
| CORS 제한 | 허용 도메인 명시적 지정 | [ ] |
| API 인증 | 모든 엔드포인트 인증 필수 | [ ] |
| 역할 기반 접근 | WIPE 등 위험 명령은 admin 이상만 | [ ] |
| 입력 검증 | 모든 API 입력 유효성 검사 | [ ] |
| SQL Injection 방지 | ORM 사용, raw query 금지 | [ ] |
| 로그에 비밀 정보 제외 | 비밀번호, 키 등 마스킹 | [ ] |
| 의존성 취약점 스캔 | `pip-audit`, `npm audit` 정기 실행 | [ ] |
| 서비스 계정 키 로테이션 | 90일 주기 교체 | [ ] |
| 방화벽 | EMM 서버 접근 제한 (IP 허용 목록) | [ ] |

---

## 8. Phase 5 완료 체크리스트

### 정책 관리

- [ ] AMAPI 정책 필드 이해 및 문서화 완료
- [ ] 키오스크 모드 정책 템플릿 작성 및 테스트
- [ ] 일반 업무용 기기 정책 템플릿 작성 및 테스트
- [ ] BYOD (Work Profile) 정책 템플릿 작성 및 테스트
- [ ] 최소 보안 정책 템플릿 작성 및 테스트
- [ ] 정책 CRUD API 엔드포인트 구현
- [ ] 정책 버전 관리 구현
- [ ] 정책 변경 시 기기 즉시 반영 확인

### 기기 명령

- [ ] LOCK (원격 잠금) 구현 및 테스트
- [ ] RESET_PASSWORD (비밀번호 재설정) 구현 및 테스트
- [ ] REBOOT (원격 재부팅) 구현 및 테스트
- [ ] WIPE (공장 초기화) 구현 및 테스트 (이중 확인 포함)
- [ ] 명령 상태 확인 (Operations) 구현
- [ ] 명령 REST API 엔드포인트 구현
- [ ] 명령 실행 감사 로그 기록

### Pub/Sub 모니터링

- [ ] Pub/Sub 토픽 및 구독 설정
- [ ] 구독자 프로세스 구현
- [ ] ENROLLMENT 이벤트 처리
- [ ] STATUS_REPORT 이벤트 처리
- [ ] COMMAND 이벤트 처리
- [ ] COMPLIANCE 이벤트 처리
- [ ] DB 저장 로직 구현
- [ ] Slack 알림 연동
- [ ] 이메일 알림 연동
- [ ] systemd/Supervisor로 서비스 등록
- [ ] Dead Letter Queue 설정

### 기기 상태 조회

- [ ] devices.get API 연동
- [ ] 하드웨어/소프트웨어 정보 파싱
- [ ] 배터리/스토리지 상태 파싱
- [ ] 설치된 앱 목록 파싱
- [ ] 정책 준수 상태 파싱
- [ ] 대시보드 데이터 수집 API
- [ ] 기기 상태 DB 동기화

### 웹 관리 콘솔

- [ ] 프론트엔드 프로젝트 초기화 (Vite + React + TypeScript)
- [ ] 대시보드 화면 구현
- [ ] 기기 목록 화면 구현 (검색, 필터, 정렬)
- [ ] 기기 상세 화면 구현 (정보, 명령, 로그)
- [ ] 정책 편집기 구현 (폼 UI + JSON 에디터)
- [ ] QR 코드 생성기 구현
- [ ] 인증/인가 구현

### 운영

- [ ] API 쿼터 관리 구현 (Rate Limiter)
- [ ] 지수 백오프 재시도 구현
- [ ] 구조화 로깅 설정
- [ ] 감사 로그 DB 모델 및 API
- [ ] DB 백업 스크립트 설정
- [ ] 보안 헤더 적용
- [ ] JWT 인증 미들웨어 적용
- [ ] 역할 기반 접근 제어 적용
- [ ] HTTPS 적용
- [ ] 서비스 계정 키 안전 관리

---

## 참고 링크

- 이전 단계: [Phase 4: 기기 프로비저닝](./phase-4-provisioning.md)
- 전체 개요: [README (옵션 A 구현 계획)](./README.md)

## 참고 자료

- [Android Management API - Policy 레퍼런스](https://developers.google.com/android/management/reference/rest/v1/enterprises.policies)
- [Android Management API - Device 레퍼런스](https://developers.google.com/android/management/reference/rest/v1/enterprises.devices)
- [Android Management API - Command 레퍼런스](https://developers.google.com/android/management/reference/rest/v1/enterprises.devices/issueCommand)
- [Pub/Sub 빠른 시작](https://cloud.google.com/pubsub/docs/quickstart-client-libraries)
- [Open Network Configuration 스펙](https://chromium.googlesource.com/chromium/src/+/main/components/onc/docs/onc_spec.md)
- [Google API Python Client](https://github.com/googleapis/google-api-python-client)
