# Phase 7: 통합 테스트 & 디버깅

## 목표

전체 MDM 파이프라인(APK 빌드 → QR 프로비저닝 → Device Owner 등록 → 정책 적용 → 사일런트 설치 → 서버 통신)을 End-to-End로 검증하고, 디버깅 도구 및 프로덕션 배포 준비를 완료합니다.

---

## 7.1 End-to-End 테스트 절차

QR 코드 프로비저닝을 통한 전체 흐름을 단계별로 검증합니다. 각 단계에서 예상 결과가 충족되지 않으면 **7.5 일반적인 프로비저닝 오류와 해결**을 참고하세요.

### Step 1: Release APK 빌드 + 서명

**목적:** 프로덕션 환경과 동일한 서명된 APK를 생성합니다.

**사전 조건:**
- `local.properties`에 릴리스 키스토어 경로 및 비밀번호 설정 완료
- 또는 `app/build.gradle.kts`의 `signingConfigs.release` 설정 완료

**실행:**

```bash
# 프로젝트 루트에서 실행
./gradlew clean :app:assembleRelease
```

**예상 결과:**
- `app/build/outputs/apk/release/app-release.apk` 파일 생성
- 빌드 로그에 `BUILD SUCCESSFUL` 출력
- APK 크기 확인 (일반적으로 5~15MB 범위)
- R8 난독화 적용 확인 (`isMinifyEnabled = true`)

**검증:**

```bash
# APK 정보 확인
aapt2 dump badging app/build/outputs/apk/release/app-release.apk | grep -E "package|sdkVersion"

# 서명 확인
apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk

# 예상 출력:
# Signer #1 certificate DN: CN=..., OU=..., O=...
# Signer #1 certificate SHA-256 digest: ab:cd:ef:...
```

**주의사항:**
- Debug APK로는 프로비저닝이 가능하지만, 프로덕션에서는 반드시 Release 빌드 사용
- ProGuard/R8 적용 시 `DPCReceiver` 클래스가 난독화되지 않았는지 확인 (`proguard-rules.pro` 참조)

---

### Step 2: SHA-256 체크섬 생성

**목적:** QR 코드에 포함할 APK 서명 인증서의 SHA-256 체크섬을 추출합니다.

**실행:**

```bash
# 방법 1: apksigner 사용 (권장)
apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk \
  | grep "SHA-256" | head -1

# 방법 2: keytool 사용 (키스토어에서 직접 추출)
keytool -list -v -keystore your-release-keystore.jks -alias your-key-alias \
  | grep "SHA256"

# 방법 3: scripts/extract_checksum.sh 스크립트 사용
bash scripts/extract_checksum.sh app/build/outputs/apk/release/app-release.apk
```

**예상 결과:**
- `AB:CD:EF:12:34:56:...` 형태의 SHA-256 해시 문자열 출력
- 이 값을 QR 코드의 `android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM`에 사용

**체크섬 변환:**

QR 코드에 사용할 때는 콜론을 제거하고 Base64 URL-safe로 인코딩해야 합니다:

```bash
# 콜론 제거 후 hex → binary → base64url 변환
echo "AB:CD:EF:12:34:..." | tr -d ':' | xxd -r -p | base64 | tr '+/' '-_' | tr -d '='
```

**주의사항:**
- APK 파일의 해시가 아니라, APK **서명 인증서**의 해시입니다
- 키스토어를 변경하면 체크섬도 변경되므로, 키스토어 백업 필수
- Debug 키스토어와 Release 키스토어의 체크섬은 다릅니다

---

### Step 3: APK를 퍼블릭 URL에 업로드

**목적:** QR 프로비저닝 중 Android 시스템이 APK를 다운로드할 수 있도록 공개 URL에 업로드합니다.

**지원 호스팅 옵션:**

| 호스팅 | URL 형태 | 특징 |
|--------|----------|------|
| GitHub Releases | `https://github.com/{owner}/{repo}/releases/download/{tag}/app-release.apk` | 무료, 버전 관리 용이 |
| AWS S3 | `https://{bucket}.s3.{region}.amazonaws.com/apk/app-release.apk` | 고가용성, CDN 연동 |
| Firebase Hosting | `https://{project-id}.web.app/apk/app-release.apk` | Google 인프라, 무료 티어 |
| 자체 서버 | `https://your-domain.com/downloads/app-release.apk` | 완전한 제어 |

**실행 (GitHub Releases 예시):**

```bash
# GitHub CLI로 릴리스 생성 및 APK 업로드
gh release create v1.0.0 \
  app/build/outputs/apk/release/app-release.apk \
  --title "v1.0.0" \
  --notes "Initial DPC release"
```

**실행 (AWS S3 예시):**

```bash
# S3에 업로드
aws s3 cp app/build/outputs/apk/release/app-release.apk \
  s3://your-bucket/apk/app-release.apk \
  --acl public-read \
  --content-type application/vnd.android.package-archive
```

**예상 결과:**
- 업로드된 URL에 브라우저로 접근하면 APK 다운로드 시작
- HTTPS URL 필수 (HTTP는 Android 9+ 기본 차단)
- Content-Type이 `application/vnd.android.package-archive`로 설정됨

**검증:**

```bash
# URL 접근 가능 여부 확인
curl -I https://your-domain.com/downloads/app-release.apk

# 예상 응답:
# HTTP/2 200
# content-type: application/vnd.android.package-archive
# content-length: 8234567
```

**주의사항:**
- 반드시 HTTPS 사용 (Android 9+ 기본 정책)
- URL에 리다이렉트가 포함되면 일부 기기에서 다운로드 실패 가능
- CDN 사용 시 캐시 무효화 주의 (APK 업데이트 후 이전 버전 서빙 방지)

---

### Step 4: QR 코드 생성

**목적:** 공장 초기화된 기기에서 스캔할 프로비저닝 QR 코드를 생성합니다.

**QR 코드 JSON 페이로드:**

```json
{
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
    "com.placen.androiddevicepolicy/.receiver.DPCReceiver",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
    "https://your-domain.com/downloads/app-release.apk",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
    "YOUR_BASE64URL_ENCODED_CHECKSUM_HERE",
  "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true,
  "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true,
  "android.app.extra.PROVISIONING_WIFI_SSID": "YourWiFiSSID",
  "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "WPA",
  "android.app.extra.PROVISIONING_WIFI_PASSWORD": "YourWiFiPassword",
  "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
  "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
  "android.app.extra.PROVISIONING_LOCAL_TIME": 1712534400000
}
```

**생성 방법:**

```bash
# 방법 1: Python 스크립트 사용
python3 scripts/generate_qr.py

# 방법 2: 온라인 도구
# https://bayton.org/qr-generator-dpc/

# 방법 3: qrencode CLI 사용
echo '{ ... JSON ... }' | qrencode -o provisioning_qr.png -s 10 -l H
```

**예상 결과:**
- 고해상도 QR 코드 이미지 생성 (PNG 형태)
- QR 코드를 일반 QR 리더 앱으로 스캔 시 JSON 문자열 표시
- 에러 보정 레벨 H(High) 권장 (손상에 강함)

**QR 코드 필수 필드 검증:**

| 필드 | 필수 | 설명 |
|------|------|------|
| `PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME` | 필수 | `패키지명/.receiver.DPCReceiver` 형식 정확히 일치 |
| `PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION` | 필수 | HTTPS URL, 직접 다운로드 가능 |
| `PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM` | 필수 | Base64 URL-safe 인코딩된 SHA-256 |
| `PROVISIONING_WIFI_SSID` | 선택 | WiFi 자동 연결 시 필요 |
| `PROVISIONING_WIFI_PASSWORD` | 선택 | WiFi 비밀번호 |
| `PROVISIONING_SKIP_ENCRYPTION` | 선택 | `true`로 설정 시 암호화 단계 건너뜀 (속도 향상) |
| `PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED` | 선택 | 시스템 앱 비활성화 방지 |

**주의사항:**
- `COMPONENT_NAME`의 `/` 앞뒤 패키지명과 클래스 경로가 정확해야 함
- WiFi 정보 포함 시 기기가 자동으로 해당 WiFi에 연결
- WiFi 정보 미포함 시 사용자가 수동으로 WiFi 연결 필요
- QR 코드 데이터가 너무 크면 스캔이 어려울 수 있음 (불필요한 필드 제거)

---

### Step 5: 테스트 기기 공장 초기화

**목적:** QR 프로비저닝은 반드시 공장 초기화 직후의 초기 설정(OOBE) 화면에서만 가능합니다.

**실행:**

```
설정 → 일반 → 초기화 → 공장 초기화 (모든 데이터 삭제)
```

**또는 adb 명령어:**

```bash
# 주의: 기기의 모든 데이터가 삭제됩니다
adb shell am broadcast -a android.intent.action.FACTORY_RESET -p android \
  --ez "android.intent.extra.REASON" "MasterClearConfirm" \
  -f 0x01000000

# 또는 Recovery 모드에서 초기화
adb reboot recovery
# Recovery 화면에서: Wipe data/factory reset 선택
```

**예상 결과:**
- 기기 재부팅
- 모든 사용자 데이터 삭제
- 초기 설정(OOBE) 화면 표시 ("환영합니다" / "Hello" 화면)

**주의사항:**
- 이미 다른 계정으로 설정된 기기는 FRP(Factory Reset Protection)가 걸릴 수 있음
- FRP 해제: 이전에 로그인한 Google 계정 정보 필요
- 테스트 기기에서는 사전에 Google 계정을 제거하고 초기화 권장
- Device Owner가 이미 등록된 기기는 초기화 후 재등록 가능

---

### Step 6: 부팅 → "환영합니다" → 7탭 → QR 스캔

**목적:** 초기 설정 화면에서 QR 프로비저닝 모드에 진입합니다.

**실행 절차:**

1. 기기 부팅 후 "환영합니다" (또는 "Hello") 화면 표시 확인
2. 화면의 **빈 공간**(또는 "환영합니다" 텍스트)을 **연속 7회** 빠르게 탭
3. QR 코드 스캐너 화면이 나타남
4. Step 4에서 생성한 QR 코드를 카메라에 비춤

**예상 결과:**
- 7탭 후 QR 코드 리더 화면 전환 (카메라 활성화)
- QR 코드 인식 후 프로비저닝 시작 메시지 표시
- "기기를 업무용으로 설정합니다" 또는 유사 메시지 표시

**제조사별 진입 방법 차이:**

| 제조사 | 탭 횟수 | 탭 위치 | 비고 |
|--------|---------|---------|------|
| Google Pixel | 7회 | "Welcome" 텍스트 영역 | 순정 Android, 가장 안정적 |
| Samsung | 6회 또는 7회 | "환영합니다" 텍스트 영역 | Knox 버전에 따라 다름 |
| LG | 7회 | 빈 공간 | 일부 모델 미지원 |
| Xiaomi | 7회 | "Hi" 텍스트 영역 | MIUI 버전 확인 필요 |
| 기타 | 7회 | 빈 공간 | Android 9+ 기본 지원 |

**주의사항:**
- 반드시 **초기 설정(OOBE)의 첫 번째 화면**에서 탭해야 함
- 이미 "다음"을 눌러 다른 설정 단계로 넘어갔다면 QR 진입 불가 → 다시 공장 초기화 필요
- Samsung 기기에서 6탭으로 안 되면 7탭 시도
- 탭 간격이 너무 느리면 인식 안 됨 (약 0.5초 이내 간격으로 탭)
- 카메라 권한이 없는 기기는 없음 (시스템 레벨에서 처리)

---

### Step 7: WiFi 연결 확인

**목적:** APK 다운로드를 위한 네트워크 연결을 확인합니다.

**시나리오 A - QR에 WiFi 정보 포함된 경우:**
- QR 스캔 후 자동으로 지정된 WiFi에 연결 시도
- 연결 성공 시 다음 단계(APK 다운로드)로 자동 진행

**시나리오 B - QR에 WiFi 정보 미포함 경우:**
- QR 스캔 후 WiFi 선택 화면 표시
- 사용자가 수동으로 WiFi 선택 및 비밀번호 입력
- 연결 성공 후 다음 단계로 진행

**예상 결과:**
- WiFi 연결 성공 (상태바에 WiFi 아이콘 표시)
- 인터넷 연결 확인 후 APK 다운로드 시작

**주의사항:**
- 5GHz WiFi만 사용 가능한 환경에서 저가 기기는 연결 불가 (2.4GHz 미지원 기기는 드뭄)
- 캡티브 포털(사내 WiFi 인증 페이지)이 있는 네트워크는 프로비저닝 중 처리 불가
- 모바일 데이터(LTE/5G)로도 프로비저닝 가능하지만, WiFi 권장 (대용량 다운로드)
- WiFi 이름(SSID)에 특수문자나 한글이 포함된 경우 QR 코드에서 인코딩 문제 발생 가능

---

### Step 8: APK 다운로드 진행 확인

**목적:** Android 시스템이 QR 코드에 지정된 URL에서 DPC APK를 다운로드하는 과정을 확인합니다.

**예상 결과:**
- "업무용 기기를 설정하는 중..." 또는 "Downloading device management app..." 메시지 표시
- 다운로드 진행률 표시 (기기에 따라 프로그레스 바 또는 스피너)
- 다운로드 완료 후 설치 단계로 자동 진행

**소요 시간 참고:**
- 10MB APK 기준: WiFi(50Mbps) 약 2초, LTE(20Mbps) 약 4초
- 네트워크 상태에 따라 1~30초 소요

**실패 시 확인사항:**
- APK URL이 HTTPS인지 확인
- URL에 접근 가능한지 확인 (방화벽, 지역 제한)
- APK 파일 크기 확인 (너무 크면 타임아웃 발생 가능)
- 서버 응답 Content-Type 확인 (`application/vnd.android.package-archive`)

---

### Step 9: DPC 앱 설치 확인

**목적:** 다운로드된 APK가 기기에 정상 설치되었는지 확인합니다.

**예상 결과:**
- APK 설치 과정이 사용자 개입 없이 자동 진행
- 설치 완료 후 프로비저닝 다음 단계로 자동 전환
- Play Protect 경고가 표시될 수 있음 ("이 앱을 보낸 사람을 알 수 없습니다")

**검증 (adb 연결 가능한 경우):**

```bash
# 앱 설치 확인
adb shell pm list packages | grep placen

# 예상 출력:
# package:com.placen.androiddevicepolicy
```

**주의사항:**
- 체크섬 불일치 시 설치 실패 → Step 2 체크섬 재확인
- 서명되지 않은 APK는 설치 거부됨
- minSdk보다 낮은 Android 버전의 기기에서는 설치 실패

---

### Step 10: Device Owner 등록 확인

**목적:** DPC 앱이 Device Owner로 정상 등록되었는지 확인합니다.

**예상 결과:**
- `DPCReceiver.onProfileProvisioningComplete()` 콜백 호출
- 프로비저닝 완료 메시지 또는 DPC 앱의 초기 설정 화면 표시
- 기기 상태가 "관리됨(Managed)"으로 변경

**검증 (adb 연결 가능한 경우):**

```bash
# Device Owner 확인
adb shell dpm list-owners

# 예상 출력:
# Device Owner: ComponentInfo{com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver}

# 또는 상세 정보
adb shell dumpsys device_policy | grep -A 5 "Device Owner"
```

**주의사항:**
- Device Owner 등록은 기기당 하나만 가능
- 등록 실패 시 기기를 다시 공장 초기화해야 함
- 등록 성공 후 해제는 `DPCReceiver`에서 프로그래밍 방식으로만 가능 (또는 공장 초기화)

---

### Step 11: 초기 정책 적용 확인

**목적:** Device Owner 등록 후 `DPCReceiver.onProfileProvisioningComplete()`에서 적용하는 초기 정책이 정상 동작하는지 확인합니다.

**확인 항목:**

| 정책 | 확인 방법 | 예상 결과 |
|------|----------|----------|
| 카메라 차단 | 카메라 앱 실행 | "관리자에 의해 카메라가 비활성화되었습니다" |
| 화면 캡처 차단 | 전원+볼륨다운 | 캡처 실패 또는 검은 화면 |
| USB 파일 전송 차단 | PC 연결 후 MTP 확인 | 파일 전송 옵션 비활성화 |
| 공장 초기화 차단 | 설정→초기화 메뉴 확인 | 초기화 옵션 비활성화 또는 숨김 |
| 안전 모드 부팅 차단 | 전원 길게 눌러 안전모드 | 안전 모드 진입 차단 |

**검증 (adb):**

```bash
# 정책 상태 전체 확인
adb shell dumpsys device_policy

# 카메라 차단 여부
adb shell dumpsys device_policy | grep "mCameraDisabled"

# 사용자 제한 목록
adb shell dumpsys device_policy | grep "mUserRestrictions"
```

---

### Step 12: 추가 앱 사일런트 설치 확인

**목적:** Device Owner 권한으로 추가 앱(APK)이 사용자 개입 없이 사일런트 설치되는지 확인합니다.

**전제 조건:**
- Phase 4에서 구현한 `AppInstaller`가 정상 동작
- 설치할 APK가 다운로드 가능한 URL에 업로드됨

**확인 절차:**

1. DPC 앱 관리 화면에서 앱 설치 요청 (또는 서버에서 원격 설치 명령)
2. APK 다운로드 진행 확인 (알림바 확인)
3. 설치 완료 확인

**검증:**

```bash
# 설치된 앱 확인
adb shell pm list packages | grep "target.app.package"

# 앱 버전 확인
adb shell dumpsys package target.app.package | grep "versionName"

# 설치 로그 확인
adb logcat -s AppInstaller
```

**예상 결과:**
- 사용자에게 설치 확인 다이얼로그 없이 자동 설치 완료
- 설치된 앱이 앱 목록에 표시
- 설치 알림이 표시 (DPC 앱의 알림 채널 설정에 따라)

**주의사항:**
- Device Owner인 경우에만 사일런트 설치 가능
- 설치할 APK의 targetSdk가 기기 Android 버전과 호환되어야 함
- 저장 공간 부족 시 설치 실패 (`INSTALL_FAILED_INSUFFICIENT_STORAGE`)
- 동일 패키지의 하위 버전은 설치 실패 (`INSTALL_FAILED_VERSION_DOWNGRADE`)

---

### Step 13: 서버 통신 확인 (선택)

**목적:** Phase 6에서 구현한 관리 서버와의 통신이 정상적인지 확인합니다.

**확인 항목:**

| 항목 | 확인 방법 | 예상 결과 |
|------|----------|----------|
| 기기 등록 | 서버 DB에 기기 정보 확인 | 기기 ID, 모델명, Android 버전 등 저장 |
| 정책 동기화 | 서버에서 정책 변경 후 기기 확인 | 15분 이내 정책 반영 |
| FCM 수신 | 서버에서 푸시 전송 후 즉시 확인 | 수초 내 정책 업데이트 |
| 상태 보고 | 서버에서 기기 상태 조회 | 배터리, 저장공간, 앱 목록 등 |

**검증:**

```bash
# FCM 토큰 확인
adb logcat -s PolicyFCMService

# 서버 통신 로그
adb logcat -s ApiClient

# WorkManager 상태 확인
adb shell dumpsys jobscheduler | grep "placen"
```

---

## 7.2 adb 디버깅 명령어 레퍼런스

### 7.2.1 Device Owner 관련

```bash
# ──────────────────────────────────────────────
# Device Owner 수동 설정 (공장 초기화 없이, 개발용)
# ──────────────────────────────────────────────
# 사전 조건: 기기에 다른 계정 없음, 다른 Device Admin 없음
adb shell dpm set-device-owner com.placen.androiddevicepolicy/.receiver.DPCReceiver

# ──────────────────────────────────────────────
# Device Owner 해제 (Active Admin 제거)
# ──────────────────────────────────────────────
# 주의: 앱 코드에서 clearDeviceOwnerApp()을 먼저 호출해야 함
# adb 명령어만으로는 Device Owner 직접 해제 불가
adb shell dpm remove-active-admin com.placen.androiddevicepolicy/.receiver.DPCReceiver

# ──────────────────────────────────────────────
# 현재 Device Owner 확인
# ──────────────────────────────────────────────
adb shell dpm list-owners

# ──────────────────────────────────────────────
# Device Policy 전체 덤프 (상세 정보)
# ──────────────────────────────────────────────
adb shell dumpsys device_policy

# Device Policy 중 특정 항목 필터링
adb shell dumpsys device_policy | grep "Device Owner"
adb shell dumpsys device_policy | grep "mCameraDisabled"
adb shell dumpsys device_policy | grep "mUserRestrictions"
adb shell dumpsys device_policy | grep "mPermissionPolicy"
adb shell dumpsys device_policy | grep "mLockTaskPackages"

# ──────────────────────────────────────────────
# Device Owner 앱이 설정한 사용자 제한 목록
# ──────────────────────────────────────────────
adb shell dumpsys user | grep -A 20 "Restrictions"

# ──────────────────────────────────────────────
# Profile Owner 확인 (Work Profile 사용 시)
# ──────────────────────────────────────────────
adb shell dpm list-owners | grep "Profile Owner"
```

### 7.2.2 앱 관련

```bash
# ──────────────────────────────────────────────
# DPC 앱 설치 확인
# ──────────────────────────────────────────────
adb shell pm list packages | grep placen

# ──────────────────────────────────────────────
# DPC 앱 상세 정보
# ──────────────────────────────────────────────
adb shell pm dump com.placen.androiddevicepolicy

# 버전 정보만
adb shell pm dump com.placen.androiddevicepolicy | grep "versionName"
adb shell pm dump com.placen.androiddevicepolicy | grep "versionCode"

# 서명 정보
adb shell pm dump com.placen.androiddevicepolicy | grep "signatures"

# 권한 목록
adb shell pm dump com.placen.androiddevicepolicy | grep "permission"

# ──────────────────────────────────────────────
# DPC 앱 강제 실행
# ──────────────────────────────────────────────
adb shell am start -n com.placen.androiddevicepolicy/.MainActivity

# 특정 Intent 전송
adb shell am start -n com.placen.androiddevicepolicy/.MainActivity \
  --es "action" "show_dashboard"

# ──────────────────────────────────────────────
# DPC 앱 강제 종료
# ──────────────────────────────────────────────
adb shell am force-stop com.placen.androiddevicepolicy

# ──────────────────────────────────────────────
# DPC 앱 데이터 초기화 (앱 재설정)
# ──────────────────────────────────────────────
# 주의: Device Owner 상태는 유지되지만 앱 내 설정 초기화
adb shell pm clear com.placen.androiddevicepolicy

# ──────────────────────────────────────────────
# DPC 앱 제거
# ──────────────────────────────────────────────
# 주의: Device Owner인 경우 제거 불가 (먼저 Device Owner 해제 필요)
adb shell pm uninstall com.placen.androiddevicepolicy

# Device Owner 앱 업데이트 (제거 없이)
adb install -r app/build/outputs/apk/debug/app-debug.apk

# ──────────────────────────────────────────────
# 사일런트 설치된 앱 확인
# ──────────────────────────────────────────────
adb shell pm list packages -3   # 서드파티 앱만
adb shell pm list packages -e   # 활성화된 앱만
adb shell pm list packages -d   # 비활성화된 앱만
```

### 7.2.3 로그 관련

```bash
# ──────────────────────────────────────────────
# DPC 앱 핵심 컴포넌트 로그 (태그 필터)
# ──────────────────────────────────────────────
adb logcat -s DPCReceiver PolicyManager AppInstaller

# 개별 컴포넌트 로그
adb logcat -s DPCReceiver          # DeviceAdminReceiver 이벤트
adb logcat -s PolicyManager        # 정책 적용 로그
adb logcat -s AppInstaller         # 사일런트 설치 로그
adb logcat -s PolicySyncWorker     # 정책 동기화 로그
adb logcat -s PolicyFCMService     # FCM 수신 로그
adb logcat -s ApkDownloader        # APK 다운로드 로그

# ──────────────────────────────────────────────
# Device Policy 시스템 로그
# ──────────────────────────────────────────────
adb logcat | grep -i "device.policy"
adb logcat | grep -i "DevicePolicyManager"
adb logcat | grep -i "DeviceOwner"

# ──────────────────────────────────────────────
# 에러 로그만 필터링
# ──────────────────────────────────────────────
adb logcat *:E                     # 모든 태그의 에러 로그
adb logcat -s DPCReceiver:E        # DPCReceiver 에러만
adb logcat -s AndroidRuntime:E     # 크래시 로그

# ──────────────────────────────────────────────
# 시간 범위 지정 로그 (최근 로그만)
# ──────────────────────────────────────────────
adb logcat -t 100                  # 최근 100줄
adb logcat -t "01-01 12:00:00.000" # 특정 시간 이후

# ──────────────────────────────────────────────
# 로그를 파일로 저장
# ──────────────────────────────────────────────
adb logcat -d > device_log.txt     # 현재 버퍼 덤프
adb logcat -s DPCReceiver PolicyManager > dpc_log.txt  # 필터링하여 저장

# ──────────────────────────────────────────────
# 로그 버퍼 초기화 (새로 시작)
# ──────────────────────────────────────────────
adb logcat -c

# ──────────────────────────────────────────────
# 프로비저닝 관련 로그
# ──────────────────────────────────────────────
adb logcat | grep -i "provisioning"
adb logcat | grep -i "ManagedProvisioning"
```

### 7.2.4 시스템 정보

```bash
# ──────────────────────────────────────────────
# 배터리 상태
# ──────────────────────────────────────────────
adb shell dumpsys battery
# 주요 항목: level, status, temperature, voltage, plugged

# ──────────────────────────────────────────────
# 디스크/저장 공간
# ──────────────────────────────────────────────
adb shell dumpsys diskstats
adb shell df -h                    # 파티션별 사용량

# ──────────────────────────────────────────────
# 시스템 설정 값
# ──────────────────────────────────────────────
adb shell settings list secure     # Secure 설정
adb shell settings list global     # Global 설정
adb shell settings list system     # System 설정

# 특정 설정 값 조회
adb shell settings get secure install_non_market_apps
adb shell settings get global device_provisioned

# ──────────────────────────────────────────────
# 기기 속성 (빌드 정보)
# ──────────────────────────────────────────────
adb shell getprop ro.build.version.sdk         # API 레벨
adb shell getprop ro.build.version.release     # Android 버전
adb shell getprop ro.product.manufacturer      # 제조사
adb shell getprop ro.product.model             # 모델명
adb shell getprop ro.build.display.id          # 빌드 번호
adb shell getprop ro.build.version.security_patch  # 보안 패치 날짜

# ──────────────────────────────────────────────
# 네트워크 정보
# ──────────────────────────────────────────────
adb shell dumpsys connectivity      # 연결 상태
adb shell dumpsys wifi              # WiFi 상세 정보
adb shell ip addr show wlan0        # WiFi IP 주소

# ──────────────────────────────────────────────
# 메모리 정보
# ──────────────────────────────────────────────
adb shell dumpsys meminfo com.placen.androiddevicepolicy
adb shell dumpsys meminfo           # 전체 메모리 정보

# ──────────────────────────────────────────────
# WorkManager / JobScheduler 상태
# ──────────────────────────────────────────────
adb shell dumpsys jobscheduler | grep -A 10 "placen"
adb shell dumpsys alarm | grep "placen"

# ──────────────────────────────────────────────
# 알림 상태
# ──────────────────────────────────────────────
adb shell dumpsys notification | grep "placen"

# ──────────────────────────────────────────────
# Activity 스택 확인
# ──────────────────────────────────────────────
adb shell dumpsys activity activities | grep "placen"
adb shell dumpsys activity recents | grep "placen"
```

---

## 7.3 에뮬레이터 테스트

### 7.3.1 에뮬레이터 한계

QR 코드 프로비저닝은 에뮬레이터에서 **지원되지 않습니다**. 에뮬레이터에서는 공장 초기화 후 초기 설정(OOBE) 과정이 실기기와 다르게 동작하며, QR 스캐너가 실행되지 않습니다.

따라서 에뮬레이터에서는 **adb 명령어로 Device Owner를 수동 설정**하여 DPC 앱의 개별 기능을 테스트합니다.

### 7.3.2 adb로 Device Owner 수동 설정

**사전 조건 (반드시 모두 충족해야 함):**

1. 기기에 **Google 계정이 등록되어 있지 않아야** 함
2. 다른 **Device Admin이 활성화되어 있지 않아야** 함
3. 기기에 **다른 사용자 프로필이 없어야** 함
4. DPC 앱이 **이미 설치되어 있어야** 함

**설정 절차:**

```bash
# 1. 에뮬레이터 시작 (또는 이미 실행 중인 에뮬레이터 사용)
emulator -avd Pixel_7_API_34

# 2. DPC 앱 설치
adb install app/build/outputs/apk/debug/app-debug.apk

# 3. Google 계정 확인 (계정이 있으면 제거 필요)
adb shell pm list accounts
# 계정이 있는 경우: 설정 → 계정 → Google 계정 제거

# 4. 기존 Device Admin 확인
adb shell dpm list-owners
# 이미 Device Owner가 있으면 안 됨

# 5. Device Owner 설정
adb shell dpm set-device-owner com.placen.androiddevicepolicy/.receiver.DPCReceiver

# 예상 출력:
# Success: Device owner set to ComponentInfo{com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver}

# 6. 설정 확인
adb shell dpm list-owners
```

**오류 시 대처:**

| 오류 메시지 | 원인 | 해결 |
|-------------|------|------|
| `Not allowed to set the device owner because there are already several users on the device` | 복수 사용자 존재 | 추가 사용자 삭제 |
| `Not allowed to set the device owner because there are already some accounts on the device` | Google 계정 등록됨 | 모든 계정 제거 |
| `Trying to set the device owner, but device owner is already set` | 이미 Device Owner 존재 | 기존 Device Owner 해제 |
| `Not allowed to set the device owner because the device has already been set up` | `device_provisioned=1` | `adb shell settings put global device_provisioned 0` 후 재시도 |

**Device Owner 해제 (개발 중):**

```bash
# 방법 1: 앱 코드에서 clearDeviceOwnerApp() 호출
# PolicyManager.kt에 해제 함수 구현 필요

# 방법 2: adb로 앱 제거 (Android 9+ 일부 가능)
adb shell dpm remove-active-admin com.placen.androiddevicepolicy/.receiver.DPCReceiver

# 방법 3: 에뮬레이터 초기화 (Wipe Data)
# Android Studio → AVD Manager → Wipe Data
```

### 7.3.3 에뮬레이터 테스트 가능/불가능 항목 비교

| 테스트 항목 | 에뮬레이터 | 실기기 | 비고 |
|------------|:----------:|:------:|------|
| QR 프로비저닝 | X | O | 에뮬레이터 OOBE에서 QR 진입 불가 |
| Device Owner 등록 (adb) | O | O | 에뮬레이터에서는 adb 방식만 |
| 카메라 차단 정책 | △ | O | 에뮬레이터 카메라는 시뮬레이션 |
| USB 차단 정책 | X | O | 에뮬레이터에 USB 물리 포트 없음 |
| WiFi 정책 | △ | O | 에뮬레이터 WiFi는 가상 |
| 화면 캡처 차단 | O | O | 에뮬레이터에서도 동작 확인 가능 |
| 앱 사일런트 설치 | O | O | 에뮬레이터에서 완전 동작 |
| 키오스크 모드 | O | O | Lock Task 모드 테스트 가능 |
| 공장 초기화 차단 | △ | O | 에뮬레이터 설정 메뉴 다름 |
| 비밀번호 정책 | O | O | 에뮬레이터에서 테스트 가능 |
| 앱 숨기기/비활성화 | O | O | 에뮬레이터에서 완전 동작 |
| WorkManager 동기화 | O | O | 백그라운드 작업 테스트 가능 |
| FCM 수신 | O | O | 에뮬레이터에서 FCM 동작 (Play Services 필요) |
| 서버 API 통신 | O | O | 10.0.2.2로 로컬 서버 접근 |
| 배터리 소모 측정 | X | O | 에뮬레이터 배터리는 가상 |
| 부팅 완료 수신 | O | O | BOOT_COMPLETED 수신 테스트 가능 |
| 네트워크 끊김 시뮬레이션 | O | O | 에뮬레이터 비행기 모드 토글 |
| 생체인증 관련 정책 | X | O | 에뮬레이터 생체인증 제한적 |

**범례:** O = 테스트 가능, X = 테스트 불가, △ = 제한적 테스트

### 7.3.4 추천 에뮬레이터 설정

**개발/단위 테스트용:**

| 설정 항목 | 권장 값 | 이유 |
|-----------|---------|------|
| 기기 프로필 | Pixel 7 | 최신 표준 하드웨어 스펙 |
| API 레벨 | API 34 (Android 14) | 최신 정책 API 테스트 |
| 시스템 이미지 | Google APIs (x86_64) | Play Store 없이 가벼움, Device Owner 설정 용이 |
| RAM | 4096MB | 충분한 메모리 |
| 내부 저장 | 4096MB | APK 다운로드/설치 공간 |
| GPU | Hardware - GLES 2.0 | Compose UI 렌더링 성능 |

**호환성 테스트용 에뮬레이터 세트:**

| 에뮬레이터 | API | 이미지 | 용도 |
|-----------|-----|--------|------|
| Pixel_API28 | 28 | Google APIs | minSdk 하한 테스트 |
| Pixel_API30 | 30 | Google APIs | Android 11 호환성 |
| Pixel_API33 | 33 | Google APIs | Android 13 호환성 |
| Pixel_API34 | 34 | Google APIs | Android 14 (주 개발) |
| Pixel_API35 | 35 | Google APIs | Android 15 최신 테스트 |

**중요:** Google Play 이미지(`Google Play`)가 아닌 **Google APIs** 이미지를 사용하세요.
- `Google Play` 이미지: Play Store 포함, root 권한 없음 → Device Owner 설정 어려움
- `Google APIs` 이미지: Play Store 미포함, root 가능 → Device Owner 설정 용이

---

## 7.4 실기기 테스트 체크리스트

### 7.4.1 공통 사전 준비

- [ ] 기기 Android 버전 확인 (minSdk 28 이상)
- [ ] 기기 공장 초기화 완료
- [ ] FRP(Factory Reset Protection) 해제 확인
- [ ] WiFi 네트워크 준비 (SSID, 비밀번호)
- [ ] QR 코드 출력 또는 화면 표시 준비
- [ ] adb 디버깅용 USB 케이블 (검증 시)
- [ ] APK URL 접근 가능 확인

### 7.4.2 Samsung 기기

**지원 확인:**
- Samsung 기기는 Android 9(Pie) 이상에서 QR 프로비저닝 지원
- Knox 2.8+ 탑재 기기에서 추가 기업 기능 사용 가능

**QR 진입 방법:**
- 초기 설정 "환영합니다" 화면에서 **6번 탭** (일부 모델 7번)
- Knox 버전에 따라 탭 위치가 다를 수 있음
- Galaxy A 시리즈: 텍스트 영역 탭
- Galaxy S/Note 시리즈: 빈 공간 탭

**특이사항 및 주의:**

| 항목 | 상세 |
|------|------|
| Knox Guard | Knox Guard가 활성화된 기기는 별도 해제 필요 |
| 보안 폴더 | 보안 폴더가 Device Owner 정책과 충돌할 수 있음 |
| One UI | Samsung One UI에서 일부 설정 메뉴 경로가 순정 Android와 다름 |
| Bixby | Bixby 키 비활성화가 키오스크 모드에서 중요 |
| Edge Panel | Edge Panel 비활성화 필요 (키오스크 모드 시) |
| Samsung Pass | 생체인증 관련 정책 적용 시 Samsung Pass와 충돌 가능 |
| 다중 사용자 | 대부분의 Galaxy 모델은 다중 사용자 미지원 (태블릿 제외) |
| 초기화 경고 | Knox 카운터로 인해 일부 기업 환경에서 초기화 이력 추적 가능 |

**테스트 체크리스트:**

- [ ] "환영합니다" 화면에서 6탭으로 QR 스캐너 진입
- [ ] 6탭 실패 시 7탭으로 재시도
- [ ] QR 스캔 후 프로비저닝 정상 진행
- [ ] Device Owner 등록 확인
- [ ] 카메라 차단 정책 동작 확인
- [ ] 키오스크 모드에서 Bixby/Edge Panel 차단 확인
- [ ] Samsung 키보드 → 다른 키보드 전환 차단 확인 (필요 시)
- [ ] One UI 설정 메뉴에서 정책 반영 확인
- [ ] Samsung 기기 재부팅 후 정책 유지 확인

### 7.4.3 Google Pixel 기기

**지원 확인:**
- 순정 Android 탑재로 가장 안정적인 QR 프로비저닝 지원
- 레퍼런스 기기로 테스트 기준

**QR 진입 방법:**
- "Welcome" (또는 "환영합니다") 화면에서 **7번 탭**
- 탭 위치: 텍스트가 표시된 영역 아무 곳

**특이사항:**

| 항목 | 상세 |
|------|------|
| 빠른 업데이트 | 최신 Android 버전 가장 먼저 적용 → 호환성 테스트 중요 |
| 순정 Android | 제조사 커스텀 없음 → 가장 예측 가능한 동작 |
| Titan M 칩 | 하드웨어 보안 모듈 → 보안 정책 강화 |
| Play Protect | 사이드로딩 시 Play Protect 경고 표시 가능 |
| 개발자 옵션 | Device Owner로 개발자 옵션 제한 가능 |
| A/B 파티션 | 시스템 업데이트 정책 적용 시 A/B 파티션 고려 |

**테스트 체크리스트:**

- [ ] "Welcome" 화면에서 7탭으로 QR 스캐너 진입
- [ ] QR 스캔 후 프로비저닝 완료
- [ ] 순정 Android 설정 메뉴에서 정책 반영 확인
- [ ] Play Protect 경고 처리 확인
- [ ] 최신 Android 버전에서 deprecated API 동작 확인
- [ ] 기기 재부팅 후 정책 유지 확인
- [ ] 시스템 업데이트 정책 동작 확인

### 7.4.4 LG 기기

**지원 확인:**
- LG 스마트폰 사업 철수(2021년)로 신규 모델 없음
- 기존 LG 기기(V50, G8, Velvet 등)에서 Android 9+ QR 프로비저닝 지원

**특이사항:**

| 항목 | 상세 |
|------|------|
| 업데이트 중단 | 보안 패치 업데이트 종료 → 프로덕션 사용 비권장 |
| LG UX | LG 고유 UI에서 설정 메뉴 경로 차이 |
| 듀얼 스크린 | LG V50/V60 듀얼 스크린 케이스 → 키오스크 모드 시 두 번째 화면 제어 필요 |
| Knock On | 화면 두 번 탭 깨우기 → 키오스크 모드에서 고려 |

**테스트 체크리스트:**

- [ ] "환영합니다" 화면에서 7탭으로 QR 스캐너 진입
- [ ] 프로비저닝 완료 확인
- [ ] LG UX 설정 메뉴에서 정책 반영 확인
- [ ] 보안 패치 수준 확인 및 기록

### 7.4.5 Xiaomi 기기

**지원 확인:**
- MIUI 10+ (Android 9+)에서 QR 프로비저닝 지원
- HyperOS(MIUI 후속)에서도 지원

**특이사항:**

| 항목 | 상세 |
|------|------|
| MIUI 최적화 | MIUI의 공격적 배터리 최적화 → WorkManager 작업 중단 가능 |
| 자동 시작 관리 | 앱 자동 시작 허용 설정 필요 (설정 → 앱 → 자동시작) |
| MIUI 보안 앱 | MIUI 보안 앱이 사일런트 설치를 차단할 수 있음 |
| 알림 관리 | MIUI 알림 관리가 앱 알림을 차단할 수 있음 |
| 잠금 화면 | MIUI 잠금 화면 커스터마이징이 정책과 충돌 가능 |
| 이중 앱 | "이중 앱" 기능이 Device Owner 정책과 충돌 가능 |

**배터리 최적화 해제 필수 설정:**

```
설정 → 앱 → 앱 관리 → DPC 앱 → 배터리 세이버 → 제한 없음
설정 → 배터리 → 배터리 세이버 → DPC 앱 예외 추가
```

**테스트 체크리스트:**

- [ ] "Hi" 화면에서 7탭으로 QR 스캐너 진입
- [ ] MIUI 버전 확인 (10 이상)
- [ ] 프로비저닝 완료 확인
- [ ] MIUI 배터리 최적화에서 DPC 앱 예외 처리 확인
- [ ] 자동 시작 관리에서 DPC 앱 허용 확인
- [ ] WorkManager 작업이 MIUI에 의해 중단되지 않는지 확인
- [ ] 키오스크 모드에서 MIUI 제스처 네비게이션 차단 확인

### 7.4.6 기타 제조사 공통 주의사항

| 제조사 | 주의사항 |
|--------|----------|
| OPPO/Realme (ColorOS) | 배터리 최적화 공격적, 자동 시작 허용 필요 |
| Vivo (FuntouchOS/OriginOS) | MIUI와 유사한 백그라운드 제한 |
| Huawei (EMUI) | GMS 미탑재 모델은 FCM 사용 불가, HMS 대체 필요 |
| Lenovo/Motorola | 거의 순정 Android, Pixel과 유사하게 동작 |
| Nokia (Android One) | 순정 Android, 안정적 |

---

## 7.5 일반적인 프로비저닝 오류와 해결

### 7.5.1 "QR 코드를 인식할 수 없습니다"

| 항목 | 상세 |
|------|------|
| **증상** | QR 스캐너가 열렸지만 QR 코드를 인식하지 못하거나, "잘못된 QR 코드" 메시지 표시 |
| **원인 1** | QR 코드 JSON 형식 오류 (문법 에러) |
| **해결 1** | JSON 유효성 검증 도구로 페이로드 확인 (`jsonlint`, `jq .` 등) |
| **원인 2** | QR 코드 이미지 품질 저하 (너무 작거나 흐림) |
| **해결 2** | QR 코드를 더 크게 출력하거나 화면 밝기 최대로 설정, 에러 보정 레벨 H 사용 |
| **원인 3** | `PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME` 형식 오류 |
| **해결 3** | `패키지명/.receiver.DPCReceiver` 형식 정확히 확인 (슬래시와 점 위치 주의) |
| **원인 4** | QR 데이터가 너무 큼 (불필요한 필드 포함) |
| **해결 4** | WiFi 정보 등 선택 필드 제거하여 데이터 크기 축소 |

**디버깅:**

```bash
# QR 코드 JSON 유효성 검사
echo '{"android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":"com.placen.androiddevicepolicy/.receiver.DPCReceiver"}' | python3 -m json.tool

# QR 코드 내용 확인 (zbarcam 등 사용)
zbarcam --raw < provisioning_qr.png
```

### 7.5.2 "기기 관리 앱을 다운로드할 수 없습니다"

| 항목 | 상세 |
|------|------|
| **증상** | 프로비저닝 시작 후 APK 다운로드 실패 메시지 표시 |
| **원인 1** | APK URL 접근 불가 (404, 403 등) |
| **해결 1** | 브라우저에서 URL 직접 접근하여 다운로드 가능 여부 확인 |
| **원인 2** | HTTP URL 사용 (HTTPS 아님) |
| **해결 2** | 반드시 HTTPS URL 사용 |
| **원인 3** | 네트워크 연결 불안정 또는 타임아웃 |
| **해결 3** | 안정적인 WiFi 환경에서 재시도, APK 파일 크기 확인 |
| **원인 4** | URL 리다이렉트로 인한 다운로드 실패 |
| **해결 4** | 직접 다운로드 URL 사용 (리다이렉트 없는 최종 URL) |
| **원인 5** | 서버의 Content-Type 헤더가 올바르지 않음 |
| **해결 5** | `application/vnd.android.package-archive` 또는 `application/octet-stream` 설정 |
| **원인 6** | 방화벽 또는 프록시가 다운로드 차단 |
| **해결 6** | 기기가 외부 인터넷에 접근 가능한 네트워크에 연결 확인 |

**디버깅:**

```bash
# URL 접근 가능 여부 확인
curl -v https://your-domain.com/downloads/app-release.apk 2>&1 | head -30

# 리다이렉트 확인
curl -L -v https://your-domain.com/downloads/app-release.apk 2>&1 | grep "< HTTP"

# 다운로드 속도 테스트
curl -o /dev/null -w "Speed: %{speed_download} bytes/sec\n" \
  https://your-domain.com/downloads/app-release.apk
```

### 7.5.3 "이 기기는 이미 설정되었습니다"

| 항목 | 상세 |
|------|------|
| **증상** | QR 프로비저닝 시도 시 "이 기기는 이미 설정되었습니다" 또는 "This device is already set up" 메시지 |
| **원인** | 초기 설정(OOBE)을 완료한 후 QR 프로비저닝 시도 |
| **해결** | 기기를 **공장 초기화**하여 OOBE 첫 화면으로 돌아간 후 재시도 |

**추가 참고:**
- QR 프로비저닝은 OOBE의 **첫 번째 화면**에서만 가능
- 언어 선택 등 이미 "다음"을 눌렀다면 공장 초기화 필요
- adb 명령어로 `device_provisioned` 플래그를 변경하는 방법은 **권장되지 않음**

### 7.5.4 "인증서 체크섬이 일치하지 않습니다"

| 항목 | 상세 |
|------|------|
| **증상** | APK 다운로드 후 "인증서가 일치하지 않습니다" 또는 설치 실패 |
| **원인 1** | QR 코드의 체크섬과 APK 서명 인증서의 체크섬 불일치 |
| **해결 1** | Step 2의 방법으로 체크섬 재추출 후 QR 코드 재생성 |
| **원인 2** | Debug 키스토어 체크섬을 사용했는데 Release APK 업로드 (또는 반대) |
| **해결 2** | 업로드한 APK와 동일한 키스토어에서 체크섬 추출 |
| **원인 3** | Base64 URL-safe 인코딩 오류 |
| **해결 3** | `+` → `-`, `/` → `_` 변환 확인, 패딩 `=` 제거 확인 |
| **원인 4** | APK 파일 해시와 서명 인증서 해시를 혼동 |
| **해결 4** | APK 파일의 SHA-256이 아닌, **서명 인증서**의 SHA-256을 사용 |

**디버깅:**

```bash
# 업로드된 APK의 서명 인증서 체크섬 확인
curl -o /tmp/test.apk https://your-domain.com/downloads/app-release.apk
apksigner verify --print-certs /tmp/test.apk | grep "SHA-256"

# QR 코드에 포함된 체크섬과 비교
# 두 값이 일치해야 함
```

### 7.5.5 프로비저닝 중 무한 로딩

| 항목 | 상세 |
|------|------|
| **증상** | "기기를 설정하는 중..." 화면에서 프로그레스가 멈추거나 무한 로딩 |
| **원인 1** | APK 다운로드 중 네트워크 연결 끊김 |
| **해결 1** | 안정적인 네트워크 환경에서 재시도 (공장 초기화 후) |
| **원인 2** | APK 파일이 손상됨 |
| **해결 2** | APK 재빌드 후 재업로드, `apksigner verify` 확인 |
| **원인 3** | DPC 앱의 `onProfileProvisioningComplete()` 크래시 |
| **해결 3** | adb logcat으로 크래시 로그 확인, 코드 수정 |
| **원인 4** | 기기의 저장 공간 부족 |
| **해결 4** | 공장 초기화로 저장 공간 확보 |
| **원인 5** | 암호화 단계 진행 중 (시간 소요) |
| **해결 5** | QR에 `PROVISIONING_SKIP_ENCRYPTION: true` 추가 |

**디버깅:**

```bash
# 프로비저닝 관련 시스템 로그 (adb가 연결된 경우)
adb logcat | grep -i "ManagedProvisioning"
adb logcat | grep -i "provisioning"
adb logcat -s AndroidRuntime:E   # 크래시 로그
```

### 7.5.6 WiFi 연결 실패

| 항목 | 상세 |
|------|------|
| **증상** | QR 스캔 후 WiFi 연결이 안 되거나 "네트워크에 연결할 수 없습니다" 표시 |
| **원인 1** | QR 코드의 WiFi SSID/비밀번호 오류 |
| **해결 1** | SSID와 비밀번호를 정확히 확인 (대소문자, 특수문자 주의) |
| **원인 2** | 보안 타입 불일치 (WPA2 vs WPA3) |
| **해결 2** | `PROVISIONING_WIFI_SECURITY_TYPE`을 정확한 값으로 설정 (`WPA`, `WPA2`, `WEP`, `NONE`) |
| **원인 3** | 숨겨진 네트워크(Hidden SSID) |
| **해결 3** | QR에 `PROVISIONING_WIFI_HIDDEN: true` 추가, 또는 보이는 네트워크 사용 |
| **원인 4** | 5GHz 전용 네트워크 + 2.4GHz 전용 기기 |
| **해결 4** | 2.4GHz + 5GHz 듀얼밴드 네트워크 사용 |
| **원인 5** | 캡티브 포털 (사내 인증 WiFi) |
| **해결 5** | 인증 없는 WiFi 사용, 또는 모바일 핫스팟 사용 |

### 7.5.7 "알 수 없는 앱 설치 차단" (Google Play Protect)

| 항목 | 상세 |
|------|------|
| **증상** | 프로비저닝 중 "유해한 앱 차단됨" 또는 Play Protect 경고 표시 |
| **원인** | Google Play Protect가 알 수 없는 출처의 APK를 위험하다고 판단 |
| **해결 1** | 프로비저닝 중 "설치" 또는 "무시하고 설치"를 탭 (사용자 개입 필요) |
| **해결 2** | Google에 앱을 제출하여 Play Protect 화이트리스트 요청 |
| **해결 3** | 프로비저닝 후 Device Owner 권한으로 Play Protect 비활성화: |

```kotlin
// Device Owner 등록 후 Play Protect 비활성화
val dpm = getSystemService(Context.DEVICE_POLICY_SERVICE) as DevicePolicyManager
val admin = ComponentName(this, DPCReceiver::class.java)

// Google Play Protect 제한 (Android 10+)
dpm.setSecureSetting(
    admin,
    "package_verifier_user_consent",
    "-1"
)
```

**주의:** Play Protect 경고는 QR 프로비저닝 시에는 대부분 표시되지 않지만, 일부 기기/Android 버전에서 나타날 수 있습니다. 프로비저닝 흐름에서는 시스템이 자동으로 설치를 처리하므로, 보통 문제가 되지 않습니다.

---

## 7.6 정책 검증 방법

각 정책 항목별로 실제 기기에서 동작을 확인하는 방법입니다.

### 7.6.1 카메라 차단

**적용 코드:**

```kotlin
dpm.setCameraDisabled(adminComponent, true)
```

**검증 방법:**

| 확인 항목 | 방법 | 예상 결과 |
|----------|------|----------|
| 카메라 앱 실행 | 카메라 앱 아이콘 탭 | "관리자가 카메라를 사용하지 못하도록 설정했습니다" 메시지 |
| 서드파티 카메라 앱 | 다른 카메라 앱 실행 | 동일하게 차단 |
| QR 코드 리더 | QR 스캔 앱 실행 (카메라 사용) | 카메라 접근 차단 |
| 화상회의 | 화상회의 앱 카메라 사용 | 카메라 접근 차단 |

**adb 검증:**

```bash
adb shell dumpsys device_policy | grep "mCameraDisabled"
# 예상: mCameraDisabled=true
```

### 7.6.2 공장 초기화 차단

**적용 코드:**

```kotlin
dpm.addUserRestriction(adminComponent, UserManager.DISALLOW_FACTORY_RESET)
```

**검증 방법:**

| 확인 항목 | 방법 | 예상 결과 |
|----------|------|----------|
| 설정 메뉴 | 설정 → 일반 → 초기화 | 초기화 옵션이 비활성화(회색) 또는 숨겨짐 |
| 하드웨어 버튼 | Recovery 모드 진입 → Factory reset | 초기화 차단 (기기에 따라 다름) |

**adb 검증:**

```bash
adb shell dumpsys device_policy | grep "DISALLOW_FACTORY_RESET"
# 또는
adb shell dumpsys user | grep "no_factory_reset"
```

### 7.6.3 USB 파일 전송 차단

**적용 코드:**

```kotlin
dpm.addUserRestriction(adminComponent, UserManager.DISALLOW_USB_FILE_TRANSFER)
```

**검증 방법:**

| 확인 항목 | 방법 | 예상 결과 |
|----------|------|----------|
| USB 연결 | PC와 USB 케이블 연결 | 파일 전송(MTP) 옵션 비활성화 |
| USB 알림 | 알림바에서 USB 옵션 확인 | "파일 전송" 옵션 없음 또는 비활성화 |
| 파일 탐색 | PC에서 기기 저장소 접근 시도 | 접근 불가 |

**adb 검증:**

```bash
adb shell dumpsys device_policy | grep "DISALLOW_USB_FILE_TRANSFER"
# 또는
adb shell dumpsys user | grep "no_usb_file_transfer"
```

**주의:** `DISALLOW_USB_FILE_TRANSFER`는 파일 전송만 차단하며, adb 디버깅은 별도로 차단해야 합니다:

```kotlin
dpm.addUserRestriction(adminComponent, UserManager.DISALLOW_DEBUGGING_FEATURES)
```

### 7.6.4 키오스크 모드 (Lock Task)

**적용 코드:**

```kotlin
// 허용 패키지 설정
dpm.setLockTaskPackages(adminComponent, arrayOf(
    "com.placen.androiddevicepolicy",
    "com.example.kiosk.app"
))

// Lock Task 기능 설정 (Android 9+)
dpm.setLockTaskFeatures(adminComponent,
    DevicePolicyManager.LOCK_TASK_FEATURE_NONE
    // 또는 필요에 따라:
    // or DevicePolicyManager.LOCK_TASK_FEATURE_HOME
    // or DevicePolicyManager.LOCK_TASK_FEATURE_NOTIFICATIONS
)

// Lock Task 모드 시작 (앱 코드에서)
activity.startLockTask()
```

**검증 방법:**

| 확인 항목 | 방법 | 예상 결과 |
|----------|------|----------|
| 홈 버튼 | 홈 버튼 누름 | 반응 없음 (키오스크 앱에 유지) |
| 최근 앱 버튼 | 최근 앱 버튼 누름 | 반응 없음 또는 키오스크 앱만 표시 |
| 뒤로가기 버튼 | 뒤로가기 버튼 누름 | 앱 내 네비게이션만 동작 (앱 종료 불가) |
| 알림바 | 상단에서 아래로 스와이프 | 알림 패널 열리지 않음 (설정에 따라) |
| 전원 버튼 | 전원 버튼 길게 누름 | 전원 메뉴 표시 차단 (설정에 따라) |
| 상태 바 | 상태 바 접근 | 비활성화 (설정에 따라) |

**adb 검증:**

```bash
# Lock Task 패키지 확인
adb shell dumpsys device_policy | grep "mLockTaskPackages"

# Lock Task 모드 상태 확인
adb shell dumpsys activity | grep "mLockTaskMode"
# mLockTaskModeState=LOCKED (키오스크 활성화 시)
```

### 7.6.5 앱 설치 차단

**적용 코드:**

```kotlin
dpm.addUserRestriction(adminComponent, UserManager.DISALLOW_INSTALL_APPS)
```

**검증 방법:**

| 확인 항목 | 방법 | 예상 결과 |
|----------|------|----------|
| APK 수동 설치 | 파일 관리자에서 APK 파일 탭 | "관리자가 앱 설치를 차단했습니다" |
| Play Store | Play Store에서 앱 설치 시도 | 설치 차단 (Play Store 접근 자체를 차단하는 것이 권장) |
| adb install | `adb install test.apk` | 설치 차단 (설정에 따라) |

**adb 검증:**

```bash
adb shell dumpsys device_policy | grep "DISALLOW_INSTALL_APPS"
adb shell dumpsys user | grep "no_install_apps"
```

**주의:** Device Owner 앱 자체의 사일런트 설치는 `DISALLOW_INSTALL_APPS` 제한에 영향을 받지 않습니다. Device Owner는 `PackageInstaller` API를 통해 여전히 앱을 설치할 수 있습니다.

### 7.6.6 추가 정책 검증 요약

| 정책 | UserRestriction / API | 검증 방법 |
|------|----------------------|----------|
| 화면 캡처 차단 | `setScreenCaptureDisabled(true)` | 전원+볼륨하 → 캡처 실패 |
| 블루투스 차단 | `DISALLOW_BLUETOOTH` | 블루투스 설정 메뉴 비활성화 확인 |
| WiFi 변경 차단 | `DISALLOW_CONFIG_WIFI` | WiFi 설정 변경 시도 → 차단 |
| 계정 추가 차단 | `DISALLOW_MODIFY_ACCOUNTS` | 설정→계정→추가 → 비활성화 |
| 앱 제거 차단 | `DISALLOW_UNINSTALL_APPS` | 앱 길게 눌러 제거 시도 → 차단 |
| 개발자 옵션 차단 | `DISALLOW_DEBUGGING_FEATURES` | 설정→개발자옵션 → 숨겨짐 |
| 위치 공유 차단 | `DISALLOW_SHARE_LOCATION` | 위치 설정 → 공유 옵션 비활성화 |
| 비밀번호 정책 | `setRequiredPasswordComplexity()` | 단순 비밀번호 설정 시도 → 거부 |

---

## 7.7 사일런트 설치 검증

### 7.7.1 설치 성공 확인

**테스트 절차:**

1. 관리 대상 앱의 APK를 호스팅 URL에 업로드
2. DPC 앱에서 사일런트 설치 명령 실행 (또는 서버에서 원격 설치 명령)
3. 설치 완료 대기

**검증 명령어:**

```bash
# 설치된 패키지 확인
adb shell pm list packages | grep "target.package.name"

# 설치 경로 확인
adb shell pm path target.package.name

# 앱 상세 정보
adb shell dumpsys package target.package.name | head -30

# 모든 서드파티 앱 목록
adb shell pm list packages -3

# 설치 시간 확인
adb shell dumpsys package target.package.name | grep "firstInstallTime"
adb shell dumpsys package target.package.name | grep "lastUpdateTime"
```

### 7.7.2 설치 실패 시 로그 확인

```bash
# AppInstaller 로그 확인
adb logcat -s AppInstaller

# PackageInstaller 시스템 로그
adb logcat | grep -i "PackageInstaller"
adb logcat | grep -i "INSTALL_FAILED"

# 일반적인 설치 실패 원인:
# INSTALL_FAILED_ALREADY_EXISTS          → 이미 설치됨 (재설치 플래그 필요)
# INSTALL_FAILED_INSUFFICIENT_STORAGE    → 저장 공간 부족
# INSTALL_FAILED_INVALID_APK            → APK 파일 손상
# INSTALL_FAILED_VERSION_DOWNGRADE      → 낮은 버전 설치 시도
# INSTALL_FAILED_NO_MATCHING_ABIS       → CPU 아키텍처 불일치 (arm vs x86)
# INSTALL_FAILED_UPDATE_INCOMPATIBLE    → 서명 키 불일치 (다른 키로 서명된 업데이트)
# INSTALL_PARSE_FAILED_NO_CERTIFICATES  → APK 서명 없음
```

**설치 실패 코드별 대처:**

| 실패 코드 | 원인 | 해결 |
|-----------|------|------|
| `INSTALL_FAILED_ALREADY_EXISTS` | 동일 패키지 이미 존재 | `PackageInstaller.SessionParams`에 `setInstallReason()` 설정 또는 기존 앱 제거 후 재설치 |
| `INSTALL_FAILED_INSUFFICIENT_STORAGE` | 저장 공간 부족 | 불필요한 파일/앱 삭제 후 재시도 |
| `INSTALL_FAILED_INVALID_APK` | APK 파일 손상 | APK 재다운로드, 체크섬 비교 |
| `INSTALL_FAILED_VERSION_DOWNGRADE` | 하위 버전 설치 시도 | 상위 버전 APK 사용 또는 기존 앱 제거 후 설치 |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | 서명 키 변경 | 기존 앱 제거 후 새 서명으로 설치 |
| `INSTALL_FAILED_NO_MATCHING_ABIS` | CPU 아키텍처 불일치 | 올바른 ABI의 APK 사용 (armeabi-v7a, arm64-v8a) |

### 7.7.3 버전 업데이트 확인

```bash
# 현재 설치된 버전 확인
adb shell dumpsys package target.package.name | grep "versionName"
adb shell dumpsys package target.package.name | grep "versionCode"

# 업데이트 APK 설치 후 버전 재확인
# versionCode가 이전보다 큰 값이어야 업데이트 성공

# 업데이트 시간 확인
adb shell dumpsys package target.package.name | grep "lastUpdateTime"
```

**사일런트 업데이트 테스트 시나리오:**

1. v1.0.0 설치 확인
2. v1.1.0 APK 업로드
3. DPC 앱에서 업데이트 명령 실행
4. v1.1.0 업데이트 확인 (versionName, versionCode)
5. 앱 데이터 유지 확인 (업데이트 후 기존 데이터 보존)

---

## 7.8 서버 통신 테스트 (Phase 6 구현 시)

Phase 6에서 관리 서버를 구축한 경우, 다음 항목을 테스트합니다.

### 7.8.1 기기 등록 API 호출 확인

**테스트 절차:**

1. 기기 프로비저닝 완료
2. DPC 앱이 서버에 기기 등록 API 호출
3. 서버 DB에서 기기 정보 확인

**검증:**

```bash
# DPC 앱 로그에서 등록 API 호출 확인
adb logcat -s ApiClient | grep "register"

# 서버 측 확인 (curl)
curl -X GET https://your-server.com/api/devices \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"

# 기대 응답:
# {
#   "devices": [
#     {
#       "deviceId": "abc123...",
#       "model": "Pixel 7",
#       "androidVersion": "14",
#       "registeredAt": "2026-04-08T09:00:00Z",
#       "lastSeen": "2026-04-08T09:05:00Z"
#     }
#   ]
# }
```

**확인 항목:**
- [ ] 기기 ID가 고유하게 생성됨
- [ ] 기기 모델, Android 버전, 보안 패치 정보 정확
- [ ] FCM 토큰이 서버에 저장됨
- [ ] 등록 시간이 정확

### 7.8.2 정책 동기화 확인

**테스트 절차:**

1. 서버 관리 콘솔에서 정책 변경 (예: 카메라 차단 on → off)
2. DPC 앱의 PolicySyncWorker가 다음 동기화 시 정책 변경 감지
3. 기기에서 정책 변경 반영 확인

**검증:**

```bash
# PolicySyncWorker 로그 확인
adb logcat -s PolicySyncWorker

# 정책 변경 전
adb shell dumpsys device_policy | grep "mCameraDisabled"
# mCameraDisabled=true

# 동기화 후
adb shell dumpsys device_policy | grep "mCameraDisabled"
# mCameraDisabled=false

# WorkManager 작업 상태
adb shell dumpsys jobscheduler | grep -A 5 "policy_sync"
```

**확인 항목:**
- [ ] WorkManager가 주기적으로 동기화 작업 실행 (기본 15분)
- [ ] 서버에서 정책 변경 후 다음 동기화 시 반영
- [ ] 네트워크 오류 시 재시도 로직 동작
- [ ] 동일 정책 해시인 경우 불필요한 재적용 안 함

### 7.8.3 FCM 수신 확인

**테스트 절차:**

1. 서버에서 특정 기기에 FCM 메시지 전송 (예: 즉시 정책 동기화 명령)
2. 기기에서 FCM 메시지 수신 확인
3. 해당 명령 실행 확인

**검증:**

```bash
# FCM 서비스 로그
adb logcat -s PolicyFCMService

# FCM 메시지 수신 로그
adb logcat | grep -i "FCM"
adb logcat | grep -i "FirebaseMessaging"

# FCM 토큰 확인
adb logcat -s PolicyFCMService | grep "token"
```

**테스트 시나리오:**

| 명령 | FCM 데이터 | 기대 동작 |
|------|-----------|----------|
| 정책 동기화 | `{"command": "SYNC_POLICY"}` | 즉시 서버에서 정책 다운로드 |
| 기기 잠금 | `{"command": "LOCK"}` | 즉시 기기 화면 잠금 |
| 앱 설치 | `{"command": "INSTALL_APP", "url": "..."}` | APK 다운로드 후 사일런트 설치 |
| 키오스크 설정 | `{"command": "SET_KIOSK", "package": "..."}` | 지정된 앱을 키오스크 모드로 실행 |

**확인 항목:**
- [ ] FCM 토큰이 서버에 정상 등록
- [ ] FCM 메시지 수신 후 즉시 처리 (수초 이내)
- [ ] 앱이 종료된 상태에서도 FCM 수신 동작
- [ ] FCM high-priority 메시지가 Doze 모드에서도 수신

### 7.8.4 원격 명령 실행 확인

**테스트 매트릭스:**

| 명령 | 전송 방법 | 확인 방법 | 예상 결과 |
|------|----------|----------|----------|
| 기기 잠금 | FCM `LOCK` | 화면 상태 확인 | 즉시 잠금 화면 전환 |
| 기기 재부팅 | FCM `REBOOT` | 기기 상태 관찰 | 기기 재부팅 시작 |
| 비밀번호 초기화 | API 호출 | 잠금 해제 시도 | 새 비밀번호 요구 |
| 앱 설치 | FCM `INSTALL_APP` | `pm list packages` | 새 앱 설치 완료 |
| 앱 제거 | FCM `UNINSTALL_APP` | `pm list packages` | 앱 제거 완료 |
| 키오스크 모드 | FCM `SET_KIOSK` | 홈 버튼 반응 확인 | 키오스크 모드 진입 |
| 키오스크 해제 | FCM `EXIT_KIOSK` | 홈 버튼 반응 확인 | 일반 모드 복귀 |
| 기기 초기화 | FCM `WIPE` | 기기 상태 관찰 | 공장 초기화 시작 |

**주의:** `WIPE` 명령은 기기의 모든 데이터를 삭제합니다. 테스트 시 반드시 테스트 기기에서만 실행하세요.

---

## 7.9 회귀 테스트 시나리오

기존 기능이 새로운 변경사항에 의해 영향받지 않는지 확인합니다.

### 7.9.1 DPC 앱 업데이트 후 Device Owner 유지 확인

**테스트 절차:**

1. Device Owner로 등록된 상태에서 DPC 앱의 새 버전 APK 준비
2. `adb install -r app-v2.apk` 으로 업데이트 설치
3. Device Owner 상태 확인

**검증:**

```bash
# 업데이트 전 Device Owner 확인
adb shell dpm list-owners

# 앱 업데이트
adb install -r app/build/outputs/apk/release/app-release-v2.apk

# 업데이트 후 Device Owner 재확인
adb shell dpm list-owners
# 동일한 Device Owner 출력이어야 함

# 정책 상태 확인
adb shell dumpsys device_policy | grep "mCameraDisabled"
# 기존 정책이 유지되어야 함
```

**확인 항목:**
- [ ] Device Owner 등록 유지 (해제되지 않음)
- [ ] 기존에 적용된 정책 유지
- [ ] 앱 내 DataStore 데이터 유지 (기기 ID, API 키 등)
- [ ] WorkManager 작업 스케줄 유지
- [ ] 알림 채널 유지

### 7.9.2 기기 재부팅 후 정책 유지 확인

**테스트 절차:**

1. 모든 정책이 적용된 상태에서 기기 재부팅
2. 부팅 완료 후 정책 상태 확인

**검증:**

```bash
# 재부팅
adb reboot

# 부팅 완료 대기 (약 30초~1분)
adb wait-for-device

# Device Owner 확인
adb shell dpm list-owners

# 정책 확인
adb shell dumpsys device_policy

# BootReceiver 동작 확인
adb logcat -s BootReceiver
# "Boot completed, re-applying policies..." 등의 로그 확인

# WorkManager 작업 재스케줄 확인
adb shell dumpsys jobscheduler | grep "placen"
```

**확인 항목:**
- [ ] Device Owner 유지
- [ ] 카메라 차단 등 모든 정책 유지
- [ ] 사용자 제한 유지
- [ ] 키오스크 모드 유지 (적용된 경우)
- [ ] BootReceiver 정상 동작 (BOOT_COMPLETED 수신)
- [ ] WorkManager 작업 재스케줄 확인
- [ ] 서버 연결 재개 확인 (Phase 6 구현 시)

### 7.9.3 네트워크 끊김 후 재연결 시 동기화 확인

**테스트 절차:**

1. 비행기 모드 활성화 (네트워크 끊김)
2. 서버에서 정책 변경
3. 비행기 모드 해제 (네트워크 복구)
4. 정책 동기화 확인

**검증:**

```bash
# 비행기 모드 활성화
adb shell settings put global airplane_mode_on 1
adb shell am broadcast -a android.intent.action.AIRPLANE_MODE

# 서버에서 정책 변경 (관리 콘솔 또는 API)

# 비행기 모드 해제 (1~2분 후)
adb shell settings put global airplane_mode_on 0
adb shell am broadcast -a android.intent.action.AIRPLANE_MODE

# 동기화 로그 확인
adb logcat -s PolicySyncWorker
adb logcat -s NetworkUtil

# 정책 변경 반영 확인
adb shell dumpsys device_policy
```

**확인 항목:**
- [ ] 네트워크 끊김 중 정책 동기화 실패가 정상적으로 처리됨 (크래시 없음)
- [ ] 네트워크 복구 후 자동으로 동기화 재시도
- [ ] 서버에서 변경된 정책이 정상 반영
- [ ] 오프라인 중 로컬 캐시 정책은 유지

### 7.9.4 배터리 최적화에 의한 WorkManager 중단 확인

**테스트 절차:**

1. DPC 앱의 배터리 최적화 상태 확인
2. 장시간(1시간+) 방치 후 WorkManager 작업 실행 확인
3. Doze 모드 시뮬레이션 후 작업 실행 확인

**Doze 모드 시뮬레이션:**

```bash
# Doze 모드 강제 진입
adb shell dumpsys deviceidle force-idle

# Doze 모드 상태 확인
adb shell dumpsys deviceidle get deep
# 예상: IDLE

# WorkManager 작업 실행 확인 (Doze 중에도 실행되어야 함)
adb logcat -s PolicySyncWorker

# Doze 모드 해제
adb shell dumpsys deviceidle unforce

# App Standby 상태 확인
adb shell dumpsys usagestats | grep "placen"
```

**배터리 최적화 예외 확인:**

```bash
# 배터리 최적화 화이트리스트 확인
adb shell dumpsys deviceidle whitelist | grep "placen"

# 화이트리스트에 추가 (코드에서 requestIgnoreBatteryOptimizations 호출)
# 또는 수동:
adb shell dumpsys deviceidle whitelist +com.placen.androiddevicepolicy
```

**확인 항목:**
- [ ] DPC 앱이 배터리 최적화 예외(화이트리스트)에 등록됨
- [ ] Doze 모드에서도 중요 WorkManager 작업 실행
- [ ] App Standby에서 FCM high-priority 메시지 수신
- [ ] 장시간 방치 후에도 주기적 동기화 동작

### 7.9.5 추가 회귀 테스트 시나리오

| 시나리오 | 검증 항목 |
|---------|----------|
| OS 업데이트 후 | Device Owner 유지, 정책 유지, 신규 API 호환성 |
| DPC 앱 데이터 초기화 | Device Owner 유지, DataStore 초기화 후 재등록 |
| 다른 앱 설치/제거 | DPC 앱 및 정책에 영향 없음 |
| 저장 공간 부족 상태 | 사일런트 설치 실패 시 에러 처리, 앱 크래시 없음 |
| 시간대 변경 | WorkManager 스케줄 유지, 서버 통신 정상 |
| 언어 변경 | UI 문자열 정상 표시, 정책 동작 영향 없음 |

---

## 7.10 프로덕션 준비 체크리스트

### 7.10.1 APK 서명 키 백업

**필수 조치:**

| 항목 | 상세 |
|------|------|
| 키스토어 파일 백업 | `release-keystore.jks`를 최소 2개 이상의 안전한 위치에 백업 |
| 비밀번호 보관 | 키스토어 비밀번호, 키 비밀번호를 안전한 비밀번호 관리자에 저장 |
| 키 정보 문서화 | 키 별칭(alias), 유효기간, SHA-256 체크섬 기록 |
| 접근 제한 | 키스토어 파일 접근 권한을 최소 인원으로 제한 |

**주의:** 키스토어를 분실하면 동일한 서명으로 APK를 생성할 수 없으며, 이 경우:
- 기존 기기에서 DPC 앱 업데이트 불가
- 새 키스토어로 재서명 시 체크섬 변경 → QR 코드 재생성 필요
- 기존 Device Owner 기기는 앱 제거 후 재설치 필요 (공장 초기화)

**키스토어 백업 명령어:**

```bash
# 키스토어 정보 확인
keytool -list -v -keystore release-keystore.jks

# 키스토어 백업 (암호화된 위치에 저장)
cp release-keystore.jks /path/to/secure/backup/
cp release-keystore.jks /path/to/second/backup/

# 키스토어 유효기간 확인
keytool -list -v -keystore release-keystore.jks | grep "Valid"
# 최소 25년 이상의 유효기간 권장
```

### 7.10.2 ProGuard/R8 난독화 확인

```bash
# Release 빌드에서 난독화 적용 확인
./gradlew :app:assembleRelease

# 매핑 파일 확인 (크래시 리포트 디코딩에 필요)
ls -la app/build/outputs/mapping/release/mapping.txt

# 매핑 파일 백업 (각 릴리스 버전별로 보관)
cp app/build/outputs/mapping/release/mapping.txt \
   mappings/mapping-v1.0.0.txt

# 난독화 후 앱 정상 동작 확인
# - DPCReceiver가 정상 동작하는지 (ProGuard keep 규칙)
# - Retrofit API 호출이 정상인지 (직렬화 keep 규칙)
# - WorkManager Worker가 정상인지 (keep 규칙)
```

**확인 항목:**
- [ ] `isMinifyEnabled = true` 설정 확인
- [ ] `isShrinkResources = true` 설정 확인
- [ ] `proguard-rules.pro`에 필수 keep 규칙 포함
- [ ] 난독화 후 모든 기능 정상 동작 테스트
- [ ] `mapping.txt` 파일 버전별 백업

### 7.10.3 로그 레벨 조정

**릴리스 빌드에서 로그 제거/조정:**

```kotlin
// util/Logger.kt (권장 구현)
object Logger {
    fun d(tag: String, message: String) {
        if (BuildConfig.DEBUG) {
            Log.d(tag, message)
        }
    }
    
    fun i(tag: String, message: String) {
        Log.i(tag, message)  // INFO는 릴리스에서도 유지 (선택)
    }
    
    fun w(tag: String, message: String) {
        Log.w(tag, message)  // WARNING은 릴리스에서도 유지
    }
    
    fun e(tag: String, message: String, throwable: Throwable? = null) {
        Log.e(tag, message, throwable)  // ERROR는 항상 유지
        // Crashlytics에 전송 (선택)
        // Firebase.crashlytics.recordException(throwable ?: Exception(message))
    }
}
```

**ProGuard로 로그 제거 (대안):**

```proguard
# proguard-rules.pro
# Release 빌드에서 Log.d, Log.v 호출 제거
-assumenosideeffects class android.util.Log {
    public static int d(...);
    public static int v(...);
}
```

**확인 항목:**
- [ ] Release 빌드에서 Verbose/Debug 로그 미출력
- [ ] 민감한 정보(API 키, 토큰, 비밀번호)가 로그에 포함되지 않음
- [ ] Error/Warning 로그는 유지 (문제 진단을 위해)

### 7.10.4 Crashlytics / 에러 리포팅 설정

**Firebase Crashlytics 설정 (권장):**

```kotlin
// app/build.gradle.kts
plugins {
    // ...
    id("com.google.firebase.crashlytics")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.8.0"))
    implementation("com.google.firebase:firebase-crashlytics-ktx")
    implementation("com.google.firebase:firebase-analytics-ktx")
}
```

```kotlin
// DPCApplication.kt
override fun onCreate() {
    super.onCreate()
    
    // Crashlytics 초기화
    FirebaseCrashlytics.getInstance().apply {
        setCrashlyticsCollectionEnabled(!BuildConfig.DEBUG)
        setCustomKey("device_id", DeviceIdUtil.getDeviceId(this@DPCApplication))
        setCustomKey("is_device_owner", isDeviceOwner().toString())
    }
}
```

**확인 항목:**
- [ ] Firebase 프로젝트 설정 완료 (`google-services.json`)
- [ ] Crashlytics가 릴리스 빌드에서만 활성화
- [ ] 매핑 파일이 Firebase에 자동 업로드 (CI/CD 설정)
- [ ] 테스트 크래시로 Crashlytics 대시보드에 보고 확인

### 7.10.5 QR 코드 인쇄/배포 준비

**인쇄 가이드:**

| 항목 | 권장 사항 |
|------|----------|
| 크기 | 최소 3cm x 3cm (권장 5cm x 5cm 이상) |
| 해상도 | 300 DPI 이상 |
| 에러 보정 | Level H (30% 복원 가능) |
| 색상 | 검정색 QR + 흰색 배경 (고대비) |
| 여백 | QR 코드 주변 최소 4모듈 크기의 흰색 여백(Quiet Zone) |
| 재질 | 무광 용지 (반사 방지) |
| 라미네이팅 | 무광 라미네이팅 권장 (광택은 카메라 반사 유발) |

**배포 형태:**

| 형태 | 용도 |
|------|------|
| A4 출력물 | 소규모 배포, 사내 사용 |
| 명함 크기 카드 | 현장 기술자 휴대용 |
| 스티커 | 기기 박스에 부착 |
| 디지털 (화면 표시) | 관리자 앱/웹에서 직접 표시 |

**주의사항:**
- WiFi 비밀번호가 QR에 포함된 경우 보안에 유의 (QR 코드 관리 필요)
- QR 코드에 유효기간 개념이 없으므로, APK URL 변경 시 QR 코드 재생성 필요
- 여러 WiFi 환경에 대응하려면 WiFi 정보를 제외한 QR 코드 사용 (수동 WiFi 연결)

### 7.10.6 관리자 교육 자료

**교육 포함 항목:**

| 항목 | 내용 |
|------|------|
| 프로비저닝 절차 | Step 5~12 요약 (공장 초기화 → QR 스캔 → 완료) |
| 기기별 QR 진입법 | Samsung 6탭, Pixel/기타 7탭 |
| 흔한 오류 대처 | 7.5절 요약 (QR 인식 실패, 다운로드 실패 등) |
| 관리 콘솔 사용법 | 정책 변경, 앱 설치, 기기 잠금 등 (Phase 6 구현 시) |
| 비상 연락처 | 기술 지원 담당자 연락처 |
| DPC 앱 업데이트 절차 | APK 빌드 → 업로드 → (선택) QR 재생성 |

---

## 7.11 성능 테스트

### 7.11.1 정책 동기화 간격 최적화

**기본 설정:** 15분 간격 (`POLICY_SYNC_INTERVAL_MINUTES = 15L`)

**테스트:**

```bash
# WorkManager 작업 실행 간격 확인
adb logcat -s PolicySyncWorker | grep "sync started"

# 실제 동기화 소요 시간 측정
# 로그에서 시작/완료 시간 확인
adb logcat -s PolicySyncWorker | grep -E "sync (started|completed)"
```

**최적화 기준:**

| 간격 | 적합한 상황 | 배터리 영향 |
|------|------------|------------|
| 5분 | 보안 최우선, 정책 변경 빈번 | 높음 |
| 15분 | 일반적인 기업 환경 (기본값) | 중간 |
| 30분 | 정책 변경 드묾, 배터리 중요 | 낮음 |
| 60분 | 거의 변경 없음 + FCM 즉시 동기화 병용 | 최소 |

**권장:** 기본 동기화 간격은 30~60분으로 설정하고, 정책 변경 시 FCM으로 즉시 동기화 트리거하는 방식이 가장 효율적입니다.

### 7.11.2 APK 다운로드 속도

**테스트:**

```bash
# 다운로드 시간 측정
adb logcat -s ApkDownloader | grep -E "download (started|completed|progress)"

# 서버 측 다운로드 속도 참고
curl -o /dev/null -w "Download: %{speed_download} bytes/sec, Time: %{time_total}s\n" \
  https://your-domain.com/downloads/app-release.apk
```

**최적화:**
- CDN 사용 시 다운로드 속도 향상 (CloudFront, CloudFlare 등)
- APK 크기 최소화 (R8 shrink, 불필요한 리소스 제거)
- `app/build.gradle.kts`에서 `isShrinkResources = true` 확인
- 네이티브 라이브러리 포함 시 ABI 분리: `splits { abi { ... } }`

### 7.11.3 배터리 소모 측정

**테스트 절차:**

```bash
# 배터리 통계 초기화
adb shell dumpsys batterystats --reset

# 일정 시간(2~4시간) 사용 후 통계 확인
adb shell dumpsys batterystats | grep "placen"

# 또는 Battery Historian으로 분석
adb bugreport > bugreport.zip
# https://bathist.ef.lc/ 에서 분석
```

**주요 확인 항목:**

| 항목 | 허용 범위 | 문제 시 조치 |
|------|----------|-------------|
| CPU 사용량 | < 1% (대기 시) | WorkManager 간격 늘리기 |
| 네트워크 사용량 | < 1MB/일 | 동기화 데이터 크기 최적화 |
| Wakelock 시간 | < 1분/시간 | 불필요한 Wakelock 제거 |
| 알람 횟수 | < 10회/시간 | WorkManager에 위임 |

### 7.11.4 메모리 사용량

**테스트:**

```bash
# DPC 앱 메모리 사용량
adb shell dumpsys meminfo com.placen.androiddevicepolicy

# 주요 확인 항목:
# - Total PSS (Proportional Set Size): 앱의 실제 메모리 점유
# - Java Heap: Java/Kotlin 객체 메모리
# - Native Heap: JNI/Native 라이브러리 메모리
# - Code: APK 코드 메모리

# 메모리 누수 확인 (장시간 실행 후)
# 1시간 간격으로 3회 이상 측정하여 메모리가 지속 증가하는지 확인
```

**허용 범위:**

| 항목 | 허용 범위 | 비고 |
|------|----------|------|
| Total PSS (대기) | < 50MB | 백그라운드 대기 상태 |
| Total PSS (활성) | < 100MB | UI 활성 상태 |
| Java Heap | < 30MB | |
| Native Heap | < 20MB | OkHttp 포함 |

---

## 7.12 완료 체크리스트 (전체 프로젝트 최종)

### Phase 1: 프로젝트 구조 설계

- [ ] 프로젝트 디렉토리 구조 생성
- [ ] `libs.versions.toml` 버전 카탈로그 설정
- [ ] `build.gradle.kts` 의존성 추가
- [ ] `DPCApplication.kt` 구현
- [ ] `Constants.kt` 구현
- [ ] ProGuard 규칙 설정
- [ ] Debug/Release 빌드 정상 확인

### Phase 2: DeviceAdminReceiver 구현

- [ ] `device_admin.xml` 리소스 파일 작성
- [ ] `DPCReceiver.kt` (DeviceAdminReceiver) 구현
- [ ] `AndroidManifest.xml` 에 receiver 등록
- [ ] `onProfileProvisioningComplete()` 구현
- [ ] `BootReceiver.kt` 구현 (BOOT_COMPLETED)
- [ ] Device Owner 등록 테스트 (adb)

### Phase 3: 정책 관리 구현

- [ ] `PolicyManager.kt` (DevicePolicyManager 래퍼) 구현
- [ ] `DevicePolicy.kt` 데이터 모델 구현
- [ ] `PolicyRepository.kt` (DataStore 로컬 캐시) 구현
- [ ] `PolicySyncWorker.kt` (WorkManager) 구현
- [ ] 각 정책 API 호출 구현:
  - [ ] 카메라 차단/해제
  - [ ] 화면 캡처 차단/해제
  - [ ] 공장 초기화 차단/해제
  - [ ] USB 파일 전송 차단/해제
  - [ ] 키오스크 모드 설정/해제
  - [ ] 앱 설치/제거 차단/해제
  - [ ] 비밀번호 복잡도 설정
  - [ ] 사용자 제한 설정/해제

### Phase 4: 사일런트 앱 설치

- [ ] `AppInstaller.kt` (PackageInstaller API) 구현
- [ ] `ApkDownloader.kt` (OkHttp 다운로드) 구현
- [ ] `InstallQueue.kt` (설치 큐 관리) 구현
- [ ] `InstallResultReceiver.kt` (설치 결과 수신) 구현
- [ ] `AppInstallService.kt` (포그라운드 서비스) 구현
- [ ] 사일런트 설치 테스트 (Device Owner 상태에서)
- [ ] 사일런트 제거 테스트
- [ ] 설치 실패 에러 처리

### Phase 5: APK 호스팅 & QR 코드

- [ ] Release 키스토어 생성 및 백업
- [ ] Release APK 빌드 + 서명
- [ ] SHA-256 체크섬 추출
- [ ] APK 호스팅 (GitHub Releases / S3 / Firebase)
- [ ] QR 코드 JSON 페이로드 작성
- [ ] QR 코드 생성 (이미지)
- [ ] QR 코드 스캔으로 프로비저닝 테스트 (실기기)

### Phase 6: 관리 서버 구축 (선택)

- [ ] REST API 서버 구축
- [ ] 기기 등록 API 구현
- [ ] 정책 CRUD API 구현
- [ ] FCM 연동 (Firebase Admin SDK)
- [ ] 원격 명령 API 구현
- [ ] 웹 관리 콘솔 (기본)
- [ ] DPC 앱 ↔ 서버 통신 테스트

### Phase 7: 통합 테스트 & 디버깅

- [ ] End-to-End 프로비저닝 테스트 (Step 1~13)
- [ ] 에뮬레이터 테스트 (adb Device Owner)
- [ ] 실기기 테스트 (Samsung, Pixel 각 1대 이상)
- [ ] 정책 검증 (카메라, USB, 키오스크 등)
- [ ] 사일런트 설치 검증
- [ ] 서버 통신 검증 (Phase 6 구현 시)
- [ ] 회귀 테스트:
  - [ ] 앱 업데이트 후 Device Owner 유지
  - [ ] 기기 재부팅 후 정책 유지
  - [ ] 네트워크 끊김/복구 시 동기화
  - [ ] 배터리 최적화 영향 확인
- [ ] 성능 테스트:
  - [ ] 동기화 간격 최적화
  - [ ] 배터리 소모 측정
  - [ ] 메모리 사용량 확인
- [ ] 프로덕션 준비:
  - [ ] APK 서명 키 백업 완료
  - [ ] ProGuard 난독화 확인
  - [ ] 로그 레벨 조정 (릴리스)
  - [ ] Crashlytics 설정 (선택)
  - [ ] QR 코드 인쇄/배포 준비
  - [ ] 관리자 교육 자료 준비

### 최종 산출물 확인

- [ ] Release APK (서명됨, 난독화됨)
- [ ] QR 코드 이미지 (인쇄 가능 품질)
- [ ] APK 호스팅 URL (HTTPS, 접근 가능)
- [ ] 키스토어 백업 (안전한 위치 2곳 이상)
- [ ] 매핑 파일 백업 (버전별)
- [ ] 관리 서버 배포 (Phase 6 구현 시)
- [ ] 관리자 교육 자료

---

> **이전:** [Phase 6: 관리 서버 구축 (선택)](./phase-6-management-server.md)
> **전체 개요:** [README](./README.md)
