# Phase 3: 앱 배포 (APK 설치)

> Managed Google Play를 통해 관리 대상 기기에 앱을 배포하고, AMAPI 정책으로 설치를 제어하는 방법

## 목차

1. [Managed Google Play 개요](#1-managed-google-play-개요)
2. [Google Play Console 비공개 앱 등록](#2-google-play-console-비공개-앱-등록)
3. [Custom App Publishing API](#3-custom-app-publishing-api)
4. [AMAPI 정책에서 앱 설치 설정](#4-amapi-정책에서-앱-설치-설정)
5. [앱 업데이트 전략](#5-앱-업데이트-전략)
6. [자체 호스팅 APK 우회 방법](#6-자체-호스팅-apk-우회-방법)
7. [Web App 배포](#7-web-app-배포)
8. [Phase 3 완료 체크리스트](#8-phase-3-완료-체크리스트)

---

## 1. Managed Google Play 개요

### 1.1 AMAPI에서 앱 배포가 작동하는 방식

AMAPI는 **직접적인 APK URL 설치를 지원하지 않는다.** 모든 앱은 반드시 Managed Google Play를 경유해야 한다.

```
┌─────────────────────────────────────────────────────────────────┐
│                        앱 배포 흐름                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [개발자]                                                        │
│     │                                                           │
│     ├── APK/AAB ──→ [Google Play Console] ──→ Managed Google Play│
│     │                  (비공개 앱 등록)                            │
│     │                                                           │
│     └── APK ──────→ [Custom App Publishing API] ──→ Managed     │
│                      (프로그래매틱 등록)          Google Play     │
│                                                                 │
│  [EMM 서버]                                                      │
│     │                                                           │
│     └── AMAPI 정책 ──→ applications: [{                          │
│                           packageName: "com.example.app",       │
│                           installType: "FORCE_INSTALLED"        │
│                         }]                                      │
│                           │                                     │
│                           ▼                                     │
│                    [Google AMAPI 서버]                            │
│                           │                                     │
│                           ▼ (FCM Push)                          │
│                    [Android Device Policy]                       │
│                           │                                     │
│                           ▼                                     │
│                    [Managed Google Play에서 앱 다운로드/설치]       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**핵심 원리:**
1. 앱을 먼저 Managed Google Play에 등록한다 (수동 또는 API).
2. EMM 서버에서 AMAPI 정책의 `applications` 필드에 패키지명과 설치 유형을 지정한다.
3. 정책이 기기에 전달되면, Android Device Policy가 Managed Google Play에서 해당 앱을 다운로드하여 설치한다.

### 1.2 앱 유형 비교

AMAPI에서 관리할 수 있는 앱은 세 가지 유형이다.

| 유형 | 설명 | 등록 방법 | 사용 사례 |
|---|---|---|---|
| **Public 앱** | Google Play에 공개된 일반 앱 | 별도 등록 불필요 | Chrome, Slack, Teams 등 |
| **Private 앱** | 특정 Enterprise에서만 보이는 비공개 앱 | Play Console 또는 Custom App Publishing API | 사내 전용 앱, 자체 개발 앱 |
| **Web 앱** | 웹사이트를 앱 형태로 래핑 | AMAPI `webApps.create()` | 사내 웹 포털, 대시보드 |

### 1.3 Public 앱 사용

이미 Google Play에 공개된 앱은 패키지명만 알면 바로 정책에 추가할 수 있다.

```
패키지명 확인 방법:
1. Google Play 스토어에서 앱 페이지 열기
2. URL에서 확인: https://play.google.com/store/apps/details?id=com.google.android.apps.chrome
   → 패키지명: com.android.chrome
```

**자주 사용하는 Public 앱 패키지명:**

| 앱 | 패키지명 |
|---|---|
| Google Chrome | `com.android.chrome` |
| Microsoft Teams | `com.microsoft.teams` |
| Slack | `com.Slack` |
| Google Maps | `com.google.android.apps.maps` |
| Gmail | `com.google.android.gm` |
| Google Drive | `com.google.android.apps.docs` |
| Files by Google | `com.google.android.apps.nbu.files` |

### 1.4 Private 앱 vs Public 앱 선택 기준

```
자체 개발한 APK인가?
  ├── Yes → Private 앱으로 등록
  │         ├── APK가 자주 변경되는가?
  │         │     ├── Yes → Custom App Publishing API 사용 (자동화)
  │         │     └── No  → Play Console에서 수동 등록
  │         └── 내부 배포만 필요한가?
  │               ├── Yes → Private 앱 (Enterprise 내에서만 노출)
  │               └── No  → Public 앱으로 게시 검토
  └── No  → Public 앱 (패키지명만 정책에 추가)
```

---

## 2. Google Play Console 비공개 앱 등록

### 2.1 사전 요구사항

#### 2.1.1 Google Play 개발자 계정

비공개 앱을 Play Console에서 직접 등록하려면 Google Play 개발자 계정이 필요하다.

| 항목 | 내용 |
|---|---|
| 등록 URL | https://play.google.com/console/signup |
| 등록비 | **$25 (일회성, 환불 불가)** |
| 필요 계정 | Google 계정 (Google Workspace 계정 권장) |
| 신원 확인 | 개인: 본인 확인, 조직: D-U-N-S 번호 또는 사업자 등록 |
| 처리 기간 | 개인: 2~3일, 조직: 5~14일 |

> **주의:** 조직 계정 인증에는 D-U-N-S 번호가 필요하다. 한국 법인이면 [Dun & Bradstreet](https://www.dnb.com/duns-number.html)에서 무료로 발급받을 수 있으나, 발급까지 최대 30일 소요될 수 있다. 미리 신청할 것.

#### 2.1.2 Managed Google Play 연동

Google Play Console 개발자 계정이 Enterprise의 Managed Google Play와 연동되어야 한다. Enterprise 생성 시 (Phase 1) 사용한 Google 계정으로 Play Console에 접근하면 자동으로 연동된다.

### 2.2 비공개 앱 등록 단계

#### Step 1: 앱 생성

```
1. Google Play Console (https://play.google.com/console) 접속
2. "앱 만들기" 클릭
3. 앱 세부정보 입력:
   - 앱 이름: "사내 업무 앱" (예시)
   - 기본 언어: 한국어
   - 앱 또는 게임: 앱
   - 무료 또는 유료: 무료
4. 선언사항:
   - 개발자 프로그램 정책 동의 ✓
   - 미국 수출법 준수 ✓
5. "앱 만들기" 클릭
```

#### Step 2: 앱 액세스 권한 설정

```
1. 좌측 메뉴 → 앱 콘텐츠 → 앱 액세스 권한
2. "모든 기능에 특별한 액세스 권한 없이 이용 가능" 또는
   "일부 또는 모든 기능이 제한됨" 선택
3. 제한된 기능인 경우 테스트 계정 정보 제공
4. 저장
```

#### Step 3: 콘텐츠 등급 설정

```
1. 좌측 메뉴 → 앱 콘텐츠 → 콘텐츠 등급
2. "설문지 시작" 클릭
3. 이메일 주소 입력
4. 카테고리 선택 (일반적으로 "유틸리티, 생산성, 커뮤니케이션 등")
5. 질문에 답변 (대부분 "아니요")
6. 등급 확인 및 저장
```

#### Step 4: 타겟 잠재고객 설정

```
1. 좌측 메뉴 → 앱 콘텐츠 → 타겟 잠재고객 및 콘텐츠
2. 타겟 연령대 선택: "18세 이상" (사내 앱이므로)
3. 저장
```

#### Step 5: 데이터 보안 섹션

```
1. 좌측 메뉴 → 앱 콘텐츠 → 데이터 보안
2. 앱이 수집하는 데이터 유형 선택
3. 데이터 처리 방식 명시
4. 검토 및 제출
```

#### Step 6: 비공개 배포 설정 (핵심)

이 단계가 핵심이다. 앱을 특정 조직에서만 볼 수 있도록 설정한다.

```
1. 좌측 메뉴 → 설정 → 고급 설정
2. "Managed Google Play" 탭 선택
3. "Managed Google Play 사용" 토글 활성화
4. 또는 좌측 메뉴 → 출시 → 프로덕션 → 국가/지역 → "Managed Google Play" 탭
5. 대상 조직의 Enterprise ID를 추가
```

> **핵심:** "Managed Google Play" 탭에서 앱을 비공개로 게시하면, 해당 Enterprise에 속한 기기에서만 앱이 보인다. 일반 Google Play 스토어에서는 검색되지 않는다.

### 2.3 APK/AAB 업로드

#### 2.3.1 APK vs AAB

| 항목 | APK | AAB (Android App Bundle) |
|---|---|---|
| 형식 | `.apk` | `.aab` |
| 크기 | 전체 리소스 포함 (큼) | 기기별 최적화 (작음) |
| Play Console 요구 | 2021년 8월 이후 신규 앱은 AAB 필수 | **권장** |
| 서명 | 개발자가 직접 서명 | Google Play가 서명 (App Signing) |
| 직접 설치 | 가능 (sideload) | 불가 (Play에서만 배포) |

> **권장:** 2021년 8월 이후 Google Play에 신규 앱을 등록하려면 **AAB 형식이 필수**이다. 기존 앱의 업데이트는 APK도 허용되나, 점차 AAB로 전환하는 것이 좋다.

#### 2.3.2 APK 서명

```bash
# 키스토어 생성 (최초 1회)
keytool -genkey -v -keystore my-release-key.jks \
    -keyalg RSA -keysize 2048 -validity 10000 \
    -alias my-key-alias \
    -storepass YOUR_STORE_PASSWORD \
    -keypass YOUR_KEY_PASSWORD \
    -dname "CN=Your Name, OU=Your Unit, O=Your Org, L=Seoul, ST=Seoul, C=KR"

# APK 서명 (zipalign + apksigner)
zipalign -v -p 4 app-unsigned.apk app-aligned.apk
apksigner sign --ks my-release-key.jks \
    --ks-key-alias my-key-alias \
    --out app-release.apk \
    app-aligned.apk

# 서명 확인
apksigner verify --verbose app-release.apk
```

#### 2.3.3 AAB 빌드 (Android Studio / Gradle)

```bash
# Gradle로 AAB 빌드
./gradlew bundleRelease

# 결과물: app/build/outputs/bundle/release/app-release.aab
```

`app/build.gradle.kts` 서명 설정:

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file("my-release-key.jks")
            storePassword = System.getenv("STORE_PASSWORD")
            keyAlias = "my-key-alias"
            keyPassword = System.getenv("KEY_PASSWORD")
        }
    }
    buildTypes {
        getByName("release") {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

#### 2.3.4 Play Console에 업로드

```
1. 좌측 메뉴 → 출시 → 테스트 → 내부 테스트
2. "새 버전 만들기" 클릭
3. App Signing:
   - "Google에서 앱 서명 키를 관리하고 보호하도록 합니다" 동의
   - (최초 업로드 시 자동으로 App Signing에 등록됨)
4. App Bundle 또는 APK 업로드:
   - AAB 파일 드래그 앤 드롭 또는 파일 선택
   - 업로드 완료 대기 (파일 크기에 따라 1~5분)
5. 버전 이름: "1.0.0" (또는 versionName 자동 입력)
6. 출시 노트 작성 (선택)
7. "검토" 클릭
8. "내부 테스트 트랙에 출시 시작" 클릭
```

### 2.4 내부 테스트 → 프로덕션 배포

앱 출시는 단계적으로 진행하는 것이 안전하다.

```
테스트 트랙 구조:

[내부 테스트] → [비공개 테스트] → [공개 테스트] → [프로덕션]
    │               │                │              │
    최대 100명    이메일 목록    누구나 참여    전체 배포
    즉시 반영      검토 없음      검토 필요     검토 필요
```

#### Step 1: 내부 테스트 (Internal Testing)

```
1. 출시 → 테스트 → 내부 테스트
2. "테스터" 탭 → 이메일 목록 생성
3. 테스트 참여 링크를 내부 테스터에게 공유
4. 최대 100명까지 즉시 배포 (Google 검토 없음)
```

**내부 테스트 장점:**
- Google 검토 없이 즉시 배포
- APK/AAB 업로드 후 수 분 내 설치 가능
- 앱이 비공개 상태로 유지됨

#### Step 2: 프로덕션 배포

```
1. 출시 → 프로덕션
2. "새 버전 만들기"
3. 내부 테스트 트랙에서 "버전 추가" → 기존 테스트 버전 선택
   (또는 새로운 AAB/APK 직접 업로드)
4. 출시 노트 작성
5. "검토" → "프로덕션에 출시 시작"
6. Google 검토 대기 (신규 앱: 최대 7일, 업데이트: 1~3일)
```

> **Managed Google Play 비공개 앱의 경우:** 검토가 상대적으로 빠르다. 비공개 앱은 공개 앱보다 검토 기준이 완화되어 있으며, 보통 몇 시간 내에 승인된다.

---

## 3. Custom App Publishing API

### 3.1 개요

Google Play Console에서 수동으로 앱을 등록하는 대신, **Custom App Publishing API**를 사용하면 프로그래매틱하게 비공개 앱을 등록할 수 있다.

| 항목 | Play Console 수동 등록 | Custom App Publishing API |
|---|---|---|
| 속도 | 느림 (UI 조작, 검토 대기) | 빠름 (API 호출, 10분 내 배포) |
| 자동화 | 불가능 | CI/CD 파이프라인 연동 가능 |
| APK/AAB | 둘 다 지원 | **APK만 지원** |
| 스토어 등록정보 | 상세 설정 가능 | 최소 정보만 (제목만) |
| 앱 업데이트 | Play Console에서 수동 | API로 자동 가능 |
| Google 검토 | 필요 (프로덕션) | **검토 없음** (비공개 앱이므로) |
| 요구 계정 | Play Console 개발자 계정 ($25) | **개발자 계정 불필요** (Enterprise 계정으로 등록) |

> **핵심 장점:** Custom App Publishing API로 등록한 앱은 **Google 검토 없이** 즉시 Managed Google Play에 게시된다. 또한 **Play Console 개발자 계정 ($25) 없이도** Enterprise 계정만으로 비공개 앱을 등록할 수 있다.

### 3.2 API 활성화

```
1. Google Cloud Console → APIs & Services → Library
2. "Google Play Custom App Publishing API" 검색
3. "ENABLE" 클릭
```

### 3.3 필요한 Python 패키지 설치

```bash
pip install google-api-python-client google-auth google-auth-httplib2
```

### 3.4 Python 코드: APK 업로드 → 비공개 앱 자동 등록

```python
"""
Custom App Publishing API를 사용하여 비공개 앱을 Managed Google Play에 등록하는 스크립트.

사전 요구사항:
  - GCP에서 Custom App Publishing API 활성화
  - 서비스 계정에 적절한 권한 부여
  - AMAPI Enterprise가 이미 생성되어 있어야 함
"""

import os
import json
from google.oauth2 import service_account
from googleapiclient.discovery import build
from googleapiclient.http import MediaFileUpload


# ============================================================
# 설정
# ============================================================

SERVICE_ACCOUNT_KEY_PATH = os.getenv(
    'SERVICE_ACCOUNT_KEY_PATH',
    'service-account-key.json'
)
ENTERPRISE_ID = os.getenv('ENTERPRISE_ID')  # enterprises/LC0xxxxx 에서 LC0xxxxx 부분

# Custom App Publishing API에 필요한 스코프
SCOPES = ['https://www.googleapis.com/auth/androidpublisher']


# ============================================================
# 인증
# ============================================================

def get_custom_app_service():
    """Custom App Publishing API 클라이언트를 생성한다."""
    credentials = service_account.Credentials.from_service_account_file(
        SERVICE_ACCOUNT_KEY_PATH,
        scopes=SCOPES
    )
    service = build('playcustomapp', 'v1', credentials=credentials)
    return service


# ============================================================
# 비공개 앱 등록 (최초)
# ============================================================

def create_private_app(apk_path: str, app_title: str, language_code: str = 'ko-KR') -> dict:
    """
    새로운 비공개 앱을 Managed Google Play에 등록한다.

    Args:
        apk_path: 업로드할 APK 파일 경로
        app_title: 앱 제목 (Managed Google Play에 표시됨)
        language_code: 기본 언어 코드

    Returns:
        생성된 앱 정보 (packageName 포함)

    주의:
        - APK만 지원 (AAB 불가)
        - APK의 packageName이 이미 등록된 경우 실패
        - 등록 후 약 10분 내에 Managed Google Play에서 사용 가능
    """
    service = get_custom_app_service()

    # 앱 메타데이터
    app_body = {
        'title': app_title,
        'languageCode': language_code,
    }

    # APK 파일 미디어
    media = MediaFileUpload(
        apk_path,
        mimetype='application/vnd.android.package-archive',
        resumable=True
    )

    # API 호출: 비공개 앱 생성
    request = service.accounts().customApps().create(
        account=ENTERPRISE_ID,
        body=app_body,
        media_body=media
    )

    result = request.execute()

    print(f"비공개 앱 등록 완료!")
    print(f"  패키지명: {result.get('packageName', 'N/A')}")
    print(f"  앱 제목: {app_title}")
    print(f"  상태: Managed Google Play에 약 10분 내 반영")

    return result


# ============================================================
# 사용 예시
# ============================================================

if __name__ == '__main__':
    import argparse

    parser = argparse.ArgumentParser(description='비공개 앱을 Managed Google Play에 등록')
    parser.add_argument('--apk', required=True, help='APK 파일 경로')
    parser.add_argument('--title', required=True, help='앱 제목')
    parser.add_argument('--lang', default='ko-KR', help='기본 언어 코드 (기본: ko-KR)')
    args = parser.parse_args()

    if not ENTERPRISE_ID:
        print("오류: ENTERPRISE_ID 환경변수를 설정하세요.")
        print("  export ENTERPRISE_ID='LC0xxxxx'")
        exit(1)

    if not os.path.exists(args.apk):
        print(f"오류: APK 파일을 찾을 수 없습니다: {args.apk}")
        exit(1)

    result = create_private_app(
        apk_path=args.apk,
        app_title=args.title,
        language_code=args.lang
    )

    print(f"\n다음 단계:")
    print(f"  1. 약 10분 대기 후 Managed Google Play에서 확인")
    print(f"  2. AMAPI 정책에 패키지명 추가: {result.get('packageName')}")
    print(f"  3. 정책 적용 후 기기에서 앱 설치 확인")
```

### 3.5 CLI 실행 예시

```bash
# 환경변수 설정
export ENTERPRISE_ID='LC04abcde'
export SERVICE_ACCOUNT_KEY_PATH='service-account-key.json'

# 비공개 앱 등록
python publish_private_app.py \
    --apk ./app-release.apk \
    --title "사내 업무 앱"

# 출력 예시:
# 비공개 앱 등록 완료!
#   패키지명: com.example.internal.app
#   앱 제목: 사내 업무 앱
#   상태: Managed Google Play에 약 10분 내 반영
```

### 3.6 CI/CD 파이프라인 연동 예시 (GitHub Actions)

```yaml
# .github/workflows/deploy-private-app.yml
name: Deploy Private App to Managed Google Play

on:
  push:
    tags:
      - 'v*'  # v1.0.0 형식의 태그 푸시 시 실행

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Build APK
        run: ./gradlew assembleRelease

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: pip install google-api-python-client google-auth

      - name: Publish to Managed Google Play
        env:
          SERVICE_ACCOUNT_KEY_JSON: ${{ secrets.SERVICE_ACCOUNT_KEY_JSON }}
          ENTERPRISE_ID: ${{ secrets.ENTERPRISE_ID }}
        run: |
          echo "$SERVICE_ACCOUNT_KEY_JSON" > /tmp/sa-key.json
          export SERVICE_ACCOUNT_KEY_PATH=/tmp/sa-key.json
          python scripts/publish_private_app.py \
            --apk app/build/outputs/apk/release/app-release.apk \
            --title "사내 업무 앱"
```

### 3.7 장단점 정리

**장점:**
- Play Console 개발자 계정 ($25) 불필요
- Google 검토 없이 즉시 배포 (약 10분)
- CI/CD 자동화 가능
- 프로그래매틱 APK 업데이트 가능

**단점:**
- **APK만 지원** (AAB 불가)
- 앱 메타데이터가 제한적 (제목, 언어만 설정 가능)
- 스크린샷, 설명 등 스토어 등록정보 설정 불가
- 등록 후 앱 업데이트는 Google Play Android Developer API를 사용해야 함
- 내부 테스트 트랙 개념 없음 (즉시 전체 배포)

---

## 4. AMAPI 정책에서 앱 설치 설정

### 4.1 `applications` 필드 개요

AMAPI 정책의 `applications` 필드는 기기에 설치할 앱 목록과 각 앱의 설치 방식을 정의한다.

```json
{
  "applications": [
    {
      "packageName": "com.example.app",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT",
      "managedConfiguration": { ... },
      "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY",
      "disabled": false,
      "minimumVersionCode": 100
    }
  ]
}
```

### 4.2 `installType` 옵션 상세

| installType | 동작 | 사용자 제거 가능 | 사용 사례 |
|---|---|---|---|
| `FORCE_INSTALLED` | 자동 설치, 사용자가 제거 불가 | **불가** | 사내 필수 앱, MDM 에이전트, 보안 앱 |
| `PREINSTALLED` | 자동 설치, 사용자가 제거 가능 | **가능** | 권장 앱, 생산성 도구 |
| `BLOCKED` | 설치 차단 (이미 설치된 경우 제거) | N/A | 금지된 앱 (게임, SNS 등) |
| `AVAILABLE` | Managed Google Play에서 사용자가 직접 설치 | **가능** | 선택적 앱 |
| `REQUIRED_FOR_SETUP` | 기기 설정 중 필수 설치, 완료 전까지 셋업 진행 안 됨 | **불가** | 초기 설정 필수 앱 |
| `KIOSK` | 키오스크 모드 전용 앱 (단독 실행) | **불가** | 키오스크 전용 |

#### 4.2.1 `FORCE_INSTALLED` 상세

가장 많이 사용하는 옵션. 기기에 앱이 자동으로 설치되고, 사용자가 제거할 수 없다.

```json
{
  "packageName": "com.example.internal.app",
  "installType": "FORCE_INSTALLED"
}
```

**동작:**
- 정책 적용 시 Managed Google Play에서 자동 다운로드/설치
- 사용자가 설정 > 앱에서 "제거" 버튼이 비활성화됨
- 앱이 삭제되면 자동으로 재설치됨
- 네트워크 연결 시 자동 업데이트

#### 4.2.2 `PREINSTALLED` 상세

사용자에게 앱을 제공하되, 제거 권한을 허용한다.

```json
{
  "packageName": "com.Slack",
  "installType": "PREINSTALLED"
}
```

**동작:**
- 정책 적용 시 자동 설치
- 사용자가 원하면 제거 가능
- 제거 후 Managed Google Play에서 다시 설치 가능
- 정책 재적용 시 다시 설치되지 않음 (사용자가 제거한 것을 존중)

#### 4.2.3 `BLOCKED` 상세

특정 앱의 설치를 차단한다. 이미 설치된 경우 제거된다.

```json
{
  "packageName": "com.facebook.katana",
  "installType": "BLOCKED"
}
```

**동작:**
- Managed Google Play에서 해당 앱이 숨겨짐
- 이미 설치된 경우 자동 제거
- 사이드로딩으로도 설치 불가 (정책에 의해 차단)

#### 4.2.4 `AVAILABLE` 상세

Managed Google Play 스토어에 앱을 노출하되, 설치는 사용자 선택에 맡긴다.

```json
{
  "packageName": "com.google.android.apps.maps",
  "installType": "AVAILABLE"
}
```

**동작:**
- Managed Google Play 스토어에서 앱이 보임
- 사용자가 직접 "설치" 버튼을 눌러야 설치됨
- 설치 후 제거 가능

#### 4.2.5 `REQUIRED_FOR_SETUP` 상세

기기 초기 설정(프로비저닝) 중에 반드시 설치되어야 하는 앱.

```json
{
  "packageName": "com.example.setup.wizard",
  "installType": "REQUIRED_FOR_SETUP"
}
```

**동작:**
- 프로비저닝 과정에서 앱이 다운로드/설치될 때까지 셋업이 진행되지 않음
- 설치 완료 후 FORCE_INSTALLED와 동일하게 동작 (제거 불가)
- 대용량 앱의 경우 프로비저닝 시간이 길어질 수 있으므로 주의

### 4.3 `defaultPermissionPolicy` (런타임 권한 정책)

앱이 요청하는 런타임 권한 (카메라, 위치, 저장소 등)에 대한 기본 응답을 설정한다.

#### 4.3.1 정책 수준 vs 앱 수준

`defaultPermissionPolicy`는 두 곳에서 설정 가능하다:

```json
{
  "name": "enterprises/LC0xxxxx/policies/my-policy",

  "defaultPermissionPolicy": "PROMPT",

  "applications": [
    {
      "packageName": "com.example.camera.app",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT"
    }
  ]
}
```

- **정책 수준** (`policy.defaultPermissionPolicy`): 모든 앱에 대한 기본값
- **앱 수준** (`application.defaultPermissionPolicy`): 특정 앱에 대한 개별 설정 (정책 수준 오버라이드)

#### 4.3.2 옵션별 동작

| 값 | 동작 | 사용 사례 |
|---|---|---|
| `PROMPT` | 사용자에게 팝업으로 허용/거부 묻기 (일반 동작) | 기본값, 사용자 선택권 부여 |
| `GRANT` | 자동으로 모든 권한 허용 (사용자 확인 없음) | 사내 앱, 키오스크 모드 |
| `DENY` | 자동으로 모든 권한 거부 (사용자 확인 없음) | 보안이 중요한 환경 |

> **권장:** 정책 수준은 `PROMPT`로 설정하고, 사내 앱처럼 신뢰할 수 있는 앱에만 개별적으로 `GRANT`를 설정하는 것이 안전하다.

#### 4.3.3 세부 권한 제어 (`permissionGrants`)

특정 권한만 선택적으로 허용/거부할 수 있다.

```json
{
  "packageName": "com.example.app",
  "installType": "FORCE_INSTALLED",
  "defaultPermissionPolicy": "PROMPT",
  "permissionGrants": [
    {
      "permission": "android.permission.CAMERA",
      "policy": "GRANT"
    },
    {
      "permission": "android.permission.ACCESS_FINE_LOCATION",
      "policy": "DENY"
    },
    {
      "permission": "android.permission.READ_CONTACTS",
      "policy": "PROMPT"
    }
  ]
}
```

### 4.4 `managedConfiguration` (앱 관리 설정)

Managed Configuration은 앱에 서버 측에서 설정값을 전달하는 메커니즘이다. 앱이 `RestrictionsManager`를 통해 이 값을 읽을 수 있다.

#### 4.4.1 사용 사례

- 앱의 서버 URL 설정
- 기능 플래그 (On/Off)
- 사용자별 설정값
- 라이센스 키 전달

#### 4.4.2 AMAPI 정책에서 설정

```json
{
  "packageName": "com.example.internal.app",
  "installType": "FORCE_INSTALLED",
  "defaultPermissionPolicy": "GRANT",
  "managedConfiguration": {
    "server_url": "https://api.company.com",
    "enable_debug_mode": false,
    "max_sync_interval_minutes": 30,
    "api_key": "your-api-key-here",
    "allowed_features": "feature_a,feature_b,feature_c"
  }
}
```

#### 4.4.3 앱에서 Managed Configuration 읽기 (Android 코드)

```kotlin
// Android 앱 코드 (Kotlin)
import android.content.RestrictionsManager
import android.content.Context

class ManagedConfigReader(private val context: Context) {

    fun readConfig(): Map<String, Any?> {
        val restrictionsManager =
            context.getSystemService(Context.RESTRICTIONS_SERVICE) as RestrictionsManager
        val restrictions = restrictionsManager.applicationRestrictions

        val config = mapOf(
            "server_url" to restrictions.getString("server_url"),
            "enable_debug_mode" to restrictions.getBoolean("enable_debug_mode", false),
            "max_sync_interval" to restrictions.getInt("max_sync_interval_minutes", 60),
            "api_key" to restrictions.getString("api_key"),
            "allowed_features" to restrictions.getString("allowed_features")
        )

        return config
    }

    /**
     * Managed Configuration 변경 리스너 등록.
     * EMM 서버에서 정책이 변경되면 앱에서 실시간으로 감지할 수 있다.
     */
    fun registerConfigChangeListener(onChange: () -> Unit) {
        val filter = android.content.IntentFilter(
            android.content.Intent.ACTION_APPLICATION_RESTRICTIONS_CHANGED
        )
        context.registerReceiver(
            object : android.content.BroadcastReceiver() {
                override fun onReceive(ctx: Context?, intent: android.content.Intent?) {
                    onChange()
                }
            },
            filter
        )
    }
}
```

#### 4.4.4 앱의 `managed_configurations.xml` (앱 측 스키마 정의)

앱에서 지원하는 Managed Configuration 키를 선언한다. 이 파일은 앱의 `res/xml/` 디렉토리에 위치한다.

```xml
<!-- res/xml/managed_configurations.xml -->
<?xml version="1.0" encoding="utf-8"?>
<restrictions xmlns:android="http://schemas.android.com/apk/res/android">

    <restriction
        android:key="server_url"
        android:title="서버 URL"
        android:description="앱이 연결할 백엔드 서버 URL"
        android:restrictionType="string"
        android:defaultValue="https://api.company.com" />

    <restriction
        android:key="enable_debug_mode"
        android:title="디버그 모드"
        android:description="디버그 로깅 활성화"
        android:restrictionType="bool"
        android:defaultValue="false" />

    <restriction
        android:key="max_sync_interval_minutes"
        android:title="동기화 간격 (분)"
        android:description="서버와 동기화하는 최소 간격"
        android:restrictionType="integer"
        android:defaultValue="60" />

    <restriction
        android:key="api_key"
        android:title="API 키"
        android:description="인증용 API 키"
        android:restrictionType="string" />

    <restriction
        android:key="allowed_features"
        android:title="허용 기능"
        android:description="쉼표로 구분된 허용 기능 목록"
        android:restrictionType="string"
        android:defaultValue="feature_a,feature_b" />

</restrictions>
```

`AndroidManifest.xml`에 등록:

```xml
<application ...>
    <meta-data
        android:name="android.content.APP_RESTRICTIONS"
        android:resource="@xml/managed_configurations" />
</application>
```

### 4.5 완전한 정책 JSON 예시

실제 운영 환경에서 사용할 수 있는 종합적인 정책 예시이다.

```json
{
  "name": "enterprises/LC0xxxxx/policies/production-policy",

  "defaultPermissionPolicy": "PROMPT",

  "applications": [
    {
      "packageName": "com.example.internal.app",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT",
      "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY",
      "managedConfiguration": {
        "server_url": "https://api.company.com",
        "enable_debug_mode": false,
        "max_sync_interval_minutes": 30
      },
      "minimumVersionCode": 100
    },

    {
      "packageName": "com.example.setup.agent",
      "installType": "REQUIRED_FOR_SETUP",
      "defaultPermissionPolicy": "GRANT"
    },

    {
      "packageName": "com.android.chrome",
      "installType": "FORCE_INSTALLED",
      "managedConfiguration": {
        "URLBlocklist": ["*gambling*", "*social-media*"],
        "HomepageLocation": "https://intranet.company.com"
      }
    },

    {
      "packageName": "com.Slack",
      "installType": "PREINSTALLED",
      "defaultPermissionPolicy": "PROMPT"
    },

    {
      "packageName": "com.google.android.apps.maps",
      "installType": "AVAILABLE"
    },

    {
      "packageName": "com.facebook.katana",
      "installType": "BLOCKED"
    },
    {
      "packageName": "com.instagram.android",
      "installType": "BLOCKED"
    },
    {
      "packageName": "com.zhiliaoapp.musically",
      "installType": "BLOCKED"
    }
  ],

  "playStoreMode": "WHITELIST",

  "appAutoUpdatePolicy": "ALWAYS",

  "systemUpdate": {
    "type": "WINDOWED",
    "startMinutes": 120,
    "endMinutes": 300
  }
}
```

### 4.6 Python 코드: 정책에 앱 추가/제거/차단

```python
"""
AMAPI 정책에 앱을 추가하는 유틸리티 함수들.
Phase 2에서 구축한 EMM 서버의 policy_service.py에 통합한다.
"""

import os
from google.oauth2 import service_account
from googleapiclient.discovery import build


# ============================================================
# 설정
# ============================================================

SERVICE_ACCOUNT_KEY_PATH = os.getenv('SERVICE_ACCOUNT_KEY_PATH', 'service-account-key.json')
ENTERPRISE_NAME = os.getenv('ENTERPRISE_NAME')  # enterprises/LC0xxxxx

SCOPES = ['https://www.googleapis.com/auth/androidmanagement']


def get_amapi_client():
    """AMAPI 클라이언트를 생성한다."""
    credentials = service_account.Credentials.from_service_account_file(
        SERVICE_ACCOUNT_KEY_PATH,
        scopes=SCOPES
    )
    return build('androidmanagement', 'v1', credentials=credentials)


# ============================================================
# 정책에 앱 추가/수정
# ============================================================

def add_app_to_policy(
    policy_name: str,
    package_name: str,
    install_type: str = 'FORCE_INSTALLED',
    permission_policy: str = None,
    managed_config: dict = None,
    auto_update_mode: str = None,
    minimum_version_code: int = None
) -> dict:
    """
    기존 정책에 앱을 추가한다.

    Args:
        policy_name: 정책 리소스 이름 (예: enterprises/LC0xxxxx/policies/my-policy)
        package_name: 앱 패키지명 (예: com.example.app)
        install_type: 설치 유형 (FORCE_INSTALLED, PREINSTALLED, BLOCKED, AVAILABLE, REQUIRED_FOR_SETUP)
        permission_policy: 권한 정책 (PROMPT, GRANT, DENY)
        managed_config: Managed Configuration 딕셔너리
        auto_update_mode: 자동 업데이트 모드
        minimum_version_code: 최소 버전 코드

    Returns:
        업데이트된 정책 전체
    """
    client = get_amapi_client()

    # 1. 기존 정책 조회
    policy = client.enterprises().policies().get(
        name=policy_name
    ).execute()

    # 2. applications 배열에서 해당 패키지 찾기 (이미 있으면 업데이트, 없으면 추가)
    applications = policy.get('applications', [])
    app_entry = None
    for app in applications:
        if app.get('packageName') == package_name:
            app_entry = app
            break

    if app_entry is None:
        app_entry = {'packageName': package_name}
        applications.append(app_entry)

    # 3. 앱 설정 업데이트
    app_entry['installType'] = install_type

    if permission_policy:
        app_entry['defaultPermissionPolicy'] = permission_policy

    if managed_config is not None:
        app_entry['managedConfiguration'] = managed_config

    if auto_update_mode:
        app_entry['autoUpdateMode'] = auto_update_mode

    if minimum_version_code is not None:
        app_entry['minimumVersionCode'] = minimum_version_code

    # 4. 정책 업데이트
    policy['applications'] = applications
    updated_policy = client.enterprises().policies().patch(
        name=policy_name,
        body=policy
    ).execute()

    print(f"정책 업데이트 완료: {policy_name}")
    print(f"  앱 추가/수정: {package_name} ({install_type})")

    return updated_policy


def remove_app_from_policy(policy_name: str, package_name: str) -> dict:
    """
    정책에서 앱을 제거한다.

    Args:
        policy_name: 정책 리소스 이름
        package_name: 제거할 앱 패키지명

    Returns:
        업데이트된 정책 전체
    """
    client = get_amapi_client()

    policy = client.enterprises().policies().get(
        name=policy_name
    ).execute()

    applications = policy.get('applications', [])
    policy['applications'] = [
        app for app in applications
        if app.get('packageName') != package_name
    ]

    updated_policy = client.enterprises().policies().patch(
        name=policy_name,
        body=policy
    ).execute()

    print(f"정책에서 앱 제거 완료: {package_name}")

    return updated_policy


def block_apps(policy_name: str, package_names: list) -> dict:
    """
    여러 앱을 한 번에 차단한다.

    Args:
        policy_name: 정책 리소스 이름
        package_names: 차단할 앱 패키지명 리스트

    Returns:
        업데이트된 정책 전체
    """
    client = get_amapi_client()

    policy = client.enterprises().policies().get(
        name=policy_name
    ).execute()

    applications = policy.get('applications', [])
    existing_packages = {app.get('packageName') for app in applications}

    for pkg in package_names:
        if pkg in existing_packages:
            # 기존 항목의 installType을 BLOCKED로 변경
            for app in applications:
                if app.get('packageName') == pkg:
                    app['installType'] = 'BLOCKED'
                    break
        else:
            # 새 항목 추가
            applications.append({
                'packageName': pkg,
                'installType': 'BLOCKED'
            })

    policy['applications'] = applications
    updated_policy = client.enterprises().policies().patch(
        name=policy_name,
        body=policy
    ).execute()

    print(f"앱 차단 완료: {', '.join(package_names)}")

    return updated_policy


# ============================================================
# 사용 예시
# ============================================================

if __name__ == '__main__':
    POLICY_NAME = f"{ENTERPRISE_NAME}/policies/default-policy"

    # 1. 사내 앱 강제 설치
    add_app_to_policy(
        policy_name=POLICY_NAME,
        package_name='com.example.internal.app',
        install_type='FORCE_INSTALLED',
        permission_policy='GRANT',
        managed_config={
            'server_url': 'https://api.company.com',
            'enable_debug_mode': False
        },
        auto_update_mode='AUTO_UPDATE_HIGH_PRIORITY',
        minimum_version_code=100
    )

    # 2. Chrome 강제 설치
    add_app_to_policy(
        policy_name=POLICY_NAME,
        package_name='com.android.chrome',
        install_type='FORCE_INSTALLED',
        managed_config={
            'HomepageLocation': 'https://intranet.company.com'
        }
    )

    # 3. SNS 앱 차단
    block_apps(
        policy_name=POLICY_NAME,
        package_names=[
            'com.facebook.katana',
            'com.instagram.android',
            'com.zhiliaoapp.musically',
            'com.twitter.android'
        ]
    )
```

---

## 5. 앱 업데이트 전략

### 5.1 `autoUpdateMode` 옵션

개별 앱의 자동 업데이트 동작을 제어한다.

| 값 | 동작 | 사용 사례 |
|---|---|---|
| `AUTO_UPDATE_DEFAULT` | Google Play 기본 정책 따름 (Wi-Fi 연결 시 자동) | 일반 앱 |
| `AUTO_UPDATE_POSTPONED` | 최대 90일까지 업데이트 연기 | 호환성 테스트가 필요한 앱 |
| `AUTO_UPDATE_HIGH_PRIORITY` | 가능한 빨리 업데이트 (데이터 포함) | 보안 앱, 사내 핵심 앱 |

```json
{
  "packageName": "com.example.internal.app",
  "installType": "FORCE_INSTALLED",
  "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY"
}
```

#### `AUTO_UPDATE_POSTPONED` 상세

업데이트가 Play에 게시된 후 최대 90일까지 현재 버전을 유지한다. 90일이 지나면 강제 업데이트된다.

```json
{
  "packageName": "com.example.legacy.app",
  "installType": "FORCE_INSTALLED",
  "autoUpdateMode": "AUTO_UPDATE_POSTPONED"
}
```

**사용 시나리오:**
- 앱 업데이트가 기존 워크플로와 호환되는지 사내 QA 테스트가 필요한 경우
- 특정 버전에 lock-in이 필요한 키오스크 기기

#### `AUTO_UPDATE_HIGH_PRIORITY` 상세

업데이트가 Play에 게시되면 기기가 다음 조건을 만족할 때 즉시 업데이트한다:
- 기기가 인터넷에 연결되어 있음
- 기기가 현재 사용 중이 아님 (유휴 상태)
- 기기가 충전 중 (배터리 최적화)

Wi-Fi뿐 아니라 모바일 데이터에서도 업데이트를 다운로드한다.

### 5.2 `appAutoUpdatePolicy` (전체 정책 수준)

정책 수준에서 모든 앱에 대한 기본 자동 업데이트 정책을 설정한다.

| 값 | 동작 |
|---|---|
| `CHOICE_TO_THE_USER` | 사용자가 Play 스토어 설정에서 선택 |
| `NEVER` | 자동 업데이트 비활성화 |
| `WIFI_ONLY` | Wi-Fi 연결 시에만 자동 업데이트 |
| `ALWAYS` | 네트워크 종류에 관계없이 항상 자동 업데이트 |

```json
{
  "appAutoUpdatePolicy": "WIFI_ONLY",
  "applications": [
    {
      "packageName": "com.example.critical.app",
      "installType": "FORCE_INSTALLED",
      "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY"
    }
  ]
}
```

> **우선순위:** 앱 수준의 `autoUpdateMode`가 정책 수준의 `appAutoUpdatePolicy`보다 우선한다.

### 5.3 `minimumVersionCode` (최소 버전 강제)

특정 버전 이상으로 강제 업데이트한다. 기기에 설치된 앱 버전이 이 값보다 낮으면 업데이트가 강제된다.

```json
{
  "packageName": "com.example.internal.app",
  "installType": "FORCE_INSTALLED",
  "minimumVersionCode": 250
}
```

**동작:**
- 기기의 앱 버전코드가 250 미만이면 즉시 업데이트 시도
- Managed Google Play에 250 이상의 버전이 없으면 현재 최신 버전 유지
- 기기가 오프라인이면 온라인 복귀 시 업데이트

### 5.4 앱 버전 관리 전략

```
권장 워크플로:

[개발] → [내부 테스트] → [프로덕션 게시] → [AMAPI 정책 업데이트]

1. 개발 완료 → versionCode 증가, AAB/APK 빌드
2. Play Console 내부 테스트 트랙에 업로드
3. 내부 테스터 검증 완료
4. 프로덕션 트랙으로 promote
5. (선택) AMAPI 정책의 minimumVersionCode 업데이트
6. 기기에서 자동 업데이트 또는 강제 업데이트
```

### 5.5 Python 코드: 앱 버전 강제 업데이트

```python
def force_app_update(policy_name: str, package_name: str, min_version_code: int) -> dict:
    """
    특정 앱의 최소 버전을 설정하여 기기에서 강제 업데이트되도록 한다.

    Args:
        policy_name: 정책 리소스 이름
        package_name: 앱 패키지명
        min_version_code: 최소 버전 코드

    Returns:
        업데이트된 정책
    """
    client = get_amapi_client()

    policy = client.enterprises().policies().get(
        name=policy_name
    ).execute()

    applications = policy.get('applications', [])
    found = False
    for app in applications:
        if app.get('packageName') == package_name:
            app['minimumVersionCode'] = min_version_code
            app['autoUpdateMode'] = 'AUTO_UPDATE_HIGH_PRIORITY'
            found = True
            break

    if not found:
        print(f"경고: 정책에 {package_name}이(가) 없습니다. 먼저 add_app_to_policy()로 추가하세요.")
        return policy

    policy['applications'] = applications
    updated_policy = client.enterprises().policies().patch(
        name=policy_name,
        body=policy
    ).execute()

    print(f"앱 업데이트 강제 설정 완료:")
    print(f"  앱: {package_name}")
    print(f"  최소 버전: {min_version_code}")
    print(f"  업데이트 모드: AUTO_UPDATE_HIGH_PRIORITY")

    return updated_policy


# 사용 예시
if __name__ == '__main__':
    force_app_update(
        policy_name=f"{ENTERPRISE_NAME}/policies/default-policy",
        package_name='com.example.internal.app',
        min_version_code=250
    )
```

---

## 6. 자체 호스팅 APK 우회 방법

### 6.1 AMAPI의 한계

AMAPI는 보안 및 정책상 **직접 URL에서 APK를 다운로드하여 설치하는 것을 지원하지 않는다.**

```
지원하지 않는 방식:
  X  AMAPI 정책에 APK 다운로드 URL을 직접 지정
  X  기기에서 임의의 URL에서 APK 다운로드 후 설치
  X  adb install 원격 실행 (AMAPI에서 미지원)
```

**모든 앱은 반드시 Managed Google Play를 경유해야 한다.** 하지만 다음과 같은 상황에서는 우회가 필요할 수 있다:

- APK가 매우 자주 변경되어 매번 Play에 업로드하기 번거로운 경우
- Play Console 검토를 기다릴 수 없는 긴급 배포
- Play Store에 등록하기 어려운 특수 APK (시스템 유틸리티 등)
- S3, 자체 서버 등에서 직접 APK를 배포하고 싶은 경우

### 6.2 우회 방법 1: 부트스트랩 앱 (Bootstrap App)

Managed Google Play에 "부트스트랩 앱"을 등록하고, 이 앱이 내부적으로 외부 URL에서 APK를 다운로드하여 설치하는 방식이다.

```
┌─────────────────────────────────────────────────────────────┐
│                     부트스트랩 앱 흐름                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [EMM 서버]                                                  │
│     │                                                       │
│     ├── AMAPI 정책: bootstrap-app FORCE_INSTALLED            │
│     │   managedConfiguration: {                              │
│     │     "apk_url": "https://s3.../target-app.apk",       │
│     │     "apk_version": "2.5.0",                           │
│     │     "apk_sha256": "abc123..."                         │
│     │   }                                                   │
│     │                                                       │
│  [기기]                                                      │
│     │                                                       │
│     ├── 1. Managed Google Play에서 bootstrap-app 자동 설치    │
│     ├── 2. bootstrap-app이 managedConfiguration 읽기          │
│     ├── 3. apk_url에서 target-app.apk 다운로드               │
│     ├── 4. SHA-256 해시 검증                                 │
│     └── 5. PackageInstaller API로 target-app 설치            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 6.2.1 부트스트랩 앱 Android 코드 (Kotlin)

```kotlin
/**
 * 부트스트랩 앱: Managed Configuration에서 APK URL을 읽어
 * 외부 APK를 다운로드하고 설치한다.
 *
 * 필요한 권한:
 *   - android.permission.INTERNET
 *   - android.permission.REQUEST_INSTALL_PACKAGES
 *   - android.permission.WRITE_EXTERNAL_STORAGE (API 28 이하)
 *
 * 주의: 관리 대상 기기(Device Owner 모드)에서는
 *       REQUEST_INSTALL_PACKAGES가 정책으로 자동 허용된다.
 */

package com.example.bootstrap

import android.app.Activity
import android.content.Context
import android.content.Intent
import android.content.RestrictionsManager
import android.content.pm.PackageInstaller
import android.os.Bundle
import android.util.Log
import kotlinx.coroutines.*
import java.io.File
import java.net.URL
import java.security.MessageDigest

class BootstrapActivity : Activity() {

    companion object {
        private const val TAG = "BootstrapApp"
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        checkAndInstallApp()
    }

    private fun checkAndInstallApp() {
        val config = readManagedConfig()
        val apkUrl = config["apk_url"] as? String ?: run {
            Log.e(TAG, "apk_url이 Managed Configuration에 설정되지 않았습니다.")
            return
        }
        val expectedVersion = config["apk_version"] as? String
        val expectedSha256 = config["apk_sha256"] as? String

        // 이미 최신 버전이 설치되어 있는지 확인
        val targetPackage = config["target_package"] as? String
        if (targetPackage != null && expectedVersion != null) {
            try {
                val info = packageManager.getPackageInfo(targetPackage, 0)
                if (info.versionName == expectedVersion) {
                    Log.i(TAG, "이미 최신 버전 설치됨: $targetPackage v$expectedVersion")
                    return
                }
            } catch (e: Exception) {
                Log.i(TAG, "대상 앱 미설치, 다운로드 시작: $targetPackage")
            }
        }

        // 백그라운드에서 APK 다운로드 및 설치
        CoroutineScope(Dispatchers.IO).launch {
            try {
                val apkFile = downloadApk(apkUrl)

                // SHA-256 검증
                if (expectedSha256 != null) {
                    val actualSha256 = calculateSha256(apkFile)
                    if (actualSha256 != expectedSha256) {
                        Log.e(TAG, "SHA-256 불일치! 예상: $expectedSha256, 실제: $actualSha256")
                        apkFile.delete()
                        return@launch
                    }
                    Log.i(TAG, "SHA-256 검증 통과")
                }

                installApk(apkFile)
            } catch (e: Exception) {
                Log.e(TAG, "APK 설치 실패", e)
            }
        }
    }

    /**
     * Managed Configuration에서 설정값을 읽는다.
     */
    private fun readManagedConfig(): Map<String, Any?> {
        val manager = getSystemService(Context.RESTRICTIONS_SERVICE) as RestrictionsManager
        val restrictions = manager.applicationRestrictions
        return mapOf(
            "apk_url" to restrictions.getString("apk_url"),
            "apk_version" to restrictions.getString("apk_version"),
            "apk_sha256" to restrictions.getString("apk_sha256"),
            "target_package" to restrictions.getString("target_package")
        )
    }

    /**
     * URL에서 APK를 다운로드한다.
     */
    private fun downloadApk(url: String): File {
        Log.i(TAG, "APK 다운로드 시작: $url")
        val apkFile = File(cacheDir, "target-app.apk")

        URL(url).openStream().use { input ->
            apkFile.outputStream().use { output ->
                input.copyTo(output)
            }
        }

        Log.i(TAG, "APK 다운로드 완료: ${apkFile.length()} bytes")
        return apkFile
    }

    /**
     * 파일의 SHA-256 해시를 계산한다.
     */
    private fun calculateSha256(file: File): String {
        val digest = MessageDigest.getInstance("SHA-256")
        file.inputStream().use { input ->
            val buffer = ByteArray(8192)
            var bytesRead: Int
            while (input.read(buffer).also { bytesRead = it } != -1) {
                digest.update(buffer, 0, bytesRead)
            }
        }
        return digest.digest().joinToString("") { "%02x".format(it) }
    }

    /**
     * PackageInstaller API를 사용하여 APK를 설치한다.
     * Device Owner 모드에서는 사용자 확인 없이 자동 설치된다.
     */
    private fun installApk(apkFile: File) {
        Log.i(TAG, "APK 설치 시작")
        val installer = packageManager.packageInstaller
        val params = PackageInstaller.SessionParams(
            PackageInstaller.SessionParams.MODE_FULL_INSTALL
        )

        val sessionId = installer.createSession(params)
        val session = installer.openSession(sessionId)

        // APK 데이터를 세션에 쓰기
        session.openWrite("target-app.apk", 0, apkFile.length()).use { output ->
            apkFile.inputStream().use { input ->
                input.copyTo(output)
            }
            session.fsync(output)
        }

        // 설치 완료 인텐트
        val intent = Intent(this, InstallResultReceiver::class.java)
        val pendingIntent = android.app.PendingIntent.getBroadcast(
            this,
            sessionId,
            intent,
            android.app.PendingIntent.FLAG_UPDATE_CURRENT or
                android.app.PendingIntent.FLAG_MUTABLE
        )

        session.commit(pendingIntent.intentSender)
        Log.i(TAG, "APK 설치 커밋 완료, 결과 대기 중...")
    }
}
```

#### 6.2.2 설치 결과 수신 BroadcastReceiver

```kotlin
package com.example.bootstrap

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.pm.PackageInstaller
import android.util.Log

class InstallResultReceiver : BroadcastReceiver() {

    companion object {
        private const val TAG = "InstallResult"
    }

    override fun onReceive(context: Context?, intent: Intent?) {
        val status = intent?.getIntExtra(
            PackageInstaller.EXTRA_STATUS,
            PackageInstaller.STATUS_FAILURE
        )
        val message = intent?.getStringExtra(PackageInstaller.EXTRA_STATUS_MESSAGE)

        when (status) {
            PackageInstaller.STATUS_SUCCESS -> {
                Log.i(TAG, "APK 설치 성공!")
            }
            PackageInstaller.STATUS_PENDING_USER_ACTION -> {
                // Device Owner 모드가 아닌 경우 사용자 확인 필요
                val confirmIntent = intent?.getParcelableExtra<Intent>(Intent.EXTRA_INTENT)
                if (confirmIntent != null) {
                    confirmIntent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                    context?.startActivity(confirmIntent)
                }
            }
            else -> {
                Log.e(TAG, "APK 설치 실패: status=$status, message=$message")
            }
        }
    }
}
```

#### 6.2.3 부트스트랩 앱 AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.bootstrap">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />

    <application
        android:allowBackup="false"
        android:label="Bootstrap App"
        android:supportsRtl="true">

        <!-- Managed Configuration 스키마 -->
        <meta-data
            android:name="android.content.APP_RESTRICTIONS"
            android:resource="@xml/managed_configurations" />

        <activity
            android:name=".BootstrapActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <receiver
            android:name=".InstallResultReceiver"
            android:exported="false" />

        <!-- Managed Configuration 변경 감지용 서비스 -->
        <receiver
            android:name=".ConfigChangeReceiver"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.APPLICATION_RESTRICTIONS_CHANGED" />
            </intent-filter>
        </receiver>

    </application>
</manifest>
```

#### 6.2.4 AMAPI 정책에서 부트스트랩 앱 설정

```json
{
  "applications": [
    {
      "packageName": "com.example.bootstrap",
      "installType": "FORCE_INSTALLED",
      "defaultPermissionPolicy": "GRANT",
      "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY",
      "managedConfiguration": {
        "apk_url": "https://my-bucket.s3.ap-northeast-2.amazonaws.com/apps/target-app-v2.5.0.apk",
        "apk_version": "2.5.0",
        "apk_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "target_package": "com.example.target.app"
      }
    }
  ]
}
```

#### 6.2.5 EMM 서버에서 APK URL 업데이트 (Python)

새 APK 버전을 배포할 때, EMM 서버에서 Managed Configuration의 URL과 해시를 업데이트한다.

```python
import hashlib
import boto3


def upload_apk_to_s3(apk_path: str, bucket: str, key: str) -> str:
    """APK를 S3에 업로드하고 URL을 반환한다."""
    s3 = boto3.client('s3', region_name='ap-northeast-2')
    s3.upload_file(apk_path, bucket, key)
    url = f"https://{bucket}.s3.ap-northeast-2.amazonaws.com/{key}"
    print(f"S3 업로드 완료: {url}")
    return url


def calculate_sha256(file_path: str) -> str:
    """파일의 SHA-256 해시를 계산한다."""
    sha256 = hashlib.sha256()
    with open(file_path, 'rb') as f:
        for chunk in iter(lambda: f.read(8192), b''):
            sha256.update(chunk)
    return sha256.hexdigest()


def deploy_apk_via_bootstrap(
    policy_name: str,
    apk_path: str,
    version: str,
    s3_bucket: str = 'my-company-apks',
    s3_key_prefix: str = 'apps/'
) -> dict:
    """
    APK를 S3에 업로드하고, 부트스트랩 앱의 Managed Configuration을 업데이트한다.

    Args:
        policy_name: 정책 리소스 이름
        apk_path: 로컬 APK 파일 경로
        version: 앱 버전 문자열
        s3_bucket: S3 버킷 이름
        s3_key_prefix: S3 키 접두사

    Returns:
        업데이트된 정책
    """
    # 1. SHA-256 해시 계산
    sha256_hash = calculate_sha256(apk_path)
    print(f"APK SHA-256: {sha256_hash}")

    # 2. S3에 업로드
    s3_key = f"{s3_key_prefix}target-app-v{version}.apk"
    apk_url = upload_apk_to_s3(apk_path, s3_bucket, s3_key)

    # 3. AMAPI 정책의 부트스트랩 앱 Managed Configuration 업데이트
    updated_policy = add_app_to_policy(
        policy_name=policy_name,
        package_name='com.example.bootstrap',
        install_type='FORCE_INSTALLED',
        permission_policy='GRANT',
        managed_config={
            'apk_url': apk_url,
            'apk_version': version,
            'apk_sha256': sha256_hash,
            'target_package': 'com.example.target.app'
        },
        auto_update_mode='AUTO_UPDATE_HIGH_PRIORITY'
    )

    print(f"\n배포 완료:")
    print(f"  APK URL: {apk_url}")
    print(f"  버전: {version}")
    print(f"  SHA-256: {sha256_hash}")
    print(f"  기기에서 부트스트랩 앱이 자동으로 새 APK를 다운로드/설치합니다.")

    return updated_policy


# 사용 예시
if __name__ == '__main__':
    deploy_apk_via_bootstrap(
        policy_name=f"{ENTERPRISE_NAME}/policies/default-policy",
        apk_path='./build/outputs/apk/release/app-release.apk',
        version='2.5.0'
    )
```

### 6.3 우회 방법 2: 대상 앱에 자체 업데이트 로직 내장

부트스트랩 앱 대신, **대상 앱 자체**에 자체 업데이트 로직을 내장하는 방식이다.

```
┌─────────────────────────────────────────────────────────────┐
│                 자체 업데이트 앱 흐름                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [EMM 서버]                                                  │
│     │                                                       │
│     ├── AMAPI 정책: target-app FORCE_INSTALLED               │
│     │   managedConfiguration: {                              │
│     │     "self_update_url": "https://api.company.com/apk", │
│     │     "self_update_version": "2.5.0"                    │
│     │   }                                                   │
│     │                                                       │
│  [기기]                                                      │
│     │                                                       │
│     ├── 1. Managed Google Play에서 target-app 기본 버전 설치  │
│     ├── 2. target-app이 주기적으로 managedConfiguration 확인  │
│     ├── 3. self_update_version이 현재보다 높으면              │
│     ├── 4. self_update_url에서 새 APK 다운로드                │
│     └── 5. PackageInstaller API로 자체 업데이트               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**장점:**
- 별도의 부트스트랩 앱이 필요 없음
- 앱 자체에서 업데이트 로직을 관리하므로 더 유연함

**단점:**
- 앱 최초 버전은 반드시 Managed Google Play를 통해 설치되어야 함
- 앱 코드에 자체 업데이트 로직을 구현해야 함
- 자체 업데이트 중 문제가 발생하면 복구가 어려울 수 있음

### 6.4 우회 방법 비교

| 항목 | 방법 1: 부트스트랩 앱 | 방법 2: 자체 업데이트 |
|---|---|---|
| 별도 앱 필요 | 예 (부트스트랩 앱) | 아니요 |
| 대상 앱 수정 | 불필요 | 자체 업데이트 로직 구현 필요 |
| 복잡도 | 중간 | 높음 |
| 유연성 | 높음 (어떤 APK든 설치 가능) | 중간 (자기 자신만 업데이트) |
| 안정성 | 높음 (부트스트랩 앱이 관리) | 중간 (자체 업데이트 실패 시 복구 어려움) |
| 권장 사용 | 여러 APK를 관리해야 할 때 | 단일 앱의 빠른 업데이트가 필요할 때 |

### 6.5 보안 고려사항

자체 호스팅 APK를 사용할 때 반드시 고려해야 할 보안 사항이다.

| 항목 | 대책 |
|---|---|
| APK 무결성 | SHA-256 해시 검증 필수 |
| 전송 보안 | HTTPS만 허용 (HTTP 차단) |
| APK 서명 | 동일 키로 서명된 APK만 업데이트 허용 |
| URL 위변조 | Managed Configuration은 서버에서만 설정 가능하므로 비교적 안전 |
| 인증 | S3 pre-signed URL 사용 또는 앱 내 인증 토큰 사용 |
| 버전 다운그레이드 | 현재 설치된 버전보다 낮은 버전은 설치 거부 |

---

## 7. Web App 배포

### 7.1 Web App 개요

AMAPI를 통해 웹사이트를 Android 앱처럼 배포할 수 있다. Web App은 실제 APK 없이 URL만으로 앱 아이콘을 생성한다.

```
Web App의 특성:
  - 실제 APK가 아닌 바로가기 (웹뷰 래퍼)
  - 홈 화면에 앱 아이콘으로 표시됨
  - Chrome 또는 지정된 브라우저에서 열림
  - 전체 화면(standalone) 모드 지원
  - Managed Google Play에 자동 등록됨
```

**사용 사례:**
- 사내 인트라넷 포털
- 웹 기반 업무 도구 (JIRA, Confluence 등)
- 관리 대시보드
- 특정 웹 서비스에 대한 빠른 액세스

### 7.2 `displayMode` 옵션

| 값 | 동작 | 사용 사례 |
|---|---|---|
| `MINIMAL_UI` | 브라우저 최소 UI (뒤로, 새로고침 버튼) 표시 | 일반 웹 앱 |
| `STANDALONE` | 브라우저 UI 없이 독립 앱처럼 표시 | PWA, 인트라넷 |
| `FULL_SCREEN` | 전체 화면 (상태 바도 숨김) | 키오스크, 디지털 사이니지 |

### 7.3 Python 코드: Web App 생성 및 배포

```python
"""
AMAPI를 사용하여 Web App을 생성하고 정책에 추가하는 스크립트.
"""

import os
import base64
from google.oauth2 import service_account
from googleapiclient.discovery import build


# ============================================================
# 설정
# ============================================================

SERVICE_ACCOUNT_KEY_PATH = os.getenv('SERVICE_ACCOUNT_KEY_PATH', 'service-account-key.json')
ENTERPRISE_NAME = os.getenv('ENTERPRISE_NAME')  # enterprises/LC0xxxxx

SCOPES = ['https://www.googleapis.com/auth/androidmanagement']


def get_amapi_client():
    """AMAPI 클라이언트를 생성한다."""
    credentials = service_account.Credentials.from_service_account_file(
        SERVICE_ACCOUNT_KEY_PATH,
        scopes=SCOPES
    )
    return build('androidmanagement', 'v1', credentials=credentials)


# ============================================================
# Web App CRUD
# ============================================================

def create_web_app(
    title: str,
    start_url: str,
    display_mode: str = 'STANDALONE',
    icon_path: str = None
) -> dict:
    """
    Web App을 생성한다.

    Args:
        title: 웹 앱 제목 (홈 화면에 표시)
        start_url: 웹 앱 시작 URL
        display_mode: 표시 모드 (MINIMAL_UI, STANDALONE, FULL_SCREEN)
        icon_path: 앱 아이콘 PNG 파일 경로 (선택, 512x512 권장)

    Returns:
        생성된 Web App 리소스
    """
    client = get_amapi_client()

    web_app_body = {
        'title': title,
        'startUrl': start_url,
        'displayMode': display_mode,
    }

    # 아이콘 설정 (선택)
    if icon_path and os.path.exists(icon_path):
        with open(icon_path, 'rb') as f:
            icon_data = base64.b64encode(f.read()).decode('utf-8')
        web_app_body['icons'] = [
            {
                'imageData': icon_data,
            }
        ]

    result = client.enterprises().webApps().create(
        parent=ENTERPRISE_NAME,
        body=web_app_body
    ).execute()

    print(f"Web App 생성 완료!")
    print(f"  리소스 이름: {result['name']}")
    print(f"  제목: {title}")
    print(f"  URL: {start_url}")
    print(f"  표시 모드: {display_mode}")

    return result


def list_web_apps() -> list:
    """등록된 모든 Web App 목록을 조회한다."""
    client = get_amapi_client()

    result = client.enterprises().webApps().list(
        parent=ENTERPRISE_NAME
    ).execute()

    web_apps = result.get('webApps', [])
    print(f"등록된 Web App: {len(web_apps)}개")
    for app in web_apps:
        print(f"  - {app['title']} ({app['startUrl']}) [{app['name']}]")

    return web_apps


def update_web_app(web_app_name: str, **kwargs) -> dict:
    """
    Web App을 업데이트한다.

    Args:
        web_app_name: Web App 리소스 이름
        **kwargs: 업데이트할 필드 (title, start_url, display_mode, icon_path)

    Returns:
        업데이트된 Web App 리소스
    """
    client = get_amapi_client()

    # 기존 Web App 조회
    web_app = client.enterprises().webApps().get(
        name=web_app_name
    ).execute()

    # 필드 업데이트
    if 'title' in kwargs:
        web_app['title'] = kwargs['title']
    if 'start_url' in kwargs:
        web_app['startUrl'] = kwargs['start_url']
    if 'display_mode' in kwargs:
        web_app['displayMode'] = kwargs['display_mode']

    # 아이콘 업데이트
    if 'icon_path' in kwargs and os.path.exists(kwargs['icon_path']):
        with open(kwargs['icon_path'], 'rb') as f:
            icon_data = base64.b64encode(f.read()).decode('utf-8')
        web_app['icons'] = [{'imageData': icon_data}]

    result = client.enterprises().webApps().patch(
        name=web_app_name,
        body=web_app
    ).execute()

    print(f"Web App 업데이트 완료: {web_app_name}")
    return result


def delete_web_app(web_app_name: str) -> None:
    """Web App을 삭제한다."""
    client = get_amapi_client()

    client.enterprises().webApps().delete(
        name=web_app_name
    ).execute()

    print(f"Web App 삭제 완료: {web_app_name}")


# ============================================================
# Web App을 정책에 추가
# ============================================================

def add_web_app_to_policy(
    policy_name: str,
    web_app_name: str,
    install_type: str = 'FORCE_INSTALLED'
) -> dict:
    """
    생성된 Web App을 정책에 추가하여 기기에 설치한다.

    Web App은 정책의 packageName에 리소스 이름 전체를 사용한다.

    Args:
        policy_name: 정책 리소스 이름
        web_app_name: Web App 리소스 이름 (enterprises/xxx/webApps/yyy)
        install_type: 설치 유형

    Returns:
        업데이트된 정책
    """
    client = get_amapi_client()

    # 기존 정책 조회
    policy = client.enterprises().policies().get(
        name=policy_name
    ).execute()

    applications = policy.get('applications', [])

    app_entry = {
        'packageName': web_app_name,
        'installType': install_type,
    }

    # 기존 항목이 있으면 업데이트, 없으면 추가
    found = False
    for i, app in enumerate(applications):
        if app.get('packageName') == web_app_name:
            applications[i] = app_entry
            found = True
            break

    if not found:
        applications.append(app_entry)

    policy['applications'] = applications
    updated_policy = client.enterprises().policies().patch(
        name=policy_name,
        body=policy
    ).execute()

    # Web App 정보 조회
    web_app = client.enterprises().webApps().get(
        name=web_app_name
    ).execute()

    print(f"Web App을 정책에 추가 완료:")
    print(f"  Web App: {web_app['title']} ({web_app['startUrl']})")
    print(f"  설치 유형: {install_type}")

    return updated_policy


# ============================================================
# 사용 예시
# ============================================================

if __name__ == '__main__':
    # 1. 사내 인트라넷 Web App 생성
    intranet_app = create_web_app(
        title='사내 포털',
        start_url='https://intranet.company.com',
        display_mode='STANDALONE',
        icon_path='./icons/intranet-icon.png'  # 선택
    )

    # 2. JIRA Web App 생성
    jira_app = create_web_app(
        title='JIRA',
        start_url='https://company.atlassian.net',
        display_mode='MINIMAL_UI'
    )

    # 3. 키오스크 대시보드 Web App 생성
    dashboard_app = create_web_app(
        title='실시간 대시보드',
        start_url='https://dashboard.company.com',
        display_mode='FULL_SCREEN'
    )

    # 4. 정책에 Web App 추가
    POLICY_NAME = f"{ENTERPRISE_NAME}/policies/default-policy"

    add_web_app_to_policy(
        policy_name=POLICY_NAME,
        web_app_name=intranet_app['name'],
        install_type='FORCE_INSTALLED'
    )

    add_web_app_to_policy(
        policy_name=POLICY_NAME,
        web_app_name=jira_app['name'],
        install_type='PREINSTALLED'
    )

    # 5. 등록된 Web App 목록 확인
    list_web_apps()
```

### 7.4 Web App 정책 JSON 예시

```json
{
  "name": "enterprises/LC0xxxxx/policies/web-app-policy",

  "applications": [
    {
      "packageName": "enterprises/LC0xxxxx/webApps/wa12345",
      "installType": "FORCE_INSTALLED"
    },
    {
      "packageName": "enterprises/LC0xxxxx/webApps/wa67890",
      "installType": "PREINSTALLED"
    }
  ]
}
```

### 7.5 Web App 제한사항

| 제한 | 설명 |
|---|---|
| 오프라인 미지원 | 인터넷 연결 필수 (PWA가 아닌 일반 웹페이지) |
| 브라우저 의존 | Chrome 또는 기본 브라우저가 설치되어 있어야 함 |
| 권한 제한 | 카메라, 위치 등 네이티브 권한 사용 제한 |
| 성능 | 네이티브 앱 대비 성능 열세 |
| 아이콘 크기 | 512x512 PNG 권장, 최대 1MB |

---

## 8. Phase 3 완료 체크리스트

### 앱 등록

- [ ] 비공개 앱 등록 방식 결정 (Play Console 수동 vs Custom App Publishing API)
- [ ] (Play Console 사용 시) Google Play 개발자 계정 등록 ($25)
- [ ] (Play Console 사용 시) 비공개 앱 생성 및 AAB/APK 업로드
- [ ] (Play Console 사용 시) 내부 테스트 트랙 배포 완료
- [ ] (Custom App Publishing API 사용 시) API 활성화
- [ ] (Custom App Publishing API 사용 시) 스크립트 작성 및 테스트
- [ ] 비공개 앱이 Managed Google Play에 표시되는 것 확인

### AMAPI 정책 설정

- [ ] `applications` 필드에 필수 앱 목록 추가
- [ ] `installType` 적절히 설정 (FORCE_INSTALLED, PREINSTALLED, BLOCKED 등)
- [ ] `defaultPermissionPolicy` 설정 (정책 수준 + 앱 수준)
- [ ] (필요 시) `managedConfiguration` 설정
- [ ] (필요 시) `permissionGrants`로 세부 권한 제어
- [ ] 정책 JSON 검증 및 테스트 기기에 적용

### 업데이트 전략

- [ ] `autoUpdateMode` 설정 (앱별)
- [ ] `appAutoUpdatePolicy` 설정 (정책 수준)
- [ ] (필요 시) `minimumVersionCode` 설정
- [ ] CI/CD 파이프라인 연동 (선택)

### 자체 호스팅 APK (해당 시)

- [ ] 부트스트랩 앱 또는 자체 업데이트 로직 구현
- [ ] APK 호스팅 인프라 설정 (S3, CDN 등)
- [ ] SHA-256 해시 검증 로직 구현
- [ ] Managed Configuration을 통한 APK URL 전달 테스트

### Web App (해당 시)

- [ ] Web App 리소스 생성 (`webApps.create()`)
- [ ] 아이콘 설정 (512x512 PNG)
- [ ] 정책에 Web App 추가
- [ ] 기기에서 Web App 실행 확인

### 검증

- [ ] 테스트 기기에서 앱 자동 설치 확인
- [ ] 앱 제거 불가 확인 (FORCE_INSTALLED)
- [ ] 차단된 앱 설치 불가 확인 (BLOCKED)
- [ ] Managed Configuration이 앱에 정상 전달되는지 확인
- [ ] 앱 업데이트가 자동으로 적용되는지 확인

---

## 이전/다음 단계

← [Phase 2: EMM 백엔드 서버 구축](./phase-2-emm-backend.md)

→ [Phase 4: 기기 프로비저닝](./phase-4-provisioning.md)
