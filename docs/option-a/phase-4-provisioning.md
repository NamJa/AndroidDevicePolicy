# Phase 4: 기기 프로비저닝

> 공장 초기화된 기기를 QR 코드로 프로비저닝하여 관리 대상으로 등록하는 절차

## 목차

1. [프로비저닝 개요](#1-프로비저닝-개요)
2. [QR 코드 프로비저닝 상세 절차](#2-qr-코드-프로비저닝-상세-절차)
3. [QR 코드 JSON 페이로드 구조](#3-qr-코드-json-페이로드-구조)
4. [WiFi 설정 옵션](#4-wifi-설정-옵션)
5. [Enrollment Token 상세 옵션](#5-enrollment-token-상세-옵션)
6. [Zero-touch Enrollment](#6-zero-touch-enrollment)
7. [NFC 프로비저닝](#7-nfc-프로비저닝)
8. [트러블슈팅 가이드](#8-트러블슈팅-가이드)
9. [기기별 참고사항](#9-기기별-참고사항)
10. [프로비저닝 검증 절차](#10-프로비저닝-검증-절차)
11. [Phase 4 완료 체크리스트](#11-phase-4-완료-체크리스트)

---

## 1. 프로비저닝 개요

### 1.1 프로비저닝이란?

프로비저닝(Provisioning)은 기기를 "관리 대상"으로 등록하는 과정이다. AMAPI에서는 이 과정에서 Google의 Android Device Policy (ADP) 앱이 자동으로 설치되고, 기기가 Enterprise에 바인딩된다.

### 1.2 프로비저닝 방법 비교

| 방법 | 사전 준비 | 대량 배포 | 사용자 개입 | Android 요구사항 |
|---|---|---|---|---|
| **QR 코드** | EMM 서버에서 QR 생성 | 중간 (현장 작업 필요) | 공장초기화 + 7탭 + QR 스캔 | 7.0+ |
| **Zero-touch** | Google Zero-touch 포털 등록 | 높음 (완전 자동) | 없음 (전원 켜기만) | 8.0+ (Pixel), 9.0+ (기타) |
| **NFC** | NFC 프로그래머 앱 필요 | 낮음 | 공장초기화 + NFC 탭 | 6.0+ |
| **DPC identifier** | Google 계정 필요 | 낮음 | 계정 추가 화면에서 입력 | 5.1+ |

### 1.3 권장 방법

```
소규모 (< 50대):  QR 코드 프로비저닝
중규모 (50~500대): QR 코드 + 현장 담당자 매뉴얼
대규모 (> 500대):  Zero-touch Enrollment (가능한 경우)
```

---

## 2. QR 코드 프로비저닝 상세 절차

### 2.1 전체 흐름 다이어그램

```
┌──────────────────────────────────────────────────────────┐
│  사전 준비 (EMM 서버)                                      │
│  1. 정책 생성                                              │
│  2. Enrollment Token 생성                                  │
│  3. QR 코드 생성/인쇄                                      │
└──────────────────────┬───────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────┐
│  기기 프로비저닝 (현장)                                     │
│  4. 기기 공장 초기화                                       │
│  5. 환영 화면에서 7번 탭                                    │
│  6. QR 코드 스캔                                           │
│  7. WiFi 연결 (QR에 포함 또는 수동)                         │
│  8. Android Device Policy 다운로드/설치                     │
│  9. Device Owner 등록                                      │
│  10. 정책 적용                                             │
│  11. 앱 자동 설치                                          │
│  12. 프로비저닝 완료                                        │
└──────────────────────────────────────────────────────────┘
```

### 2.2 단계별 상세 설명

#### Step 4: 기기 공장 초기화

```
방법 A: 설정에서 초기화
────────────────────
설정 → 일반 관리 → 초기화 → 공장 초기화
(기기에 따라 경로가 다를 수 있음)

방법 B: 리커버리 모드에서 초기화
────────────────────
1. 기기 전원 끄기
2. 전원 + 볼륨 업 동시 길게 누르기 (기기마다 다름)
   - Samsung: 전원 + 볼륨 업 + Bixby(홈)
   - Pixel: 전원 + 볼륨 다운
3. 리커버리 메뉴에서 "Wipe data/factory reset" 선택
4. "Yes" 확인
5. "Reboot system now" 선택

방법 C: adb 명령 (개발 시)
────────────────────
adb shell am broadcast -a android.intent.action.FACTORY_RESET
```

> **주의:** FRP(Factory Reset Protection)가 활성화되어 있으면 이전에 로그인된 Google 계정 인증이 필요할 수 있다. 프로비저닝 전에 Google 계정을 제거하거나 FRP를 비활성화할 것.

#### Step 5: 환영 화면에서 7번 탭

```
[화면 설명]

┌─────────────────────────────┐
│                             │
│                             │
│      ● ● ● (로고)          │
│                             │
│     환영합니다              │
│     (또는 "Hi there")       │
│                             │
│     [시작] 버튼             │
│                             │
│    ← 여기 빈 공간을         │
│       7번 빠르게 탭         │
│                             │
└─────────────────────────────┘

- "환영합니다" 또는 "Hi there" 텍스트 주변의 빈 공간을 탭
- 7번 빠르게 탭하면 QR 코드 리더가 활성화됨
- 너무 느리면 인식 안됨 (약 3초 이내에 7번)
- Android 9+에서는 "시작" 버튼이 아닌 빈 공간 어디든 가능
- 일부 기기에서는 6번만으로도 활성화됨
```

> **팁:** 일부 기기(특히 중국 제조사)에서는 이 방법이 동작하지 않을 수 있다. 이 경우 NFC 프로비저닝이나 DPC identifier 방법을 사용한다.

#### Step 6: QR 코드 스캔

```
[화면 설명]

┌─────────────────────────────┐
│                             │
│   QR 코드를 스캔하세요       │
│                             │
│  ┌───────────────────────┐  │
│  │                       │  │
│  │    [카메라 뷰파인더]   │  │
│  │                       │  │
│  │    QR 코드를 여기에    │  │
│  │    비추세요            │  │
│  │                       │  │
│  └───────────────────────┘  │
│                             │
└─────────────────────────────┘

- 카메라가 자동으로 활성화됨
- EMM 서버에서 생성한 QR 코드를 카메라에 비춤
- QR 코드가 인식되면 자동으로 다음 단계로 진행
- 화면이 어두운 환경에서는 QR 코드가 인식이 잘 안됨 → 밝기 조절
- QR 코드 이미지가 너무 작으면 인식 안됨 → 최소 3cm x 3cm 이상
```

#### Step 7: WiFi 연결

```
경우 1: QR 코드에 WiFi 정보가 포함된 경우
──────────────────────────────────────────
- 자동으로 WiFi에 연결됨
- 사용자 개입 불필요
- 연결 실패 시 수동 WiFi 설정 화면이 나타남

경우 2: QR 코드에 WiFi 정보가 없는 경우
──────────────────────────────────────────
- WiFi 네트워크 선택 화면이 나타남
- 네트워크 선택 → 비밀번호 입력 → 연결

경우 3: 모바일 데이터 사용
──────────────────────────────────────────
- SIM 카드가 삽입되어 있으면 모바일 데이터로 진행 가능
- 단, 다운로드 용량이 크므로 WiFi 권장
```

#### Step 8-12: 자동 진행

```
[8] Android Device Policy 다운로드
┌─────────────────────────────┐
│                             │
│  기기 설정 중...             │
│                             │
│  ████████████░░░░░  70%     │
│                             │
│  Android Device Policy를    │
│  다운로드하고 있습니다       │
│                             │
└─────────────────────────────┘

[9] Device Owner 등록
┌─────────────────────────────┐
│                             │
│  회사에서 이 기기를           │
│  관리합니다                  │
│                             │
│  "My Company"이(가) 이 기기를│
│  관리합니다. 관리자는        │
│  다음을 수행할 수 있습니다:  │
│  - 앱 설치/제거              │
│  - 기기 설정 변경             │
│  - 기기 데이터 삭제           │
│                             │
│        [동의 및 계속]        │
│                             │
└─────────────────────────────┘

[10] 정책 적용
┌─────────────────────────────┐
│                             │
│  기기 설정 중...             │
│                             │
│  ████████████████░░  85%    │
│                             │
│  보안 정책을 적용하고        │
│  있습니다                    │
│                             │
└─────────────────────────────┘

[11] 앱 설치
┌─────────────────────────────┐
│                             │
│  앱 설치 중...               │
│                             │
│  ████████████████████ 100%  │
│                             │
│  사내 업무 앱을 설치하고     │
│  있습니다 (1/2)              │
│                             │
└─────────────────────────────┘

[12] 프로비저닝 완료
┌─────────────────────────────┐
│                             │
│  설정 완료!                  │
│                             │
│  기기를 사용할 준비가        │
│  되었습니다.                 │
│                             │
│        [완료]                │
│                             │
└─────────────────────────────┘

총 소요 시간: 약 5~15분 (네트워크 속도에 따라 다름)
```

---

## 3. QR 코드 JSON 페이로드 구조

### 3.1 전체 필드 참조

```json
{
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
        "com.google.android.apps.work.clouddpc/.receivers.CloudDeviceAdminReceiver",

    "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
        "I5YvS0O5hXY46mb01BlRjq4oJJGs2kuUcHvVkAPEXlg",

    "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
        "https://play.google.com/managed/downloadManagingApp?identifier=setup",

    "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
        "com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN":
            "YOUR_ENROLLMENT_TOKEN_VALUE"
    },

    "android.app.extra.PROVISIONING_WIFI_SSID": "Company-WiFi",
    "android.app.extra.PROVISIONING_WIFI_PASSWORD": "wifi-password",
    "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "WPA",
    "android.app.extra.PROVISIONING_WIFI_HIDDEN": false,
    "android.app.extra.PROVISIONING_WIFI_PAC_URL": "",
    "android.app.extra.PROVISIONING_WIFI_PROXY_HOST": "",
    "android.app.extra.PROVISIONING_WIFI_PROXY_PORT": 0,
    "android.app.extra.PROVISIONING_WIFI_PROXY_BYPASS": "",

    "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
    "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
    "android.app.extra.PROVISIONING_LOCAL_TIME": 1712534400000,
    "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": false,
    "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true
}
```

### 3.2 필드 상세 설명

| 필드 | 필수 | 설명 |
|---|---|---|
| `PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME` | 필수 | DPC의 ComponentName. AMAPI는 항상 Google의 CloudDPC 사용 |
| `PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM` | 필수 | DPC APK의 서명 체크섬 |
| `PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION` | 필수 | DPC APK 다운로드 URL |
| `PROVISIONING_ADMIN_EXTRAS_BUNDLE` | 필수 | DPC에 전달할 추가 데이터 (enrollment token 포함) |
| `PROVISIONING_WIFI_SSID` | 선택 | WiFi 네트워크 SSID |
| `PROVISIONING_WIFI_PASSWORD` | 선택 | WiFi 비밀번호 |
| `PROVISIONING_WIFI_SECURITY_TYPE` | 선택 | 보안 타입 (NONE, WEP, WPA, WPA2, EAP) |
| `PROVISIONING_WIFI_HIDDEN` | 선택 | 숨겨진 네트워크 여부 |
| `PROVISIONING_WIFI_PAC_URL` | 선택 | 프록시 자동 설정 URL |
| `PROVISIONING_WIFI_PROXY_HOST` | 선택 | 프록시 호스트 |
| `PROVISIONING_WIFI_PROXY_PORT` | 선택 | 프록시 포트 |
| `PROVISIONING_WIFI_PROXY_BYPASS` | 선택 | 프록시 바이패스 목록 |
| `PROVISIONING_LOCALE` | 선택 | 기기 로케일 (예: ko_KR) |
| `PROVISIONING_TIME_ZONE` | 선택 | 타임존 (예: Asia/Seoul) |
| `PROVISIONING_LOCAL_TIME` | 선택 | 현재 시간 (밀리초) |
| `PROVISIONING_SKIP_ENCRYPTION` | 선택 | 암호화 건너뛰기 (true/false) |
| `PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED` | 선택 | 시스템 앱 유지 여부 |

### 3.3 최소 필수 페이로드

```json
{
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
        "com.google.android.apps.work.clouddpc/.receivers.CloudDeviceAdminReceiver",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
        "I5YvS0O5hXY46mb01BlRjq4oJJGs2kuUcHvVkAPEXlg",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
        "https://play.google.com/managed/downloadManagingApp?identifier=setup",
    "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
        "com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN":
            "TOKEN_VALUE"
    }
}
```

> WiFi 정보를 생략하면 기기가 사용자에게 WiFi 설정을 요청한다.

---

## 4. WiFi 설정 옵션

### 4.1 WPA/WPA2 (가장 일반적)

```python
def generate_qr_wpa(token_value, ssid, password):
    """WPA/WPA2 WiFi 설정 포함 QR 페이로드"""
    return {
        'android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME':
            'com.google.android.apps.work.clouddpc/.receivers.CloudDeviceAdminReceiver',
        'android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM':
            'I5YvS0O5hXY46mb01BlRjq4oJJGs2kuUcHvVkAPEXlg',
        'android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION':
            'https://play.google.com/managed/downloadManagingApp?identifier=setup',
        'android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE': {
            'com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN': token_value,
        },
        'android.app.extra.PROVISIONING_WIFI_SSID': ssid,
        'android.app.extra.PROVISIONING_WIFI_PASSWORD': password,
        'android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE': 'WPA',
    }
```

### 4.2 WEP (레거시, 비권장)

```python
def generate_qr_wep(token_value, ssid, password):
    """WEP WiFi 설정 (보안 취약, 비권장)"""
    payload = generate_qr_base(token_value)
    payload.update({
        'android.app.extra.PROVISIONING_WIFI_SSID': ssid,
        'android.app.extra.PROVISIONING_WIFI_PASSWORD': password,
        'android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE': 'WEP',
    })
    return payload
```

### 4.3 EAP (엔터프라이즈 WiFi - 802.1X)

```python
def generate_qr_eap(token_value, ssid, identity, password,
                     eap_method='PEAP', phase2='MSCHAPV2'):
    """EAP/802.1X 엔터프라이즈 WiFi 설정

    주의: QR 코드 프로비저닝에서 EAP 직접 설정은 제한적이다.
    일반적으로 프로비저닝 시에는 게스트 WiFi(WPA)로 연결하고,
    프로비저닝 완료 후 AMAPI 정책으로 EAP WiFi를 설정하는 것이 권장된다.
    """
    payload = generate_qr_base(token_value)
    payload.update({
        'android.app.extra.PROVISIONING_WIFI_SSID': ssid,
        'android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE': 'EAP',
        # EAP 상세 설정은 QR 코드에서 제한적으로 지원됨
        # 프로비저닝 후 AMAPI 정책의 openNetworkConfiguration으로 설정 권장
    })
    return payload
```

### 4.4 숨겨진 네트워크

```python
def generate_qr_hidden_wifi(token_value, ssid, password):
    """숨겨진 WiFi 네트워크 설정"""
    payload = generate_qr_base(token_value)
    payload.update({
        'android.app.extra.PROVISIONING_WIFI_SSID': ssid,
        'android.app.extra.PROVISIONING_WIFI_PASSWORD': password,
        'android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE': 'WPA',
        'android.app.extra.PROVISIONING_WIFI_HIDDEN': True,
    })
    return payload
```

### 4.5 프록시 설정 포함

```python
def generate_qr_with_proxy(token_value, ssid, password,
                            proxy_host, proxy_port, proxy_bypass=''):
    """프록시 설정이 필요한 네트워크 환경"""
    payload = generate_qr_base(token_value)
    payload.update({
        'android.app.extra.PROVISIONING_WIFI_SSID': ssid,
        'android.app.extra.PROVISIONING_WIFI_PASSWORD': password,
        'android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE': 'WPA',
        'android.app.extra.PROVISIONING_WIFI_PROXY_HOST': proxy_host,
        'android.app.extra.PROVISIONING_WIFI_PROXY_PORT': proxy_port,
        'android.app.extra.PROVISIONING_WIFI_PROXY_BYPASS': proxy_bypass,
    })
    return payload
```

### 4.6 WiFi 없이 모바일 데이터 사용

```python
def generate_qr_no_wifi(token_value):
    """WiFi 정보 없이 생성 - 모바일 데이터 또는 수동 WiFi 선택

    SIM 카드가 삽입된 기기에서 모바일 데이터로 프로비저닝하거나,
    사용자가 수동으로 WiFi를 선택하도록 한다.
    """
    return generate_qr_base(token_value)
    # WiFi 관련 필드를 생략하면 된다
```

---

## 5. Enrollment Token 상세 옵션

### 5.1 토큰 생성 옵션 전체 참조

```python
# Enrollment Token 생성 시 사용 가능한 모든 옵션
token_body = {
    # 필수: 적용할 정책
    'policyName': 'enterprises/LC0xxx/policies/default-policy',

    # 토큰 유효기간 (기본: 1시간)
    # 최소: 1분(60s), 최대: 약 10000년
    'duration': '86400s',  # 24시간

    # 1회용 토큰 여부
    # true: 1대의 기기만 등록 가능
    # false: 여러 기기에 재사용 가능 (기본)
    'oneTimeOnly': False,

    # 개인 사용 허용 여부
    # PERSONAL_USAGE_ALLOWED: Work Profile 모드 (개인+업무 분리)
    # PERSONAL_USAGE_DISALLOWED: Fully Managed Device (완전 관리, 기본)
    'allowPersonalUsage': 'PERSONAL_USAGE_DISALLOWED',

    # 커스텀 데이터 (최대 1024자)
    # 기기 식별, 부서, 위치 등의 메타데이터 전달용
    'additionalData': 'floor:2,dept:engineering,asset:A001',

    # 사용자 정보 (선택)
    'user': {
        'accountIdentifier': 'user@company.com',
    },
}
```

### 5.2 토큰 유효기간 전략

| 시나리오 | 권장 duration | oneTimeOnly | 이유 |
|---|---|---|---|
| 현장 일괄 프로비저닝 | `86400s` (24시간) | `false` | 하루 동안 여러 기기 등록 |
| 원격 배송 기기 | `604800s` (7일) | `true` | 배송 기간 고려, 1대만 |
| 상시 프로비저닝 스테이션 | `2592000s` (30일) | `false` | 장기 사용, 다회 |
| 보안이 중요한 기기 | `3600s` (1시간) | `true` | 짧은 유효기간, 1회 |

### 5.3 Fully Managed vs Work Profile

```
Fully Managed Device (PERSONAL_USAGE_DISALLOWED)
────────────────────────────────────────────────
- 기기 전체를 조직이 관리
- 개인 앱 설치 불가 (정책에 따라)
- 공장 초기화 제어 가능
- 카메라, USB 등 하드웨어 제어 가능
- 적합: 회사 소유 기기, 키오스크, 배달 기기

┌─────────────────────────────┐
│     관리 영역 (전체)         │
│  ┌───────────────────────┐  │
│  │ 업무 앱               │  │
│  │ Chrome (관리됨)       │  │
│  │ 사내 앱               │  │
│  └───────────────────────┘  │
│  ┌───────────────────────┐  │
│  │ 시스템 앱 (제한됨)    │  │
│  └───────────────────────┘  │
└─────────────────────────────┘


Work Profile (PERSONAL_USAGE_ALLOWED)
────────────────────────────────────────────────
- 개인 프로필과 업무 프로필 분리
- 개인 앱/데이터와 업무 앱/데이터 격리
- 사용자가 개인 영역은 자유롭게 사용
- 적합: BYOD (Bring Your Own Device)

┌─────────────────────────────┐
│  개인 영역                   │
│  ┌───────────────────────┐  │
│  │ 개인 앱 (자유)        │  │
│  │ 카카오톡, 게임 등      │  │
│  └───────────────────────┘  │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  │
│  업무 영역 (관리됨)          │
│  ┌───────────────────────┐  │
│  │ 업무 앱 (강제 설치)   │  │
│  │ 업무 Chrome           │  │
│  │ 사내 앱               │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

### 5.4 additionalData 활용

```python
# 토큰에 메타데이터 포함하여 기기 자동 분류
import json

# 방법 1: 단순 문자열
additional_data = 'floor:2,dept:engineering,asset:A001'

# 방법 2: JSON 문자열 (1024자 제한 주의)
additional_data = json.dumps({
    'floor': 2,
    'department': 'engineering',
    'asset_id': 'A001',
    'location': 'Seoul HQ',
})

# 토큰 생성
token = amapi.create_enrollment_token(
    policy_id='default-policy',
    duration='86400s',
)

# additionalData는 기기가 등록된 후
# device.enrollmentTokenData 필드에서 확인 가능
```

---

## 6. Zero-touch Enrollment

QR 코드 없이 기기를 전원만 켜면 자동으로 프로비저닝되는 방법이다.

### 6.1 사전 요구사항

- Zero-touch 포털 접근 권한 (리셀러를 통해 구매한 기기)
- Android 8.0+ (Pixel), Android 9.0+ (기타 제조사)
- 기기가 Zero-touch 지원 리셀러에서 구매되었어야 함

### 6.2 지원 제조사/리셀러

| 제조사 | Zero-touch 지원 |
|---|---|
| Google Pixel | 모든 모델 (Android 8.0+) |
| Samsung | Galaxy S/A/Tab 시리즈 (Android 9.0+) |
| LG | V/G/K 시리즈 (Android 9.0+) |
| Sony | Xperia 시리즈 |
| Motorola | moto g/e 시리즈 |
| Nokia | HMD 기기 |

### 6.3 설정 절차

```
Step 1: Zero-touch 포털 접속
─────────────────────────────
1. https://partner.android.com/zerotouch 접속
2. 조직 관리자 계정으로 로그인
3. 리셀러가 기기 IMEI를 등록해 두어야 함

Step 2: EMM 구성 프로필 생성
─────────────────────────────
1. "구성" 탭 → "+" 버튼
2. EMM DPC: "Android Device Policy" 선택
3. DPC 추가 항목에 enrollment token 입력:
   {
     "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
       "com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN":
         "TOKEN_VALUE"
     }
   }
4. 회사 이름, 지원 이메일, 전화번호 입력
5. "적용"

Step 3: 기기에 구성 프로필 할당
─────────────────────────────
1. "기기" 탭 → 기기 선택 (IMEI로 검색)
2. "구성 프로필" 할당
3. "업데이트"

Step 4: 기기 프로비저닝
─────────────────────────────
1. 기기 전원 켜기 (공장 초기화 상태)
2. WiFi 연결
3. 자동으로 Zero-touch 구성 다운로드
4. Android Device Policy 설치
5. 정책 적용
6. 완료 (사용자 개입 없음!)
```

### 6.4 Zero-touch API (Python)

```python
# Zero-touch Enrollment API는 별도의 API이다
# AMAPI와 별개로 호출해야 함

from google.oauth2 import service_account
from googleapiclient.discovery import build

credentials = service_account.Credentials.from_service_account_file(
    'service-account-key.json',
    scopes=['https://www.googleapis.com/auth/androidworkzerotouchemm']
)

zt_service = build(
    'androiddeviceprovisioning', 'v1',
    credentials=credentials,
)

# 고객 목록 조회
customers = zt_service.customers().list().execute()

# 기기 목록 조회
customer_account = customers['customers'][0]['companyId']
devices = zt_service.customers().devices().list(
    parent=f'customers/{customer_account}'
).execute()
```

---

## 7. NFC 프로비저닝

Android 6.0+ 기기에서 사용 가능한 NFC 기반 프로비저닝 방법이다.

### 7.1 NFC 프로비저닝 흐름

```
1. "프로그래머" 기기 (NFC 태그 전송용): NFC 앱에 프로비저닝 데이터 준비
2. 대상 기기: 공장 초기화 → 환영 화면
3. 두 기기를 NFC로 탭 (뒷면끼리 접촉)
4. 프로비저닝 데이터 전송
5. 이후 과정은 QR 코드와 동일
```

### 7.2 NFC 프로그래머 앱 구현 (Android/Kotlin)

```kotlin
// NFC 프로그래머 앱 - 프로비저닝 데이터를 NFC로 전송
class NfcProvisioningActivity : AppCompatActivity(), NfcAdapter.CreateNdefMessageCallback {

    private val enrollmentToken = "YOUR_ENROLLMENT_TOKEN"
    private val wifiSsid = "Company-WiFi"
    private val wifiPassword = "password123"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val nfcAdapter = NfcAdapter.getDefaultAdapter(this)
        nfcAdapter?.setNdefPushMessageCallback(this, this)
    }

    override fun createNdefMessage(event: NfcEvent): NdefMessage {
        val properties = Properties()

        // 필수 필드
        properties.setProperty(
            DevicePolicyManager.EXTRA_PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME,
            "com.google.android.apps.work.clouddpc/.receivers.CloudDeviceAdminReceiver"
        )
        properties.setProperty(
            DevicePolicyManager.EXTRA_PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM,
            "I5YvS0O5hXY46mb01BlRjq4oJJGs2kuUcHvVkAPEXlg"
        )
        properties.setProperty(
            DevicePolicyManager.EXTRA_PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION,
            "https://play.google.com/managed/downloadManagingApp?identifier=setup"
        )

        // WiFi 설정
        properties.setProperty(
            DevicePolicyManager.EXTRA_PROVISIONING_WIFI_SSID,
            wifiSsid
        )
        properties.setProperty(
            DevicePolicyManager.EXTRA_PROVISIONING_WIFI_PASSWORD,
            wifiPassword
        )
        properties.setProperty(
            DevicePolicyManager.EXTRA_PROVISIONING_WIFI_SECURITY_TYPE,
            "WPA"
        )

        // Enrollment Token
        properties.setProperty(
            "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE",
            """{"com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN":"$enrollmentToken"}"""
        )

        val stream = ByteArrayOutputStream()
        properties.store(stream, "NFC Provisioning")
        val bytes = stream.toByteArray()

        val record = NdefRecord(
            NdefRecord.TNF_MIME_MEDIA,
            "application/com.android.managedprovisioning".toByteArray(),
            null,
            bytes
        )

        return NdefMessage(arrayOf(record))
    }
}
```

### 7.3 NFC vs QR 코드 비교

| 항목 | NFC | QR 코드 |
|---|---|---|
| Android 버전 | 6.0+ | 7.0+ |
| 필요 장비 | NFC 지원 "프로그래머" 기기 | 화면 또는 인쇄물 |
| 속도 | 빠름 (탭 1회) | 빠름 (스캔 1회) |
| 대량 프로비저닝 | 비효율적 (1:1 접촉 필요) | 효율적 (QR 인쇄 후 여러 기기) |
| 보안 | 물리적 접촉 필요 | QR 이미지 유출 위험 |
| 권장 시나리오 | 소규모, 보안 중시 | 일반적 대부분의 경우 |

---

## 8. 트러블슈팅 가이드

### 8.1 QR 코드 인식 문제

| 증상 | 원인 | 해결 |
|---|---|---|
| 7번 탭해도 QR 리더 안 나옴 | 탭 속도가 너무 느림 | 3초 이내로 빠르게 7번 탭 |
| 7번 탭해도 QR 리더 안 나옴 | 기기가 공장 초기화 상태가 아님 | 완전한 공장 초기화 재수행 |
| 7번 탭해도 QR 리더 안 나옴 | 기기/OS가 QR 프로비저닝 미지원 | NFC 또는 DPC identifier 사용 |
| QR 코드 스캔 안됨 | QR 이미지가 너무 작음 | 최소 3cm x 3cm 이상으로 출력 |
| QR 코드 스캔 안됨 | 화면 밝기 부족 | 화면에서 보여줄 경우 밝기 최대 |
| QR 코드 스캔 안됨 | QR 코드 해상도 낮음 | `box_size=10` 이상으로 생성 |
| QR 코드 스캔 후 오류 | JSON 형식 오류 | QR payload JSON 유효성 검사 |
| QR 코드 스캔 후 오류 | 체크섬 불일치 | `SIGNATURE_CHECKSUM` 값 확인 |

### 8.2 WiFi 연결 문제

| 증상 | 원인 | 해결 |
|---|---|---|
| WiFi 연결 실패 | SSID 오타 | QR payload의 SSID 확인 |
| WiFi 연결 실패 | 비밀번호 오류 | QR payload의 PASSWORD 확인 |
| WiFi 연결 실패 | 보안 타입 불일치 | WPA/WPA2 구분 확인 |
| WiFi 연결 실패 | 5GHz만 지원하는 AP | 2.4GHz 대역도 활성화 |
| WiFi 연결 실패 | MAC 필터링 | AP에서 MAC 필터링 해제 또는 허용 |
| WiFi 연결 실패 | 기업 네트워크(802.1X) | 프로비저닝용 게스트 WiFi 사용 |
| WiFi 연결은 되나 인터넷 안됨 | Captive Portal(로그인 페이지) | 인증 없는 WiFi 사용 |
| WiFi 연결은 되나 인터넷 안됨 | 방화벽 차단 | 아래 도메인 허용 필요 |

### 8.3 방화벽/네트워크 허용 목록

프로비저닝이 정상 동작하려면 다음 도메인/포트에 대한 접근이 허용되어야 한다.

```
필수 도메인:
─────────────────────────────────────
*.google.com                    (443/TCP)
*.googleapis.com                (443/TCP)
*.gstatic.com                   (443/TCP)
*.googleusercontent.com         (443/TCP)
*.android.com                   (443/TCP)
*.gvt1.com                      (443/TCP)
play.google.com                 (443/TCP)
accounts.google.com             (443/TCP)
m.google.com                    (443/TCP)

NTP (시간 동기화):
─────────────────────────────────────
time.android.com                (123/UDP)

추가 (Pub/Sub, 앱 다운로드):
─────────────────────────────────────
*.ggpht.com                     (443/TCP)
fcm.googleapis.com              (443/TCP, 5228-5230/TCP)
```

### 8.4 Android Device Policy 설치 실패

| 증상 | 원인 | 해결 |
|---|---|---|
| "기기를 설정할 수 없습니다" | Enrollment Token 만료 | 새 토큰 생성 |
| "기기를 설정할 수 없습니다" | 1회용 토큰 이미 사용됨 | 새 토큰 생성 |
| "기기를 설정할 수 없습니다" | Enterprise 삭제됨/비활성 | Enterprise 상태 확인 |
| ADP 다운로드 실패 | 네트워크 불안정 | WiFi 신호 강도 확인 |
| ADP 다운로드 실패 | 저장 공간 부족 | 공장 초기화 후 재시도 |
| "관리자에게 문의하세요" | 정책 오류 | AMAPI에서 정책 JSON 검증 |
| 프로비저닝 중 멈춤 | Google Play 서비스 업데이트 필요 | 시간을 두고 재시도 (자동 업데이트 대기) |
| "이 기기의 소유자를 확인합니다" | FRP(Factory Reset Protection) | 이전 계정 제거 후 초기화 |

### 8.5 정책 적용 문제

| 증상 | 원인 | 해결 |
|---|---|---|
| 앱이 설치 안됨 | 패키지 이름 오류 | 정책의 packageName 확인 |
| 앱이 설치 안됨 | 앱이 Managed Google Play에 미등록 | Play Console에서 앱 상태 확인 |
| 앱이 설치 안됨 | Play Store 국가 제한 | Managed Google Play에서 국가 설정 확인 |
| 정책이 적용 안됨 | 정책 JSON 형식 오류 | AMAPI policies.get으로 현재 정책 확인 |
| 키오스크 모드 안됨 | `lockTaskAllowed` 미설정 | 앱에 `lockTaskAllowed: true` 추가 |

---

## 9. 기기별 참고사항

### 9.1 Samsung Galaxy

```
특이사항:
─────────────────────────────
- Samsung Knox가 추가 보안 레이어로 동작
- 일부 Knox 기능은 AMAPI로 제어 불가 (Knox Platform for Enterprise 필요)
- Galaxy S/A/M/Tab 시리즈 모두 QR 프로비저닝 지원
- Samsung 기기는 공장 초기화 시 "Samsung 계정" 해제도 필요할 수 있음

공장 초기화 방법:
─────────────────────────────
- 설정 → 일반 관리 → 초기화 → 공장 데이터 초기화
- 리커버리: 전원 끄기 → 전원 + 볼륨 업 (+ Bixby) 동시 누르기

7탭 위치:
─────────────────────────────
- "안녕하세요" 화면의 "시작" 버튼 아래 빈 공간
- Samsung One UI에서는 6~7번 탭
```

### 9.2 Google Pixel

```
특이사항:
─────────────────────────────
- 가장 표준적인 Android 환경으로 프로비저닝이 안정적
- Zero-touch Enrollment 완전 지원 (Android 8.0+)
- 최신 Android 버전을 가장 먼저 지원

공장 초기화 방법:
─────────────────────────────
- 설정 → 시스템 → 초기화 옵션 → 모든 데이터 삭제
- 리커버리: 전원 끄기 → 전원 + 볼륨 다운 동시 누르기 → 리커버리 선택

7탭 위치:
─────────────────────────────
- "Hi there" 화면의 아무 빈 공간
```

### 9.3 Xiaomi / Redmi

```
특이사항:
─────────────────────────────
- MIUI에서 QR 프로비저닝 지원이 불안정할 수 있음
- 일부 모델에서 7탭이 작동하지 않는 경우 있음
  → NFC 프로비저닝 또는 "afw#setup" DPC identifier 사용 권장
- Mi 계정 해제 필수

공장 초기화 방법:
─────────────────────────────
- 설정 → 디바이스 정보 → 공장 초기화
- 리커버리: 전원 + 볼륨 업 동시 길게 누르기

대안 프로비저닝:
─────────────────────────────
1. 공장 초기화 후 "시작" 진행
2. Google 계정 추가 화면에서 이메일 입력란에 "afw#setup" 입력
3. Android Device Policy 설치 안내가 나타남
4. ADP 설치 → enrollment token 입력 (수동)
```

### 9.4 기타 중국 제조사 (Oppo, Vivo, OnePlus, Huawei)

```
주의사항:
─────────────────────────────
- QR 코드 프로비저닝이 지원되지 않거나 불안정한 모델이 있음
- Google Play Services가 미설치된 기기는 AMAPI 사용 불가 (예: Huawei 신형)
- 각 제조사의 커스텀 OS가 프로비저닝 동작에 영향

대안:
─────────────────────────────
- "afw#setup" DPC identifier 사용
- NFC 프로비저닝
- Google Play Services 포함 모델인지 사전 확인 필수
```

---

## 10. 프로비저닝 검증 절차

프로비저닝이 성공적으로 완료되었는지 확인하는 체크리스트.

### 10.1 기기 측 확인

```
1. Android Device Policy 앱 설치 확인
   설정 → 앱 → Android Device Policy 존재 여부

2. Device Owner 등록 확인
   설정 → 보안 → 기기 관리 앱 → Android Device Policy가 "Device Owner"로 표시

3. 관리 프로필 확인
   설정 → 계정 → 관리 계정이 표시됨

4. 정책 적용 확인
   - 강제 설치 앱이 설치되어 있는지
   - 설정 제한이 적용되었는지 (예: 공장 초기화 차단)
   - 비밀번호 정책이 적용되었는지

5. 네트워크 연결 확인
   - AMAPI 서버와 통신 가능한지
   - Play Store 접근 가능한지
```

### 10.2 서버 측 확인

```python
# 프로비저닝 성공 확인 스크립트
from app.services.amapi_client import AMAPIClient

amapi = AMAPIClient()

# 1. 기기 목록에서 새 기기 확인
devices = amapi.list_devices()
for device in devices.get('devices', []):
    print(f"기기: {device['name']}")
    print(f"  상태: {device.get('state')}")
    print(f"  정책 준수: {device.get('policyCompliant')}")
    print(f"  등록 시간: {device.get('enrollmentTime')}")
    print(f"  하드웨어: {device.get('hardwareInfo', {}).get('model')}")
    print(f"  Android: {device.get('softwareInfo', {}).get('androidVersion')}")

    # 2. 정책 적용 상태 확인
    applied_policy = device.get('appliedPolicyName')
    applied_version = device.get('appliedPolicyVersion')
    print(f"  적용된 정책: {applied_policy}")
    print(f"  정책 버전: {applied_version}")

    # 3. 비준수 항목 확인
    non_compliance = device.get('nonComplianceDetails', [])
    if non_compliance:
        print(f"  비준수 항목:")
        for nc in non_compliance:
            print(f"    - {nc.get('settingName')}: {nc.get('nonComplianceReason')}")
    else:
        print(f"  모든 정책 준수 중")

    # 4. 설치된 앱 확인 (statusReportingSettings 활성화 시)
    # 기기의 상세 정보에서 applicationReports 확인
    device_detail = amapi.get_device(device['name'])
    app_reports = device_detail.get('applicationReports', [])
    for app in app_reports:
        print(f"  앱: {app.get('packageName')} v{app.get('versionName')} - {app.get('state')}")

    print('---')
```

### 10.3 Pub/Sub 이벤트 확인

```python
# 프로비저닝 완료 이벤트 수신 확인
from google.cloud import pubsub_v1
import json

subscriber = pubsub_v1.SubscriberClient()
subscription_path = 'projects/YOUR_PROJECT/subscriptions/amapi-notifications-sub'

def callback(message):
    data = json.loads(message.data.decode('utf-8'))
    event_type = data.get('eventType')

    if event_type == 'ENROLLMENT':
        device_name = data.get('resource')
        print(f"새 기기 등록됨: {device_name}")
        message.ack()

    elif event_type == 'STATUS_REPORT':
        print(f"기기 상태 보고: {data}")
        message.ack()

    else:
        print(f"이벤트: {event_type}")
        message.ack()

# 구독 시작
future = subscriber.subscribe(subscription_path, callback=callback)
print("이벤트 수신 대기 중...")

try:
    future.result(timeout=300)  # 5분간 대기
except Exception as e:
    future.cancel()
```

### 10.4 자동화된 검증 스크립트

```python
#!/usr/bin/env python3
"""프로비저닝 검증 자동화 스크립트

사용법:
    python verify_provisioning.py --device-name enterprises/LC0xxx/devices/xxx
    python verify_provisioning.py --check-all
"""

import argparse
import sys
from app.services.amapi_client import AMAPIClient


def verify_device(amapi, device_name):
    """단일 기기의 프로비저닝 상태 검증"""
    checks = {
        'device_exists': False,
        'state_active': False,
        'policy_compliant': False,
        'policy_applied': False,
        'apps_installed': False,
    }

    try:
        device = amapi.get_device(device_name)
        checks['device_exists'] = True
    except Exception as e:
        print(f"  FAIL: 기기를 찾을 수 없음 - {e}")
        return checks

    # 상태 확인
    state = device.get('state')
    checks['state_active'] = (state == 'ACTIVE')
    if not checks['state_active']:
        print(f"  WARN: 기기 상태가 ACTIVE가 아님 (현재: {state})")

    # 정책 준수 확인
    checks['policy_compliant'] = device.get('policyCompliant', False)
    if not checks['policy_compliant']:
        non_compliance = device.get('nonComplianceDetails', [])
        for nc in non_compliance:
            print(f"  WARN: 비준수 - {nc.get('settingName')}: {nc.get('nonComplianceReason')}")

    # 정책 적용 확인
    checks['policy_applied'] = bool(device.get('appliedPolicyName'))

    # 앱 설치 확인
    app_reports = device.get('applicationReports', [])
    if app_reports:
        checks['apps_installed'] = True
        for app in app_reports:
            if app.get('state') != 'INSTALLED':
                print(f"  WARN: 앱 미설치 - {app.get('packageName')}: {app.get('state')}")
                checks['apps_installed'] = False

    return checks


def main():
    parser = argparse.ArgumentParser(description='프로비저닝 검증 도구')
    parser.add_argument('--device-name', help='검증할 기기 이름')
    parser.add_argument('--check-all', action='store_true', help='모든 기기 검증')
    args = parser.parse_args()

    amapi = AMAPIClient()

    if args.device_name:
        devices = [{'name': args.device_name}]
    elif args.check_all:
        result = amapi.list_devices()
        devices = result.get('devices', [])
    else:
        parser.print_help()
        sys.exit(1)

    total = len(devices)
    passed = 0

    for device in devices:
        device_name = device['name']
        print(f"\n검증: {device_name}")

        checks = verify_device(amapi, device_name)

        all_pass = all(checks.values())
        if all_pass:
            passed += 1
            print(f"  PASS: 모든 검증 통과")
        else:
            failed = [k for k, v in checks.items() if not v]
            print(f"  FAIL: {', '.join(failed)}")

    print(f"\n결과: {passed}/{total} 기기 검증 통과")


if __name__ == '__main__':
    main()
```

---

## 11. Phase 4 완료 체크리스트

- [ ] Enrollment Token 생성 확인
- [ ] QR 코드 생성 및 출력 확인
- [ ] 테스트 기기 공장 초기화
- [ ] QR 코드 프로비저닝 성공
- [ ] WiFi 자동 연결 확인 (QR에 WiFi 포함 시)
- [ ] Android Device Policy 설치 확인
- [ ] Device Owner 등록 확인
- [ ] 정책 적용 확인 (앱 설치, 설정 제한)
- [ ] EMM 서버에서 기기 조회 확인
- [ ] (선택) Zero-touch Enrollment 설정
- [ ] (선택) NFC 프로비저닝 테스트
- [ ] 방화벽/네트워크 허용 목록 확인
- [ ] 트러블슈팅 문서 숙지
- [ ] 현장 담당자용 프로비저닝 매뉴얼 작성

---

## 이전/다음 단계

← [Phase 3: 추가 앱 배포 (APK 설치)](./phase-3-app-deployment.md)

→ [Phase 5: 기기 관리 기능 구현](./phase-5-device-management.md)
