# Phase 5: APK 호스팅 & QR 코드 프로비저닝

## 목표

Release APK를 서명하고, HTTPS 접근 가능한 호스팅 서비스에 배포한 뒤, QR 코드 프로비저닝에 필요한 JSON 페이로드를 구성하고 QR 코드를 생성합니다. CI/CD 파이프라인을 통해 코드 push부터 QR 생성까지 전 과정을 자동화합니다.

**예상 소요 시간:** 2~3일

---

## 5.1 APK 서명 설정

Android 기기가 QR 코드로 프로비저닝할 때, 다운로드한 APK의 서명 인증서 SHA-256 체크섬을 검증합니다. 따라서 안정적인 릴리스 키스토어를 생성하고 관리하는 것이 핵심입니다.

### 5.1.1 Keystore 생성

```bash
# Release용 keystore 생성 (PKCS12 형식, 권장)
keytool -genkeypair \
  -alias dpc-release-key \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10950 \
  -storetype PKCS12 \
  -keystore release-keystore.p12 \
  -storepass 'YOUR_STORE_PASSWORD' \
  -keypass 'YOUR_KEY_PASSWORD' \
  -dname "CN=Placen DPC, OU=Mobile, O=Placen, L=Seoul, ST=Seoul, C=KR"
```

**매개변수 설명:**

| 매개변수 | 설명 | 권장값 |
|----------|------|--------|
| `-alias` | 키 쌍의 별칭 | `dpc-release-key` |
| `-keyalg` | 키 알고리즘 | `RSA` (2048비트 이상) |
| `-keysize` | 키 크기(비트) | `2048` (보안 요건 따라 4096도 가능) |
| `-validity` | 유효 기간(일) | `10950` (30년) |
| `-storetype` | 키스토어 형식 | `PKCS12` (JKS보다 범용적) |
| `-keystore` | 출력 파일 경로 | `release-keystore.p12` |
| `-dname` | 인증서 DN (Distinguished Name) | 조직 정보에 맞게 설정 |

> **참고:** JKS 형식도 사용 가능합니다. JKS를 사용할 경우 파일 확장자를 `.jks`로, `-storetype`을 `JKS`로 변경합니다.

**생성 확인:**

```bash
# keystore 내용 확인
keytool -list -v -keystore release-keystore.p12 -storepass 'YOUR_STORE_PASSWORD'
```

출력 예시:

```
Keystore type: PKCS12
Keystore provider: SUN

Your keystore contains 1 entry

Alias name: dpc-release-key
Creation date: Apr 8, 2026
Entry type: PrivateKeyEntry
Certificate chain length: 1
Certificate[1]:
Owner: CN=Placen DPC, OU=Mobile, O=Placen, L=Seoul, ST=Seoul, C=KR
Issuer: CN=Placen DPC, OU=Mobile, O=Placen, L=Seoul, ST=Seoul, C=KR
Serial number: 1a2b3c4d
Valid from: Tue Apr 08 09:00:00 KST 2026 until: Mon Apr 01 09:00:00 KST 2056
Certificate fingerprints:
         SHA1: AB:CD:EF:12:34:56:78:90:AB:CD:EF:12:34:56:78:90:AB:CD:EF:12
         SHA256: A1:B2:C3:D4:E5:F6:01:02:03:04:05:06:07:08:09:0A:0B:0C:0D:0E:0F:10:11:12:13:14:15:16:17:18:19:1A
```

### 5.1.2 `build.gradle.kts` signingConfigs 설정

**`app/build.gradle.kts`에 추가/수정:**

```kotlin
android {
    // ... 기존 설정 ...

    signingConfigs {
        create("release") {
            // 방법 1: local.properties에서 읽기 (로컬 개발)
            // 방법 2: 환경변수에서 읽기 (CI/CD)
            val props = project.rootProject.file("local.properties")
            if (props.exists()) {
                val localProperties = java.util.Properties()
                localProperties.load(props.inputStream())
                storeFile = file(localProperties.getProperty("RELEASE_STORE_FILE", ""))
                storePassword = localProperties.getProperty("RELEASE_STORE_PASSWORD", "")
                keyAlias = localProperties.getProperty("RELEASE_KEY_ALIAS", "")
                keyPassword = localProperties.getProperty("RELEASE_KEY_PASSWORD", "")
            } else {
                // CI/CD 환경: 환경변수에서 읽기
                storeFile = file(System.getenv("RELEASE_STORE_FILE") ?: "release-keystore.p12")
                storePassword = System.getenv("RELEASE_STORE_PASSWORD") ?: ""
                keyAlias = System.getenv("RELEASE_KEY_ALIAS") ?: ""
                keyPassword = System.getenv("RELEASE_KEY_PASSWORD") ?: ""
            }
        }
    }

    buildTypes {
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
}
```

### 5.1.3 `local.properties` 설정 (로컬 개발용)

프로젝트 루트의 `local.properties`에 다음을 추가합니다:

```properties
# === Release Signing ===
RELEASE_STORE_FILE=../release-keystore.p12
RELEASE_STORE_PASSWORD=your_store_password_here
RELEASE_KEY_ALIAS=dpc-release-key
RELEASE_KEY_PASSWORD=your_key_password_here
```

### 5.1.4 Release 빌드 서명 자동화

```bash
# Release APK 빌드 (서명 자동 적용)
./gradlew :app:assembleRelease

# 빌드 결과 확인
ls -la app/build/outputs/apk/release/app-release.apk

# APK 서명 검증
# Android SDK의 build-tools에 포함된 apksigner 사용
$ANDROID_HOME/build-tools/36.0.0/apksigner verify --verbose app/build/outputs/apk/release/app-release.apk
```

출력 예시:

```
Verifies
Verified using v1 scheme (JAR signing): true
Verified using v2 scheme (APK Signature Scheme v2): true
Verified using v3 scheme (APK Signature Scheme v3): true
Verified using v4 scheme (APK Signature Scheme v4): false
Number of signers: 1
```

### 5.1.5 Keystore 보안 관리

#### `.gitignore`에 추가 (필수)

```gitignore
# Keystores
*.jks
*.p12
*.keystore
release-keystore.*

# 서명 관련
local.properties
signing.properties
```

#### CI/CD에서의 Keystore 관리

**GitHub Actions Secrets:**

| Secret 이름 | 값 | 설명 |
|-------------|---|------|
| `RELEASE_KEYSTORE_BASE64` | keystore 파일을 Base64 인코딩한 문자열 | keystore 파일 자체 |
| `RELEASE_STORE_PASSWORD` | keystore 비밀번호 | storePassword |
| `RELEASE_KEY_ALIAS` | 키 별칭 | keyAlias |
| `RELEASE_KEY_PASSWORD` | 키 비밀번호 | keyPassword |

**Keystore를 Base64로 인코딩:**

```bash
# keystore 파일을 Base64로 인코딩 (줄바꿈 없이)
base64 -i release-keystore.p12 | tr -d '\n' > keystore-base64.txt

# macOS에서:
base64 -i release-keystore.p12 -o keystore-base64.txt

# 내용을 GitHub Secrets에 저장 후 keystore-base64.txt 파일 삭제
cat keystore-base64.txt
rm keystore-base64.txt
```

**CI에서 Keystore 복원:**

```yaml
- name: Decode keystore
  run: |
    echo "${{ secrets.RELEASE_KEYSTORE_BASE64 }}" | base64 --decode > app/release-keystore.p12
```

#### 추가 보안 권장사항

| 항목 | 설명 |
|------|------|
| 키스토어 백업 | 안전한 외부 저장소(1Password, AWS Secrets Manager 등)에 백업 |
| 접근 제한 | 서명 키에 접근 가능한 인원을 최소화 |
| 키 분실 대비 | 키스토어 분실 시 동일 체크섬 재생성 불가 -> 모든 QR 코드 재생성 필요 |
| 키 갱신 계획 | 인증서 만료 전 갱신 계획 수립 (30년 유효기간 권장) |
| 감사 로그 | CI/CD 빌드 로그에서 서명 관련 출력 확인 |

---

## 5.2 SHA-256 체크섬 생성

QR 코드 프로비저닝 JSON의 `android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM` 필드에는 APK 서명 인증서의 SHA-256 해시를 **URL-safe Base64**로 인코딩한 값이 필요합니다.

> **핵심 원리:** 체크섬은 APK 파일 자체의 해시가 아니라, **APK에 서명한 인증서(signing certificate)의 SHA-256 해시**입니다. 동일한 키스토어로 서명한 APK는 버전이 달라도 항상 동일한 체크섬을 갖습니다.

### 5.2.1 방법 A: Keystore에서 직접 추출 (가장 간단)

APK를 빌드하기 전에도 체크섬을 계산할 수 있습니다.

```bash
# 1단계: keystore에서 인증서의 SHA-256 fingerprint 추출
keytool -list -v \
  -keystore release-keystore.p12 \
  -alias dpc-release-key \
  -storepass 'YOUR_STORE_PASSWORD' \
  | grep "SHA256:"
```

출력 예시:

```
SHA256: A1:B2:C3:D4:E5:F6:01:02:03:04:05:06:07:08:09:0A:0B:0C:0D:0E:0F:10:11:12:13:14:15:16:17:18:19:1A
```

```bash
# 2단계: 콜론으로 구분된 16진수 -> 바이너리 -> URL-safe Base64
# (한 줄 명령어)
keytool -list -v \
  -keystore release-keystore.p12 \
  -alias dpc-release-key \
  -storepass 'YOUR_STORE_PASSWORD' \
  | grep "SHA256:" \
  | awk '{print $2}' \
  | tr -d ':' \
  | xxd -r -p \
  | base64 \
  | tr '+/' '-_' \
  | tr -d '='
```

출력 예시:

```
obLD1OX2AQIDBAUGBwgJCgsMDQ4PEBESExQVFhcYGRo
```

**각 단계 설명:**

| 단계 | 명령 | 역할 |
|------|------|------|
| 1 | `keytool -list -v` | keystore에서 인증서 정보 출력 |
| 2 | `grep "SHA256:"` | SHA-256 fingerprint 줄만 추출 |
| 3 | `awk '{print $2}'` | 해시값 부분만 추출 |
| 4 | `tr -d ':'` | 콜론 제거 -> 순수 16진수 문자열 |
| 5 | `xxd -r -p` | 16진수 -> 바이너리 변환 |
| 6 | `base64` | 바이너리 -> 표준 Base64 인코딩 |
| 7 | `tr '+/' '-_'` | 표준 Base64 -> URL-safe Base64 (`+` -> `-`, `/` -> `_`) |
| 8 | `tr -d '='` | 패딩 문자 `=` 제거 |

### 5.2.2 방법 B: 서명된 APK에서 추출 (apksigner)

빌드 완료 후 APK 파일에서 직접 추출합니다.

```bash
# apksigner로 서명 인증서 SHA-256 다이제스트 확인
$ANDROID_HOME/build-tools/36.0.0/apksigner verify \
  --print-certs \
  app/build/outputs/apk/release/app-release.apk
```

출력 예시:

```
Signer #1 certificate DN: CN=Placen DPC, OU=Mobile, O=Placen, L=Seoul, ST=Seoul, C=KR
Signer #1 certificate SHA-256 digest: a1b2c3d4e5f60102030405060708090a0b0c0d0e0f101112131415161718191a
Signer #1 certificate SHA-1 digest: abcdef1234567890abcdef1234567890abcdef12
Signer #1 certificate MD5 digest: abcdef1234567890abcdef12345678
```

```bash
# SHA-256 digest를 URL-safe Base64로 변환 (한 줄 명령어)
$ANDROID_HOME/build-tools/36.0.0/apksigner verify \
  --print-certs \
  app/build/outputs/apk/release/app-release.apk \
  | grep "SHA-256 digest" \
  | awk '{print $NF}' \
  | xxd -r -p \
  | base64 \
  | tr '+/' '-_' \
  | tr -d '='
```

### 5.2.3 방법 C: Python 스크립트로 추출

**`scripts/extract_checksum.py`:**

```python
#!/usr/bin/env python3
"""
APK 서명 인증서의 SHA-256 체크섬을 URL-safe Base64로 추출하는 스크립트.

사용법:
    python3 scripts/extract_checksum.py app/build/outputs/apk/release/app-release.apk

또는 keystore에서 직접 추출:
    python3 scripts/extract_checksum.py --keystore release-keystore.p12 --alias dpc-release-key --password YOUR_PASSWORD
"""

import argparse
import hashlib
import base64
import subprocess
import sys
import re
import tempfile
import os


def extract_from_apk(apk_path: str) -> str:
    """서명된 APK에서 서명 인증서의 SHA-256 체크섬을 추출합니다."""

    # apksigner 경로 자동 탐색
    android_home = os.environ.get("ANDROID_HOME") or os.environ.get("ANDROID_SDK_ROOT")
    if not android_home:
        print("오류: ANDROID_HOME 또는 ANDROID_SDK_ROOT 환경변수를 설정하세요.", file=sys.stderr)
        sys.exit(1)

    # build-tools에서 가장 최신 버전 찾기
    build_tools_dir = os.path.join(android_home, "build-tools")
    if os.path.isdir(build_tools_dir):
        versions = sorted(os.listdir(build_tools_dir), reverse=True)
        apksigner = os.path.join(build_tools_dir, versions[0], "apksigner")
    else:
        apksigner = "apksigner"

    result = subprocess.run(
        [apksigner, "verify", "--print-certs", apk_path],
        capture_output=True, text=True
    )

    if result.returncode != 0:
        print(f"오류: apksigner 실행 실패\n{result.stderr}", file=sys.stderr)
        sys.exit(1)

    # SHA-256 digest 추출
    for line in result.stdout.splitlines():
        if "SHA-256 digest" in line:
            hex_digest = line.split(":")[-1].strip()
            # 16진수 문자열 -> 바이너리 -> URL-safe Base64 (패딩 제거)
            raw_bytes = bytes.fromhex(hex_digest)
            checksum = base64.urlsafe_b64encode(raw_bytes).rstrip(b"=").decode("ascii")
            return checksum

    print("오류: SHA-256 digest를 찾을 수 없습니다.", file=sys.stderr)
    sys.exit(1)


def extract_from_keystore(keystore_path: str, alias: str, password: str) -> str:
    """Keystore에서 인증서의 SHA-256 체크섬을 추출합니다."""

    result = subprocess.run(
        [
            "keytool", "-list", "-v",
            "-keystore", keystore_path,
            "-alias", alias,
            "-storepass", password,
        ],
        capture_output=True, text=True
    )

    if result.returncode != 0:
        print(f"오류: keytool 실행 실패\n{result.stderr}", file=sys.stderr)
        sys.exit(1)

    # SHA256: XX:XX:XX:... 패턴 추출
    for line in result.stdout.splitlines():
        if "SHA256:" in line:
            hex_with_colons = line.split("SHA256:")[-1].strip()
            hex_digest = hex_with_colons.replace(":", "")
            raw_bytes = bytes.fromhex(hex_digest)
            checksum = base64.urlsafe_b64encode(raw_bytes).rstrip(b"=").decode("ascii")
            return checksum

    print("오류: SHA256 fingerprint를 찾을 수 없습니다.", file=sys.stderr)
    sys.exit(1)


def main():
    parser = argparse.ArgumentParser(
        description="APK 서명 인증서의 SHA-256 체크섬을 URL-safe Base64로 추출"
    )
    parser.add_argument("apk", nargs="?", help="APK 파일 경로")
    parser.add_argument("--keystore", help="Keystore 파일 경로")
    parser.add_argument("--alias", help="키 별칭")
    parser.add_argument("--password", help="Keystore 비밀번호")

    args = parser.parse_args()

    if args.keystore:
        if not args.alias or not args.password:
            parser.error("--keystore 사용 시 --alias와 --password도 필요합니다.")
        checksum = extract_from_keystore(args.keystore, args.alias, args.password)
    elif args.apk:
        checksum = extract_from_apk(args.apk)
    else:
        parser.error("APK 경로 또는 --keystore를 지정하세요.")
        return

    print(f"\n{'=' * 60}")
    print(f"SHA-256 체크섬 (URL-safe Base64, 패딩 없음):")
    print(f"  {checksum}")
    print(f"{'=' * 60}")
    print(f"\nQR JSON에서 사용:")
    print(f'  "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM": "{checksum}"')


if __name__ == "__main__":
    main()
```

**사용 예시:**

```bash
# APK에서 추출
python3 scripts/extract_checksum.py app/build/outputs/apk/release/app-release.apk

# Keystore에서 직접 추출
python3 scripts/extract_checksum.py \
  --keystore release-keystore.p12 \
  --alias dpc-release-key \
  --password YOUR_STORE_PASSWORD
```

### 5.2.4 URL-safe Base64 인코딩 변환 상세

QR 프로비저닝은 반드시 **URL-safe Base64 (RFC 4648 Section 5)** 형식을 요구합니다.

| 항목 | 표준 Base64 | URL-safe Base64 |
|------|-------------|-----------------|
| 62번 문자 | `+` | `-` |
| 63번 문자 | `/` | `_` |
| 패딩 | `=` (있음) | 제거 |

**변환 예시:**

```
표준 Base64:  obLD1OX2AQIDBAUGBwgJCg+MDQ4P/xA==
                                      ^        ^  ^^
URL-safe:     obLD1OX2AQIDBAUGBwgJCg-MDQ4P_xA
                                      ^        ^
```

> **주의:** `android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM` 값에 표준 Base64를 사용하면 프로비저닝이 실패합니다. 반드시 URL-safe Base64로 변환하고 패딩 `=`을 제거해야 합니다.

### 5.2.5 체크섬 검증 스크립트

**`scripts/extract_checksum.sh`:**

```bash
#!/bin/bash
# APK 서명 인증서 체크섬 추출 스크립트
# 사용법: ./scripts/extract_checksum.sh [APK_PATH]

set -euo pipefail

APK_PATH="${1:-app/build/outputs/apk/release/app-release.apk}"

if [ ! -f "$APK_PATH" ]; then
    echo "오류: APK 파일을 찾을 수 없습니다: $APK_PATH"
    echo "사용법: $0 [APK_PATH]"
    exit 1
fi

# ANDROID_HOME 확인
ANDROID_HOME="${ANDROID_HOME:-${ANDROID_SDK_ROOT:-}}"
if [ -z "$ANDROID_HOME" ]; then
    echo "오류: ANDROID_HOME 환경변수를 설정하세요."
    exit 1
fi

# 최신 build-tools 찾기
BUILD_TOOLS_DIR="$ANDROID_HOME/build-tools"
LATEST_VERSION=$(ls "$BUILD_TOOLS_DIR" | sort -V | tail -1)
APKSIGNER="$BUILD_TOOLS_DIR/$LATEST_VERSION/apksigner"

if [ ! -f "$APKSIGNER" ]; then
    echo "오류: apksigner를 찾을 수 없습니다: $APKSIGNER"
    exit 1
fi

echo "APK: $APK_PATH"
echo "apksigner: $APKSIGNER"
echo ""

# APK 서명 검증
echo "=== APK 서명 검증 ==="
$APKSIGNER verify --verbose "$APK_PATH"
echo ""

# SHA-256 체크섬 추출 및 변환
echo "=== SHA-256 체크섬 ==="
CHECKSUM=$($APKSIGNER verify --print-certs "$APK_PATH" \
    | grep "SHA-256 digest" \
    | head -1 \
    | awk '{print $NF}' \
    | xxd -r -p \
    | base64 \
    | tr '+/' '-_' \
    | tr -d '=')

echo "URL-safe Base64 (패딩 없음): $CHECKSUM"
echo ""
echo "QR JSON 필드:"
echo "  \"android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM\": \"$CHECKSUM\""
```

```bash
chmod +x scripts/extract_checksum.sh
./scripts/extract_checksum.sh
```

---

## 5.3 GitHub Releases 호스팅

GitHub Releases는 무료이며 HTTPS를 기본 지원합니다. 소규모~중규모 배포에 가장 적합한 선택입니다.

### 5.3.1 수동 업로드 방법

1. GitHub 저장소 페이지 접속
2. **Releases** > **Create a new release** 클릭
3. 태그 생성: `v1.0.0`
4. Release title: `v1.0.0 - Initial Release`
5. **Attach binaries** 영역에 `app-release.apk` 드래그 앤 드롭
6. Release notes에 SHA-256 체크섬 포함
7. **Publish release** 클릭

**다운로드 URL 형식:**

```
https://github.com/{owner}/{repo}/releases/download/{tag}/app-release.apk
```

예시:

```
https://github.com/placen/AndroidDevicePolicy/releases/download/v1.0.0/app-release.apk
```

**GitHub CLI로 업로드:**

```bash
# Release 생성 + APK 첨부
gh release create v1.0.0 \
  app/build/outputs/apk/release/app-release.apk \
  --title "v1.0.0 - Custom DPC Release" \
  --notes "## Custom DPC v1.0.0

### APK 서명 체크섬
\`\`\`
SHA-256 (URL-safe Base64): obLD1OX2AQIDBAUGBwgJCg-MDQ4P_xA
\`\`\`

### 변경사항
- 초기 릴리스
- Device Owner 프로비저닝 지원
- 기본 정책 관리 기능"
```

### 5.3.2 GitHub Actions CI/CD 워크플로우

**`.github/workflows/release.yml`:**

```yaml
name: Build and Release APK

on:
  push:
    tags:
      - 'v*'  # v1.0.0, v1.2.3 등 태그 push 시 실행

permissions:
  contents: write  # Release 생성에 필요

env:
  JAVA_VERSION: '21'
  JAVA_DISTRIBUTION: 'temurin'

jobs:
  build-and-release:
    runs-on: ubuntu-latest

    steps:
      # ── 1. 체크아웃 ──
      - name: Checkout repository
        uses: actions/checkout@v4

      # ── 2. JDK 설정 ──
      - name: Set up JDK ${{ env.JAVA_VERSION }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: ${{ env.JAVA_DISTRIBUTION }}

      # ── 3. Android SDK 설정 ──
      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      # ── 4. Gradle 캐시 설정 ──
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      # ── 5. Keystore 복원 ──
      - name: Decode keystore
        run: |
          echo "${{ secrets.RELEASE_KEYSTORE_BASE64 }}" | base64 --decode > app/release-keystore.p12

      # ── 6. Release APK 빌드 ──
      - name: Build Release APK
        env:
          RELEASE_STORE_FILE: release-keystore.p12
          RELEASE_STORE_PASSWORD: ${{ secrets.RELEASE_STORE_PASSWORD }}
          RELEASE_KEY_ALIAS: ${{ secrets.RELEASE_KEY_ALIAS }}
          RELEASE_KEY_PASSWORD: ${{ secrets.RELEASE_KEY_PASSWORD }}
        run: ./gradlew :app:assembleRelease

      # ── 7. APK 서명 검증 ──
      - name: Verify APK signature
        run: |
          BUILD_TOOLS=$(ls -d $ANDROID_HOME/build-tools/*/ | sort -V | tail -1)
          ${BUILD_TOOLS}apksigner verify --verbose app/build/outputs/apk/release/app-release.apk

      # ── 8. SHA-256 체크섬 계산 ──
      - name: Calculate SHA-256 checksum
        id: checksum
        run: |
          BUILD_TOOLS=$(ls -d $ANDROID_HOME/build-tools/*/ | sort -V | tail -1)

          # 서명 인증서 SHA-256 (URL-safe Base64)
          CERT_CHECKSUM=$(${BUILD_TOOLS}apksigner verify --print-certs \
            app/build/outputs/apk/release/app-release.apk \
            | grep "SHA-256 digest" \
            | head -1 \
            | awk '{print $NF}' \
            | xxd -r -p \
            | base64 \
            | tr '+/' '-_' \
            | tr -d '=')

          # APK 파일 자체의 SHA-256 (무결성 검증용)
          FILE_SHA256=$(sha256sum app/build/outputs/apk/release/app-release.apk | awk '{print $1}')

          # APK 파일 크기
          FILE_SIZE=$(stat -c%s app/build/outputs/apk/release/app-release.apk)
          FILE_SIZE_MB=$(echo "scale=2; $FILE_SIZE / 1048576" | bc)

          echo "cert_checksum=$CERT_CHECKSUM" >> $GITHUB_OUTPUT
          echo "file_sha256=$FILE_SHA256" >> $GITHUB_OUTPUT
          echo "file_size=${FILE_SIZE_MB}MB" >> $GITHUB_OUTPUT

          echo "인증서 SHA-256 (URL-safe Base64): $CERT_CHECKSUM"
          echo "APK 파일 SHA-256: $FILE_SHA256"
          echo "APK 파일 크기: ${FILE_SIZE_MB}MB"

      # ── 9. 태그에서 버전 추출 ──
      - name: Extract version from tag
        id: version
        run: echo "version=${GITHUB_REF#refs/tags/}" >> $GITHUB_OUTPUT

      # ── 10. GitHub Release 생성 + APK 첨부 ──
      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ steps.version.outputs.version }}
          name: "${{ steps.version.outputs.version }} - Custom DPC Release"
          body: |
            ## Custom DPC ${{ steps.version.outputs.version }}

            ### 다운로드
            - **APK 크기:** ${{ steps.checksum.outputs.file_size }}

            ### 서명 정보
            ```
            인증서 SHA-256 (URL-safe Base64): ${{ steps.checksum.outputs.cert_checksum }}
            APK 파일 SHA-256: ${{ steps.checksum.outputs.file_sha256 }}
            ```

            ### QR 코드 프로비저닝
            QR JSON의 체크섬 필드에 다음 값을 사용하세요:
            ```
            "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM": "${{ steps.checksum.outputs.cert_checksum }}"
            ```

            ### APK 다운로드 URL
            ```
            https://github.com/${{ github.repository }}/releases/download/${{ steps.version.outputs.version }}/app-release.apk
            ```
          files: |
            app/build/outputs/apk/release/app-release.apk
          draft: false
          prerelease: false

      # ── 11. Keystore 정리 ──
      - name: Clean up keystore
        if: always()
        run: rm -f app/release-keystore.p12
```

**워크플로우 트리거:**

```bash
# 태그 생성 후 push -> 자동 빌드 + 릴리스
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

---

## 5.4 AWS S3 호스팅

대규모 배포 또는 기업 환경에서 안정성, 속도, 접근 제어가 필요한 경우 AWS S3 + CloudFront 조합을 사용합니다.

### 5.4.1 S3 버킷 생성 및 퍼블릭 읽기 설정

**AWS CLI로 버킷 생성:**

```bash
# 버킷 생성 (ap-northeast-2 = 서울 리전)
aws s3 mb s3://placen-dpc-releases --region ap-northeast-2

# 퍼블릭 액세스 차단 해제 (퍼블릭 버킷 사용 시)
aws s3api put-public-access-block \
  --bucket placen-dpc-releases \
  --public-access-block-configuration \
    BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false
```

**버킷 정책 (퍼블릭 읽기 허용):**

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::placen-dpc-releases/apk/*"
        }
    ]
}
```

```bash
# 버킷 정책 적용
aws s3api put-bucket-policy \
  --bucket placen-dpc-releases \
  --policy file://bucket-policy.json
```

> **보안 대안:** 퍼블릭 버킷 대신 CloudFront OAI(Origin Access Identity)를 사용하면 S3 직접 접근을 차단하고 CloudFront를 통해서만 접근 가능하게 할 수 있습니다. 기업 환경에서는 이 방식을 권장합니다.

### 5.4.2 APK 업로드

```bash
# APK 업로드 (Content-Type 명시)
aws s3 cp \
  app/build/outputs/apk/release/app-release.apk \
  s3://placen-dpc-releases/apk/app-release.apk \
  --content-type "application/vnd.android.package-archive" \
  --region ap-northeast-2

# 버전별 업로드 (히스토리 관리)
aws s3 cp \
  app/build/outputs/apk/release/app-release.apk \
  s3://placen-dpc-releases/apk/v1.0.0/app-release.apk \
  --content-type "application/vnd.android.package-archive" \
  --region ap-northeast-2

# 최신 버전을 고정 경로에도 복사 (QR 코드 URL 고정용)
aws s3 cp \
  s3://placen-dpc-releases/apk/v1.0.0/app-release.apk \
  s3://placen-dpc-releases/apk/latest/app-release.apk \
  --content-type "application/vnd.android.package-archive"
```

**S3 다운로드 URL:**

```
https://placen-dpc-releases.s3.ap-northeast-2.amazonaws.com/apk/latest/app-release.apk
```

### 5.4.3 CloudFront 배포 설정

CloudFront를 사용하면 커스텀 도메인, HTTPS 인증서, 글로벌 CDN 캐싱을 적용할 수 있습니다.

**AWS CLI로 CloudFront 배포 생성:**

```bash
# 배포 설정 파일 생성
cat > cloudfront-config.json << 'CFJSON'
{
    "CallerReference": "placen-dpc-releases-2026",
    "Comment": "Placen DPC APK distribution",
    "DefaultCacheBehavior": {
        "TargetOriginId": "S3-placen-dpc-releases",
        "ViewerProtocolPolicy": "redirect-to-https",
        "AllowedMethods": {
            "Quantity": 2,
            "Items": ["GET", "HEAD"]
        },
        "ForwardedValues": {
            "QueryString": false,
            "Cookies": { "Forward": "none" }
        },
        "MinTTL": 0,
        "DefaultTTL": 86400,
        "MaxTTL": 31536000
    },
    "Origins": {
        "Quantity": 1,
        "Items": [
            {
                "Id": "S3-placen-dpc-releases",
                "DomainName": "placen-dpc-releases.s3.ap-northeast-2.amazonaws.com",
                "S3OriginConfig": {
                    "OriginAccessIdentity": ""
                }
            }
        ]
    },
    "Enabled": true,
    "DefaultRootObject": "",
    "PriceClass": "PriceClass_200"
}
CFJSON

# CloudFront 배포 생성
aws cloudfront create-distribution \
  --distribution-config file://cloudfront-config.json
```

**커스텀 도메인 사용 시:**

1. ACM(AWS Certificate Manager)에서 SSL 인증서 발급 (us-east-1 리전 필수)
2. CloudFront 배포에 CNAME 및 인증서 연결
3. DNS에 CNAME 레코드 추가

```
다운로드 URL: https://dpc.placen.com/apk/latest/app-release.apk
```

### 5.4.4 CORS 설정

일반적으로 Android 기기의 APK 다운로드에는 CORS가 필요하지 않습니다. 그러나 웹 관리 콘솔에서 S3에 직접 업로드하거나, 브라우저에서 다운로드 링크를 확인하는 경우 CORS 설정이 필요할 수 있습니다.

```json
[
    {
        "AllowedHeaders": ["*"],
        "AllowedMethods": ["GET", "HEAD"],
        "AllowedOrigins": [
            "https://admin.placen.com",
            "http://localhost:3000"
        ],
        "ExposeHeaders": [
            "Content-Length",
            "Content-Type",
            "ETag"
        ],
        "MaxAgeSeconds": 3600
    }
]
```

```bash
aws s3api put-bucket-cors \
  --bucket placen-dpc-releases \
  --cors-configuration file://cors-config.json
```

### 5.4.5 비용 예상

| 항목 | 요금 (서울 리전) | 비고 |
|------|------------------|------|
| S3 저장 | $0.025/GB/월 | APK 50MB 기준 약 $0.00125/월 |
| S3 GET 요청 | $0.0004/1,000건 | 기기 100대 프로비저닝 시 약 $0.00004 |
| S3 데이터 전송 (out) | $0.126/GB (첫 10TB) | APK 50MB x 100대 = 5GB -> 약 $0.63 |
| CloudFront 전송 | $0.120/GB (아시아) | S3 직접 전송보다 약간 저렴 |
| CloudFront 요청 | $0.0120/10,000건 | HTTPS 요청 |

**월 예상 비용 (기기 100대 관리 기준):** $1~2/월 이하

> **무료 티어:** AWS 신규 계정 12개월간 S3 5GB, CloudFront 1TB 전송 무료

---

## 5.5 Firebase Hosting

Firebase Hosting은 Google 인프라 기반의 정적 파일 호스팅으로, 설정이 간단하고 무료 티어가 넉넉합니다.

### 5.5.1 프로젝트 설정

```bash
# Firebase CLI 설치
npm install -g firebase-tools

# Firebase 로그인
firebase login

# 프로젝트 초기화 (기존 Firebase 프로젝트에 Hosting 추가)
firebase init hosting

# 또는 새 프로젝트 생성
firebase init hosting --project placen-dpc
```

### 5.5.2 디렉토리 구조

```
hosting/
├── firebase.json
├── .firebaserc
└── public/
    └── apk/
        ├── latest/
        │   └── app-release.apk
        └── v1.0.0/
            └── app-release.apk
```

### 5.5.3 `firebase.json` 설정

```json
{
  "hosting": {
    "public": "public",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "headers": [
      {
        "source": "**/*.apk",
        "headers": [
          {
            "key": "Content-Type",
            "value": "application/vnd.android.package-archive"
          },
          {
            "key": "Content-Disposition",
            "value": "attachment; filename=\"app-release.apk\""
          },
          {
            "key": "Cache-Control",
            "value": "public, max-age=3600"
          }
        ]
      }
    ],
    "rewrites": [],
    "cleanUrls": false,
    "trailingSlash": false
  }
}
```

### 5.5.4 `.firebaserc`

```json
{
  "projects": {
    "default": "placen-dpc"
  }
}
```

### 5.5.5 배포 명령

```bash
# APK 파일을 public 디렉토리에 복사
mkdir -p hosting/public/apk/latest
cp app/build/outputs/apk/release/app-release.apk hosting/public/apk/latest/

# 버전별 디렉토리에도 복사
mkdir -p hosting/public/apk/v1.0.0
cp app/build/outputs/apk/release/app-release.apk hosting/public/apk/v1.0.0/

# Firebase Hosting에 배포
cd hosting
firebase deploy --only hosting

# 또는 프리뷰 채널에 먼저 배포 (테스트용)
firebase hosting:channel:deploy preview
```

**다운로드 URL:**

```
https://placen-dpc.web.app/apk/latest/app-release.apk
```

커스텀 도메인을 연결한 경우:

```
https://dpc.placen.com/apk/latest/app-release.apk
```

### 5.5.6 무료 티어 제한 (Spark 플랜)

| 항목 | 무료 한도 | 비고 |
|------|-----------|------|
| 저장 공간 | 10GB | APK 50MB 기준 200개 버전 |
| 전송량 (월) | 360MB/일 | APK 50MB 기준 하루 약 7회 다운로드 |
| 커스텀 도메인 | 지원 | SSL 자동 |
| 배포 수 | 무제한 | - |

> **주의:** 무료 티어의 일일 전송량(360MB)은 대규모 프로비저닝에는 부족합니다. 하루에 7대 이상의 기기를 프로비저닝해야 하는 경우 Blaze(종량제) 플랜으로 업그레이드하거나 GitHub Releases/S3를 사용하세요.

---

## 5.6 QR 코드 JSON 페이로드

Android 기기가 공장 초기화 후 환영 화면에서 QR 코드를 스캔하면, JSON 페이로드를 파싱하여 DPC 앱을 다운로드하고 Device Owner로 설정합니다.

### 5.6.1 지원 필드 상세 문서화

#### 필수 필드

| 필드 | 값 형식 | 설명 |
|------|---------|------|
| `android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME` | `패키지명/완전한클래스명` | Device Admin Receiver의 ComponentName. 슬래시(`/`)로 패키지명과 클래스명을 구분합니다. |
| `android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION` | HTTPS URL | APK 다운로드 URL. 반드시 HTTPS여야 합니다. HTTP는 Android 9+에서 차단됩니다. |
| `android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM` | URL-safe Base64 | APK 서명 인증서의 SHA-256 해시를 URL-safe Base64(패딩 없음)로 인코딩한 값 |

**`PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME` 형식:**

```
{패키지명}/{완전한 클래스명}
```

완전한 형식 예시:
```
com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver
```

축약 형식 예시 (패키지명이 동일할 때 `.`으로 시작):
```
com.placen.androiddevicepolicy/.receiver.DPCReceiver
```

> **참고:** 두 형식 모두 동작합니다. 축약 형식(`패키지명/.클래스`)은 Android의 `ComponentName.unflattenFromString()`이 지원하는 표준 형식입니다. 본 문서에서는 축약 형식을 사용합니다.

#### WiFi 관련 필드

| 필드 | 타입 | 설명 | 필수 여부 |
|------|------|------|-----------|
| `android.app.extra.PROVISIONING_WIFI_SSID` | String | WiFi 네트워크 이름 (SSID) | WiFi 연결 시 필수 |
| `android.app.extra.PROVISIONING_WIFI_PASSWORD` | String | WiFi 비밀번호 | NONE이 아닌 경우 필수 |
| `android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE` | String | 보안 유형 | WiFi 연결 시 필수 |
| `android.app.extra.PROVISIONING_WIFI_HIDDEN` | boolean | 숨겨진 SSID 여부 | 선택 (기본값 false) |
| `android.app.extra.PROVISIONING_WIFI_PROXY_HOST` | String | 프록시 호스트 | 선택 |
| `android.app.extra.PROVISIONING_WIFI_PROXY_PORT` | int | 프록시 포트 | 선택 |
| `android.app.extra.PROVISIONING_WIFI_PROXY_BYPASS` | String | 프록시 바이패스 호스트 | 선택 |
| `android.app.extra.PROVISIONING_WIFI_PAC_URL` | String | PAC URL | 선택 |

**WiFi 보안 타입:**

| 값 | 설명 | 비밀번호 필요 |
|----|------|---------------|
| `"NONE"` | 개방형 네트워크 | 불필요 |
| `"WPA"` | WPA-PSK | 필요 |
| `"WEP"` | WEP (레거시, 비권장) | 필요 |
| `"EAP"` | 802.1x EAP (기업용) | 별도 EAP 설정 필요 |

> **참고:** Android의 QR 프로비저닝에서 보안 타입 값으로 `"WPA"`를 지정하면 WPA, WPA2, WPA3 모두를 포함하여 자동으로 적절한 프로토콜을 협상합니다. 별도로 `"WPA2"` 또는 `"WPA3"` 값을 지정할 필요가 없습니다.

#### 로케일/시간대 필드

| 필드 | 타입 | 설명 | 예시 |
|------|------|------|------|
| `android.app.extra.PROVISIONING_LOCALE` | String | 기기 로케일 (언어_국가) | `"ko_KR"` |
| `android.app.extra.PROVISIONING_TIME_ZONE` | String | 시간대 (IANA 형식) | `"Asia/Seoul"` |

#### 기기 설정 필드

| 필드 | 타입 | 설명 | 기본값 |
|------|------|------|--------|
| `android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED` | boolean | `true`로 설정하면 프로비저닝 시 시스템 앱을 비활성화하지 않습니다. `false`이면 필수 시스템 앱만 남기고 나머지를 숨깁니다. | `false` |
| `android.app.extra.PROVISIONING_SKIP_ENCRYPTION` | boolean | `true`로 설정하면 기기 암호화 단계를 건너뜁니다. Android 10+에서는 기본 암호화가 적용되므로 이 필드는 무시됩니다. | `false` |
| `android.app.extra.PROVISIONING_SKIP_USER_SETUP` | boolean | 사용자 설정 마법사 건너뛰기 (Android 10+) | `false` |

#### 커스텀 데이터 전달 (ADMIN_EXTRAS_BUNDLE)

| 필드 | 타입 | 설명 |
|------|------|------|
| `android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE` | Object (flat key-value) | DPC 앱의 `DeviceAdminReceiver.onProfileProvisioningComplete()`에 전달되는 커스텀 데이터 번들 |

이 필드를 통해 프로비저닝 시 DPC 앱에 초기 설정값을 전달할 수 있습니다:

- 서버 URL
- 기기 그룹 ID
- 초기 적용할 정책 이름
- 인증 토큰
- 환경 구분 (dev/staging/prod)

**ADMIN_EXTRAS_BUNDLE 예시:**

```json
"android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
    "server_url": "https://mdm-api.placen.com",
    "device_group": "warehouse-scanners",
    "initial_policy": "kiosk-mode",
    "enrollment_token": "abc123xyz",
    "environment": "production"
}
```

> **주의:** ADMIN_EXTRAS_BUNDLE의 값은 모두 **문자열(String)**이어야 합니다. 숫자나 boolean을 전달할 경우에도 문자열로 감싸야 합니다: `"enable_debug": "true"`, `"sync_interval": "15"`.

**DPC 앱에서 수신하는 코드 (Phase 2에서 구현):**

```kotlin
// DPCReceiver.kt 내부
override fun onProfileProvisioningComplete(context: Context, intent: Intent) {
    val extras = intent.getParcelableExtra<PersistableBundle>(
        DeviceAdminReceiver.EXTRA_PROVISIONING_ADMIN_EXTRAS_BUNDLE
    )
    val serverUrl = extras?.getString("server_url")
    val deviceGroup = extras?.getString("device_group")
    val initialPolicy = extras?.getString("initial_policy")
    // ... 초기 설정에 활용
}
```

### 5.6.2 WiFi 보안 타입별 완전한 JSON 예시

#### 예시 1: WPA/WPA2/WPA3 (가장 일반적)

```json
{
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
        "com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
        "https://github.com/placen/AndroidDevicePolicy/releases/download/v1.0.0/app-release.apk",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
        "obLD1OX2AQIDBAUGBwgJCg-MDQ4P_xA",
    "android.app.extra.PROVISIONING_WIFI_SSID": "Placen-Office",
    "android.app.extra.PROVISIONING_WIFI_PASSWORD": "SecureP@ssw0rd!",
    "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "WPA",
    "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
    "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
    "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true,
    "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true,
    "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
        "server_url": "https://mdm-api.placen.com",
        "device_group": "office-tablets",
        "environment": "production"
    }
}
```

#### 예시 2: 개방형 네트워크 (NONE)

```json
{
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
        "com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
        "https://placen-dpc-releases.s3.ap-northeast-2.amazonaws.com/apk/latest/app-release.apk",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
        "obLD1OX2AQIDBAUGBwgJCg-MDQ4P_xA",
    "android.app.extra.PROVISIONING_WIFI_SSID": "Public-Provisioning-Net",
    "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "NONE",
    "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
    "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
    "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true
}
```

#### 예시 3: 숨겨진 SSID

```json
{
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
        "com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
        "https://placen-dpc.web.app/apk/latest/app-release.apk",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
        "obLD1OX2AQIDBAUGBwgJCg-MDQ4P_xA",
    "android.app.extra.PROVISIONING_WIFI_SSID": "HiddenMDMNetwork",
    "android.app.extra.PROVISIONING_WIFI_PASSWORD": "HiddenNetPassword!",
    "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "WPA",
    "android.app.extra.PROVISIONING_WIFI_HIDDEN": true,
    "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
    "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
    "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true,
    "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true
}
```

#### 예시 4: EAP 기업 네트워크 (802.1x)

```json
{
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
        "com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
        "https://github.com/placen/AndroidDevicePolicy/releases/download/v1.0.0/app-release.apk",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
        "obLD1OX2AQIDBAUGBwgJCg-MDQ4P_xA",
    "android.app.extra.PROVISIONING_WIFI_SSID": "Corp-Secure",
    "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "EAP",
    "android.app.extra.PROVISIONING_WIFI_EAP_METHOD": "PEAP",
    "android.app.extra.PROVISIONING_WIFI_PHASE2_AUTH": "MSCHAPV2",
    "android.app.extra.PROVISIONING_WIFI_IDENTITY": "device@placen.com",
    "android.app.extra.PROVISIONING_WIFI_PASSWORD": "CorpPassword123",
    "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
    "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
    "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true
}
```

> **EAP 참고:** EAP 방식은 기기 제조사와 Android 버전에 따라 지원 여부가 다를 수 있습니다. 프로비저닝 시 EAP 네트워크 접속이 불안정한 경우, 임시 WPA 네트워크를 사용하여 프로비저닝한 뒤 DPC 앱 내에서 EAP 네트워크를 설정하는 방식을 권장합니다.

#### 예시 5: WiFi 없이 (모바일 데이터 사용)

WiFi 필드를 모두 제거하면 기기가 이미 연결된 모바일 데이터를 사용합니다:

```json
{
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
        "com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
        "https://github.com/placen/AndroidDevicePolicy/releases/download/v1.0.0/app-release.apk",
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
        "obLD1OX2AQIDBAUGBwgJCg-MDQ4P_xA",
    "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
    "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
    "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true,
    "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true,
    "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
        "server_url": "https://mdm-api.placen.com",
        "enrollment_token": "mobile-enroll-token-abc123"
    }
}
```

> **주의:** 모바일 데이터를 사용하는 경우 SIM 카드가 삽입되어 있어야 하며, 데이터 로밍 설정 등을 확인해야 합니다.

---

## 5.7 QR 코드 생성 방법

QR 코드에 담기는 데이터 크기에 따라 적절한 QR 버전과 에러 교정 레벨을 선택해야 합니다. 일반적으로 프로비저닝 JSON은 500~1500바이트 범위이므로 QR 버전 15~25, 에러 교정 레벨 M 또는 L을 사용합니다.

### 5.7.1 QR 코드 기본 지식

| QR 버전 | 모듈 수 | 최대 데이터 (바이트, Level L) | 최대 데이터 (바이트, Level M) |
|---------|---------|-------------------------------|-------------------------------|
| 10 | 57x57 | 652 | 513 |
| 15 | 77x77 | 1,292 | 1,007 |
| 20 | 97x97 | 2,061 | 1,600 |
| 25 | 117x117 | 2,956 | 2,303 |
| 40 (최대) | 177x177 | 4,296 | 3,391 |

| 에러 교정 레벨 | 복원 가능 비율 | 용도 |
|----------------|----------------|------|
| L (Low) | ~7% | 데이터 최대 용량 확보 |
| M (Medium) | ~15% | 일반적 사용 (권장) |
| Q (Quartile) | ~25% | 물리적 손상 가능 환경 |
| H (High) | ~30% | 로고 삽입, 열악한 환경 |

**권장 설정:**

- JSON 크기 < 500바이트: 에러 교정 **M**, 자동 버전
- JSON 크기 500~1500바이트: 에러 교정 **M** 또는 **L**, 자동 버전
- JSON 크기 > 1500바이트: 에러 교정 **L**, WiFi 비밀번호 등 불필요한 필드 제거 검토

### 5.7.2 Python 스크립트 (qrcode 라이브러리)

**`scripts/generate_qr.py`:**

```python
#!/usr/bin/env python3
"""
QR 코드 프로비저닝 JSON을 QR 이미지로 생성하는 스크립트.

사용법:
    # 기본 QR 생성
    python3 scripts/generate_qr.py

    # 커스텀 설정
    python3 scripts/generate_qr.py \
        --output qr-provisioning.png \
        --config qr-config.json \
        --size 800 \
        --error-correction M

    # JSON 파일에서 읽기
    python3 scripts/generate_qr.py --input provisioning-payload.json

의존성 설치:
    pip install qrcode[pil] Pillow
"""

import argparse
import json
import os
import sys

try:
    import qrcode
    from qrcode.constants import (
        ERROR_CORRECT_L,
        ERROR_CORRECT_M,
        ERROR_CORRECT_Q,
        ERROR_CORRECT_H,
    )
except ImportError:
    print("오류: qrcode 라이브러리가 필요합니다.")
    print("설치: pip install qrcode[pil] Pillow")
    sys.exit(1)


# ── 기본 프로비저닝 설정 ──
DEFAULT_CONFIG = {
    "package_name": "com.placen.androiddevicepolicy",
    "receiver_class": "com.placen.androiddevicepolicy.receiver.DPCReceiver",
    "apk_url": "https://github.com/placen/AndroidDevicePolicy/releases/download/v1.0.0/app-release.apk",
    "checksum": "YOUR_CHECKSUM_HERE",  # extract_checksum.py로 생성한 값
    "wifi_ssid": "Placen-Office",
    "wifi_password": "SecureP@ssw0rd!",
    "wifi_security": "WPA",
    "wifi_hidden": False,
    "locale": "ko_KR",
    "timezone": "Asia/Seoul",
    "leave_system_apps": True,
    "skip_encryption": True,
    "admin_extras": {
        "server_url": "https://mdm-api.placen.com",
        "device_group": "default",
        "environment": "production",
    },
}


def build_provisioning_json(config: dict) -> dict:
    """프로비저닝 설정에서 QR JSON 페이로드를 생성합니다."""

    component_name = f"{config['package_name']}/{config['receiver_class']}"

    payload = {
        "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME": component_name,
        "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION": config["apk_url"],
        "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM": config["checksum"],
    }

    # WiFi 설정 (선택)
    if config.get("wifi_ssid"):
        payload["android.app.extra.PROVISIONING_WIFI_SSID"] = config["wifi_ssid"]
        payload["android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE"] = config.get(
            "wifi_security", "WPA"
        )
        if config.get("wifi_password"):
            payload["android.app.extra.PROVISIONING_WIFI_PASSWORD"] = config["wifi_password"]
        if config.get("wifi_hidden"):
            payload["android.app.extra.PROVISIONING_WIFI_HIDDEN"] = True

    # 로케일/시간대 (선택)
    if config.get("locale"):
        payload["android.app.extra.PROVISIONING_LOCALE"] = config["locale"]
    if config.get("timezone"):
        payload["android.app.extra.PROVISIONING_TIME_ZONE"] = config["timezone"]

    # 시스템 앱/암호화 (선택)
    if config.get("leave_system_apps"):
        payload["android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED"] = True
    if config.get("skip_encryption"):
        payload["android.app.extra.PROVISIONING_SKIP_ENCRYPTION"] = True

    # 커스텀 데이터 (선택)
    if config.get("admin_extras"):
        payload["android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE"] = config["admin_extras"]

    return payload


def generate_qr_image(
    data: str,
    output_path: str,
    size: int = 600,
    error_correction: int = ERROR_CORRECT_M,
    border: int = 4,
):
    """QR 코드 이미지를 생성합니다."""

    qr = qrcode.QRCode(
        version=None,  # 데이터 크기에 따라 자동 결정
        error_correction=error_correction,
        box_size=10,
        border=border,
    )

    qr.add_data(data)
    qr.make(fit=True)

    # 실제 사용된 QR 버전 출력
    print(f"  QR 버전: {qr.version}")
    print(f"  모듈 수: {qr.modules_count}x{qr.modules_count}")

    img = qr.make_image(fill_color="black", back_color="white")

    # 지정된 크기로 리사이즈
    img = img.resize((size, size))
    img.save(output_path)

    return output_path


ERROR_LEVELS = {
    "L": ERROR_CORRECT_L,
    "M": ERROR_CORRECT_M,
    "Q": ERROR_CORRECT_Q,
    "H": ERROR_CORRECT_H,
}


def main():
    parser = argparse.ArgumentParser(description="DPC 프로비저닝 QR 코드 생성")
    parser.add_argument("--input", help="프로비저닝 JSON 파일 경로 (직접 지정)")
    parser.add_argument("--config", help="설정 파일 경로 (DEFAULT_CONFIG 형식)")
    parser.add_argument("--output", default="qr-provisioning.png", help="출력 이미지 경로")
    parser.add_argument("--size", type=int, default=600, help="QR 이미지 크기 (픽셀)")
    parser.add_argument(
        "--error-correction",
        choices=["L", "M", "Q", "H"],
        default="M",
        help="에러 교정 레벨",
    )
    parser.add_argument("--border", type=int, default=4, help="QR 코드 여백 (모듈 단위)")
    parser.add_argument("--print-json", action="store_true", help="JSON 페이로드 출력")

    args = parser.parse_args()

    # JSON 페이로드 준비
    if args.input:
        # 직접 JSON 파일 사용
        with open(args.input, "r", encoding="utf-8") as f:
            payload = json.load(f)
    elif args.config:
        # 설정 파일에서 빌드
        with open(args.config, "r", encoding="utf-8") as f:
            config = json.load(f)
        payload = build_provisioning_json(config)
    else:
        # 기본 설정 사용
        payload = build_provisioning_json(DEFAULT_CONFIG)

    # JSON 문자열로 변환 (공백 없이 최소화)
    json_str = json.dumps(payload, separators=(",", ":"), ensure_ascii=False)

    print(f"JSON 페이로드 크기: {len(json_str.encode('utf-8'))} 바이트")

    if args.print_json:
        print("\n=== JSON 페이로드 ===")
        print(json.dumps(payload, indent=2, ensure_ascii=False))
        print("====================\n")

    # QR 코드 생성
    error_level = ERROR_LEVELS[args.error_correction]
    print(f"에러 교정 레벨: {args.error_correction}")

    output_path = generate_qr_image(
        data=json_str,
        output_path=args.output,
        size=args.size,
        error_correction=error_level,
        border=args.border,
    )

    file_size = os.path.getsize(output_path)
    print(f"\nQR 이미지 생성 완료: {output_path}")
    print(f"파일 크기: {file_size:,} 바이트")
    print(f"이미지 크기: {args.size}x{args.size} 픽셀")


if __name__ == "__main__":
    main()
```

**사용 예시:**

```bash
# 의존성 설치
pip install qrcode[pil] Pillow

# 기본 설정으로 QR 생성
python3 scripts/generate_qr.py --print-json

# 커스텀 JSON 파일로 QR 생성
python3 scripts/generate_qr.py \
    --input provisioning-payload.json \
    --output qr-v1.0.0.png \
    --size 800 \
    --error-correction M

# 대용량 JSON의 경우 에러 교정 레벨 낮춤
python3 scripts/generate_qr.py \
    --input large-payload.json \
    --error-correction L
```

### 5.7.3 웹 도구 (bayton.org QR Generator)

별도 개발 없이 빠르게 QR 코드를 생성할 수 있는 웹 도구입니다.

**사용 방법:**

1. https://bayton.org/qr-generator-dpc/ 접속
2. 각 필드에 값 입력:
   - **Package name:** `com.placen.androiddevicepolicy`
   - **Admin receiver:** `com.placen.androiddevicepolicy.receiver.DPCReceiver`
   - **Download URL:** APK 다운로드 URL
   - **Checksum:** SHA-256 체크섬 (URL-safe Base64)
   - **WiFi SSID/Password/Security:** WiFi 정보
3. **Generate** 버튼 클릭
4. 생성된 QR 코드 이미지 다운로드

> **주의사항:**
> - bayton.org는 외부 서비스이므로 WiFi 비밀번호 등 민감 정보를 입력할 때 보안에 유의하세요.
> - `PROVISIONING_ADMIN_EXTRAS_BUNDLE` 필드는 이 도구에서 지원하지 않을 수 있습니다. 커스텀 데이터가 필요하면 Python/Node.js 스크립트를 사용하세요.
> - 생성된 QR 코드를 반드시 테스트 기기에서 검증한 후 배포하세요.

### 5.7.4 Node.js 스크립트

**`scripts/generate_qr.js`:**

```javascript
#!/usr/bin/env node
/**
 * DPC 프로비저닝 QR 코드 생성 (Node.js)
 *
 * 사용법:
 *   node scripts/generate_qr.js
 *   node scripts/generate_qr.js --input provisioning-payload.json --output qr.png
 *
 * 의존성 설치:
 *   npm install qrcode commander
 */

const QRCode = require("qrcode");
const fs = require("fs");
const path = require("path");

// ── 기본 프로비저닝 설정 ──
const DEFAULT_PAYLOAD = {
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
    "com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
    "https://github.com/placen/AndroidDevicePolicy/releases/download/v1.0.0/app-release.apk",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
    "YOUR_CHECKSUM_HERE",
  "android.app.extra.PROVISIONING_WIFI_SSID": "Placen-Office",
  "android.app.extra.PROVISIONING_WIFI_PASSWORD": "SecureP@ssw0rd!",
  "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "WPA",
  "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
  "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
  "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true,
  "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true,
  "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
    server_url: "https://mdm-api.placen.com",
    device_group: "default",
    environment: "production",
  },
};

async function generateQR(payload, outputPath, options = {}) {
  const jsonStr = JSON.stringify(payload);
  const byteLength = Buffer.byteLength(jsonStr, "utf-8");

  console.log(`JSON 페이로드 크기: ${byteLength} 바이트`);
  console.log(`에러 교정 레벨: ${options.errorCorrectionLevel || "M"}`);

  const qrOptions = {
    errorCorrectionLevel: options.errorCorrectionLevel || "M",
    type: "png",
    width: options.width || 600,
    margin: options.margin || 4,
    color: {
      dark: "#000000",
      light: "#FFFFFF",
    },
  };

  try {
    await QRCode.toFile(outputPath, jsonStr, qrOptions);
    const stats = fs.statSync(outputPath);
    console.log(`\nQR 이미지 생성 완료: ${outputPath}`);
    console.log(`파일 크기: ${stats.size.toLocaleString()} 바이트`);
    console.log(`이미지 크기: ${qrOptions.width}x${qrOptions.width} 픽셀`);
  } catch (err) {
    console.error("QR 코드 생성 실패:", err.message);
    process.exit(1);
  }
}

// ── CLI 처리 ──
async function main() {
  const args = process.argv.slice(2);

  let inputFile = null;
  let outputFile = "qr-provisioning.png";
  let errorLevel = "M";
  let width = 600;

  for (let i = 0; i < args.length; i++) {
    switch (args[i]) {
      case "--input":
        inputFile = args[++i];
        break;
      case "--output":
        outputFile = args[++i];
        break;
      case "--error-correction":
        errorLevel = args[++i];
        break;
      case "--width":
        width = parseInt(args[++i], 10);
        break;
      case "--print-json":
        console.log(JSON.stringify(DEFAULT_PAYLOAD, null, 2));
        return;
      case "--help":
        console.log(`사용법: node generate_qr.js [옵션]

옵션:
  --input <파일>              JSON 페이로드 파일 경로
  --output <파일>             출력 이미지 경로 (기본: qr-provisioning.png)
  --error-correction <L|M|Q|H>  에러 교정 레벨 (기본: M)
  --width <픽셀>              이미지 너비 (기본: 600)
  --print-json                기본 JSON 페이로드 출력`);
        return;
    }
  }

  let payload;
  if (inputFile) {
    const content = fs.readFileSync(inputFile, "utf-8");
    payload = JSON.parse(content);
  } else {
    payload = DEFAULT_PAYLOAD;
  }

  await generateQR(payload, outputFile, {
    errorCorrectionLevel: errorLevel,
    width: width,
  });
}

main().catch(console.error);
```

**사용 예시:**

```bash
# 의존성 설치
npm install qrcode

# 기본 설정으로 QR 생성
node scripts/generate_qr.js

# 커스텀 JSON으로 QR 생성
node scripts/generate_qr.js \
    --input provisioning-payload.json \
    --output qr-v1.0.0.png \
    --width 800

# 기본 JSON 출력
node scripts/generate_qr.js --print-json
```

---

## 5.8 CI/CD 파이프라인 전체 흐름

### 5.8.1 파이프라인 아키텍처

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  코드    │     │  빌드    │     │   서명    │     │  APK     │
│  push    │────>│  (Gradle) │────>│  (keystore│────>│  업로드   │
│  (tag)   │     │          │     │   서명)   │     │  (Release)│
└──────────┘     └──────────┘     └──────────┘     └─────┬────┘
                                                          │
                 ┌──────────┐     ┌──────────┐           │
                 │  QR 코드  │     │  체크섬   │           │
                 │  재생성   │<────│  계산    │<──────────┘
                 │  (선택)   │     │  (SHA-256)│
                 └──────────┘     └──────────┘
```

### 5.8.2 전체 GitHub Actions 워크플로우 (빌드 + 배포 + QR 생성)

**`.github/workflows/release-full.yml`:**

```yaml
name: Full Release Pipeline (Build + Deploy + QR)

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write

env:
  JAVA_VERSION: '21'

jobs:
  # ═══════════════════════════════════════════════════
  # Job 1: APK 빌드 및 서명
  # ═══════════════════════════════════════════════════
  build:
    runs-on: ubuntu-latest
    outputs:
      cert_checksum: ${{ steps.checksum.outputs.cert_checksum }}
      file_sha256: ${{ steps.checksum.outputs.file_sha256 }}
      version: ${{ steps.version.outputs.version }}
      apk_size: ${{ steps.checksum.outputs.apk_size }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: temurin

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Extract version
        id: version
        run: echo "version=${GITHUB_REF#refs/tags/}" >> $GITHUB_OUTPUT

      - name: Decode keystore
        run: echo "${{ secrets.RELEASE_KEYSTORE_BASE64 }}" | base64 --decode > app/release-keystore.p12

      - name: Build Release APK
        env:
          RELEASE_STORE_FILE: release-keystore.p12
          RELEASE_STORE_PASSWORD: ${{ secrets.RELEASE_STORE_PASSWORD }}
          RELEASE_KEY_ALIAS: ${{ secrets.RELEASE_KEY_ALIAS }}
          RELEASE_KEY_PASSWORD: ${{ secrets.RELEASE_KEY_PASSWORD }}
        run: ./gradlew :app:assembleRelease

      - name: Verify APK signature
        run: |
          BUILD_TOOLS=$(ls -d $ANDROID_HOME/build-tools/*/ | sort -V | tail -1)
          ${BUILD_TOOLS}apksigner verify --verbose app/build/outputs/apk/release/app-release.apk

      - name: Calculate checksums
        id: checksum
        run: |
          BUILD_TOOLS=$(ls -d $ANDROID_HOME/build-tools/*/ | sort -V | tail -1)

          CERT_CHECKSUM=$(${BUILD_TOOLS}apksigner verify --print-certs \
            app/build/outputs/apk/release/app-release.apk \
            | grep "SHA-256 digest" | head -1 | awk '{print $NF}' \
            | xxd -r -p | base64 | tr '+/' '-_' | tr -d '=')

          FILE_SHA256=$(sha256sum app/build/outputs/apk/release/app-release.apk | awk '{print $1}')
          APK_SIZE=$(stat -c%s app/build/outputs/apk/release/app-release.apk)
          APK_SIZE_MB=$(echo "scale=2; $APK_SIZE / 1048576" | bc)

          echo "cert_checksum=$CERT_CHECKSUM" >> $GITHUB_OUTPUT
          echo "file_sha256=$FILE_SHA256" >> $GITHUB_OUTPUT
          echo "apk_size=${APK_SIZE_MB}MB" >> $GITHUB_OUTPUT

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: release-apk
          path: app/build/outputs/apk/release/app-release.apk

      - name: Clean up keystore
        if: always()
        run: rm -f app/release-keystore.p12

  # ═══════════════════════════════════════════════════
  # Job 2: GitHub Release 생성
  # ═══════════════════════════════════════════════════
  release:
    needs: build
    runs-on: ubuntu-latest
    outputs:
      download_url: ${{ steps.urls.outputs.download_url }}

    steps:
      - name: Download APK artifact
        uses: actions/download-artifact@v4
        with:
          name: release-apk

      - name: Set download URL
        id: urls
        run: |
          echo "download_url=https://github.com/${{ github.repository }}/releases/download/${{ needs.build.outputs.version }}/app-release.apk" >> $GITHUB_OUTPUT

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ needs.build.outputs.version }}
          name: "${{ needs.build.outputs.version }} - Custom DPC"
          body: |
            ## Custom DPC ${{ needs.build.outputs.version }}

            ### 다운로드
            - **APK:** [app-release.apk](${{ steps.urls.outputs.download_url }})
            - **크기:** ${{ needs.build.outputs.apk_size }}

            ### 서명 검증 정보
            | 항목 | 값 |
            |------|---|
            | 인증서 SHA-256 (URL-safe Base64) | `${{ needs.build.outputs.cert_checksum }}` |
            | APK 파일 SHA-256 | `${{ needs.build.outputs.file_sha256 }}` |

            ### QR 프로비저닝
            ```json
            {
              "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM": "${{ needs.build.outputs.cert_checksum }}",
              "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION": "${{ steps.urls.outputs.download_url }}"
            }
            ```
          files: app-release.apk

  # ═══════════════════════════════════════════════════
  # Job 3: QR 코드 자동 생성 (선택)
  # ═══════════════════════════════════════════════════
  generate-qr:
    needs: [build, release]
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Install dependencies
        run: pip install qrcode[pil] Pillow

      - name: Generate provisioning JSON
        run: |
          cat > provisioning-payload.json << 'PAYLOAD_EOF'
          {
              "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME":
                  "com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver",
              "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
                  "${{ needs.release.outputs.download_url }}",
              "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM":
                  "${{ needs.build.outputs.cert_checksum }}",
              "android.app.extra.PROVISIONING_WIFI_SSID": "${{ secrets.PROVISIONING_WIFI_SSID }}",
              "android.app.extra.PROVISIONING_WIFI_PASSWORD": "${{ secrets.PROVISIONING_WIFI_PASSWORD }}",
              "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "WPA",
              "android.app.extra.PROVISIONING_LOCALE": "ko_KR",
              "android.app.extra.PROVISIONING_TIME_ZONE": "Asia/Seoul",
              "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true,
              "android.app.extra.PROVISIONING_SKIP_ENCRYPTION": true,
              "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
                  "server_url": "${{ secrets.MDM_SERVER_URL }}",
                  "device_group": "default",
                  "environment": "production"
              }
          }
          PAYLOAD_EOF

      - name: Generate QR code
        run: |
          python3 scripts/generate_qr.py \
            --input provisioning-payload.json \
            --output qr-${{ needs.build.outputs.version }}.png \
            --size 800 \
            --error-correction M \
            --print-json

      - name: Upload QR to Release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh release upload ${{ needs.build.outputs.version }} \
            qr-${{ needs.build.outputs.version }}.png \
            --clobber

      - name: Summary
        run: |
          echo "## Release Summary" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "| 항목 | 값 |" >> $GITHUB_STEP_SUMMARY
          echo "|------|---|" >> $GITHUB_STEP_SUMMARY
          echo "| 버전 | ${{ needs.build.outputs.version }} |" >> $GITHUB_STEP_SUMMARY
          echo "| APK 크기 | ${{ needs.build.outputs.apk_size }} |" >> $GITHUB_STEP_SUMMARY
          echo "| 체크섬 | \`${{ needs.build.outputs.cert_checksum }}\` |" >> $GITHUB_STEP_SUMMARY
          echo "| 다운로드 URL | ${{ needs.release.outputs.download_url }} |" >> $GITHUB_STEP_SUMMARY
```

### 5.8.3 GitHub Secrets 설정 요약

| Secret 이름 | 설명 | 필수 |
|-------------|------|------|
| `RELEASE_KEYSTORE_BASE64` | keystore 파일의 Base64 인코딩 | 필수 |
| `RELEASE_STORE_PASSWORD` | keystore 비밀번호 | 필수 |
| `RELEASE_KEY_ALIAS` | 키 별칭 | 필수 |
| `RELEASE_KEY_PASSWORD` | 키 비밀번호 | 필수 |
| `PROVISIONING_WIFI_SSID` | 프로비저닝용 WiFi SSID | QR 자동 생성 시 |
| `PROVISIONING_WIFI_PASSWORD` | 프로비저닝용 WiFi 비밀번호 | QR 자동 생성 시 |
| `MDM_SERVER_URL` | MDM 서버 URL | QR 자동 생성 시 |

### 5.8.4 릴리스 워크플로우 트리거

```bash
# 1. 코드 변경 커밋
git add -A
git commit -m "feat: add kiosk mode policy"

# 2. 버전 태그 생성
git tag -a v1.1.0 -m "Release v1.1.0 - Kiosk mode support"

# 3. 태그 push -> CI/CD 자동 실행
git push origin main --tags

# 4. GitHub Actions에서 자동으로:
#    - APK 빌드 + 서명
#    - GitHub Release 생성 + APK 첨부
#    - 체크섬 계산 + Release notes에 포함
#    - QR 코드 이미지 생성 + Release에 첨부
```

---

## 5.9 QR 코드 관리 전략

### 5.9.1 APK 재빌드 시 QR 갱신 필요 여부

QR 코드 갱신이 필요한지 판단하는 핵심 기준은 **서명 인증서의 변경 여부**입니다.

```
                       ┌─────────────────────────────┐
                       │  APK를 재빌드했는가?          │
                       └──────────────┬──────────────┘
                                      │
                              ┌───────▼───────┐
                              │  같은 keystore │
                              │  로 서명했는가? │
                              └───┬───────┬───┘
                                  │       │
                              YES │       │ NO
                                  │       │
                    ┌─────────────▼──┐  ┌─▼──────────────────┐
                    │  체크섬 동일    │  │  체크섬 변경됨       │
                    │  -> QR 유지 가능│  │  -> QR 반드시 갱신   │
                    └─────────────┬──┘  └─▼──────────────────┘
                                  │       │
                    ┌─────────────▼──┐    │
                    │  다운로드 URL이 │    │
                    │  변경되었는가?  │    │
                    └───┬───────┬───┘    │
                        │       │        │
                    YES │    NO │        │
                        │       │        │
          ┌─────────────▼──┐  ┌─▼──────┐ │
          │  QR 갱신 필요   │  │  QR    │ │
          │  (URL 변경)    │  │  유지   │ │
          └────────────────┘  └────────┘ │
```

**요약:**

| 변경 항목 | QR 갱신 필요 | 이유 |
|-----------|-------------|------|
| 코드 변경 (같은 키로 서명) | 고정 URL 사용 시 불필요 | 체크섬과 URL 모두 동일 |
| 코드 변경 (버전별 URL) | 필요 | 다운로드 URL이 변경됨 |
| 키스토어 변경 | 반드시 필요 | 체크섬이 변경됨 |
| WiFi 정보 변경 | 필요 | JSON 페이로드 변경 |
| 서버 URL 변경 | 필요 | ADMIN_EXTRAS_BUNDLE 변경 |

### 5.9.2 버전별 QR vs 고정 URL QR

#### 전략 A: 고정 URL QR (권장)

다운로드 URL을 `/apk/latest/app-release.apk`처럼 고정하고, 새 버전 출시 시 해당 경로에 최신 APK를 덮어씁니다.

```
QR 코드의 다운로드 URL:
https://github.com/placen/AndroidDevicePolicy/releases/latest/download/app-release.apk
```

> **GitHub Releases 참고:** `releases/latest/download/` 경로는 가장 최근 Release에 첨부된 파일을 자동으로 제공합니다. 매번 APK 파일 이름을 `app-release.apk`로 동일하게 유지하면 URL을 바꿀 필요가 없습니다.

**장점:**
- QR 코드를 한 번만 인쇄하면 계속 사용 가능
- 키스토어를 변경하지 않는 한 체크섬도 동일
- QR 관리 비용 최소화

**단점:**
- 특정 버전으로 롤백하기 어려움
- 잘못된 APK 업로드 시 모든 프로비저닝에 영향

#### 전략 B: 버전별 QR

각 릴리스마다 새 QR 코드를 생성합니다.

```
v1.0.0: https://github.com/placen/AndroidDevicePolicy/releases/download/v1.0.0/app-release.apk
v1.1.0: https://github.com/placen/AndroidDevicePolicy/releases/download/v1.1.0/app-release.apk
```

**장점:**
- 특정 버전에 대한 정밀 제어 가능
- 기기 그룹별 다른 버전 배포 가능
- 문제 발생 시 이전 QR로 즉시 롤백

**단점:**
- 매 릴리스마다 QR 갱신 및 배포 필요
- QR 코드를 물리적으로 인쇄한 경우 재인쇄 비용

#### 전략 C: 하이브리드 (권장 운영 방식)

- **개발/테스트:** 버전별 QR 사용
- **프로덕션:** 고정 URL QR 사용 + 관리 서버에서 최신 버전 자동 업데이트

```json
{
    "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION":
        "https://github.com/placen/AndroidDevicePolicy/releases/latest/download/app-release.apk",
    "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
        "server_url": "https://mdm-api.placen.com",
        "auto_update": "true"
    }
}
```

### 5.9.3 QR 코드 배포 가이드

| 배포 방법 | 적합한 상황 | 비고 |
|-----------|------------|------|
| 인쇄물 (스티커/포스터) | 사무실/창고 고정 위치 | 고정 URL QR 사용 권장 |
| 이메일/메신저 공유 | 원격 기기 설정 | 이미지 파일 전송 |
| 웹 관리 콘솔 표시 | IT 관리자가 화면에서 직접 스캔 | 동적 생성 가능 |
| PDF 매뉴얼 포함 | 기기 설정 가이드 문서 | 버전 명시 필수 |

---

## 5.10 호스팅 옵션 비교

| 항목 | GitHub Releases | AWS S3 + CloudFront | Firebase Hosting |
|------|-----------------|---------------------|------------------|
| 비용 | 무료 | 종량제 ($1~2/월) | 무료~종량제 |
| HTTPS | 기본 지원 | CloudFront 필요 | 기본 지원 |
| 커스텀 도메인 | 불가 | 가능 | 가능 |
| 접근 제어 | Private repo | IAM/Bucket Policy | Firebase Auth |
| CDN | GitHub CDN | CloudFront | Google CDN |
| 대역폭 | 제한 없음 (합리적 사용) | 무제한 (종량제) | 360MB/일 (무료) |
| CI/CD 통합 | GitHub Actions 네이티브 | AWS CLI/SDK | Firebase CLI |
| 적합한 규모 | 소~중규모 | 대규모/기업 | 소규모/프로토타입 |
| **권장 대상** | **대부분의 경우** | **기업/대규모 배포** | **Firebase 기반 프로젝트** |

**결론:** 대부분의 Custom DPC 프로젝트에서는 **GitHub Releases**가 가장 실용적입니다. 무료이고, CI/CD 통합이 자연스러우며, HTTPS를 기본 지원합니다. 기업 환경에서 커스텀 도메인이나 세밀한 접근 제어가 필요한 경우에만 AWS S3를 고려하세요.

---

## 5.11 트러블슈팅

### 일반적인 문제와 해결 방법

| 문제 | 원인 | 해결 |
|------|------|------|
| 프로비저닝 시 "서명 검증 실패" | 체크섬이 URL-safe Base64가 아님 | `+` -> `-`, `/` -> `_`, `=` 제거 확인 |
| "앱을 다운로드할 수 없음" | HTTPS가 아닌 HTTP URL 사용 | 다운로드 URL을 HTTPS로 변경 |
| "앱을 다운로드할 수 없음" (HTTPS인데) | URL이 리다이렉트되거나 접근 불가 | 브라우저에서 직접 접근 테스트, Content-Type 확인 |
| "기기 관리자 구성요소를 찾을 수 없음" | ComponentName 형식 오류 | `패키지명/전체클래스명` 형식 확인 (축약 불가) |
| QR 코드 스캔 안 됨 | QR 데이터가 너무 큼 | JSON 최소화, 불필요 필드 제거, 에러 교정 L로 변경 |
| QR 스캔은 되나 진행 안 됨 | JSON 구문 오류 | JSON 유효성 검증기로 확인 |
| WiFi 연결 실패 | 보안 타입 불일치 | `"WPA"` 값으로 WPA2/WPA3 모두 커버 가능 |
| "이 앱은 설치할 수 없음" | APK가 minSdk보다 낮은 기기 | 기기 Android 버전과 minSdk 확인 |
| GitHub Release 다운로드 느림 | 국가별 CDN 차이 | S3/CloudFront로 전환 또는 릴리스 미러 구성 |

### 디버깅용 ADB 명령

```bash
# 프로비저닝 로그 확인
adb logcat -s "ManagedProvisioning" "DevicePolicyManager" "DeviceOwner"

# DPC 앱 설치 상태 확인
adb shell pm list packages | grep placen

# Device Owner 상태 확인
adb shell dumpsys device_policy

# APK 수동 설치 테스트 (프로비저닝 전)
adb install app/build/outputs/apk/release/app-release.apk
```

---

## 5.12 완료 체크리스트

### APK 서명

- [ ] Release keystore 생성 (`release-keystore.p12`)
- [ ] `.gitignore`에 keystore 파일 추가
- [ ] `build.gradle.kts`에 `signingConfigs` 설정
- [ ] `local.properties`에 서명 정보 추가 (로컬 개발용)
- [ ] `./gradlew :app:assembleRelease` 빌드 성공
- [ ] `apksigner verify` 서명 검증 통과

### 체크섬

- [ ] SHA-256 체크섬 추출 (방법 A/B/C 중 선택)
- [ ] URL-safe Base64 형식 확인 (`+` -> `-`, `/` -> `_`, `=` 제거)
- [ ] `scripts/extract_checksum.sh` 또는 `scripts/extract_checksum.py` 작성

### 호스팅

- [ ] 호스팅 플랫폼 선택 (GitHub Releases / S3 / Firebase)
- [ ] APK 업로드 완료
- [ ] HTTPS 다운로드 URL 확인 (브라우저에서 직접 다운로드 테스트)

### QR 코드

- [ ] JSON 페이로드 작성 (모든 필수 필드 포함)
- [ ] JSON 유효성 검증 (`python3 -m json.tool < payload.json`)
- [ ] QR 코드 이미지 생성
- [ ] 테스트 기기에서 QR 스캔 -> 프로비저닝 성공 확인
- [ ] `scripts/generate_qr.py` 또는 `scripts/generate_qr.js` 작성

### CI/CD

- [ ] GitHub Secrets 설정 (keystore, 비밀번호 등)
- [ ] `.github/workflows/release.yml` 작성
- [ ] 태그 push -> 자동 빌드 + 릴리스 동작 확인
- [ ] Release notes에 체크섬 자동 포함 확인

### 최종 검증

- [ ] 공장 초기화한 실제 기기에서 QR 프로비저닝 전체 흐름 테스트
- [ ] Device Owner 등록 확인 (`adb shell dumpsys device_policy`)
- [ ] DPC 앱이 ADMIN_EXTRAS_BUNDLE 데이터를 정상 수신하는지 확인
- [ ] Keystore를 안전한 외부 저장소에 백업

---

> **이전:** [Phase 4: 사일런트 앱 설치](./phase-4-app-installer.md)
> **다음:** [Phase 6: 관리 서버 구축](./phase-6-management-server.md)
