# Phase 1: Google Cloud 프로젝트 설정

> AMAPI를 사용하기 위한 GCP 프로젝트 생성, API 활성화, 인증 설정

## 1. 사전 요구사항

### 1.1 필수 계정

| 항목 | 설명 |
|---|---|
| Google Cloud 계정 | [console.cloud.google.com](https://console.cloud.google.com) |
| Google Workspace 또는 Cloud Identity | Enterprise 바인딩에 필요. 무료 Cloud Identity로도 가능 |
| 결제 계정 | GCP 프로젝트에 결제 계정 연결 필요 (AMAPI 자체는 무료이나 GCP 프로젝트 요구) |

### 1.2 Permissible Usage 정책 확인

AMAPI는 사용 자격이 제한된다. 반드시 [Permissible Usage](https://developers.google.com/android/management/permissible-usage) 정책을 확인할 것.

**허용:**
- 외부 고객에게 EMM 솔루션을 제공하는 상업적 EMM 개발사
- Device Trust 솔루션 제공사
- Android OEM

**불허:**
- 자사 내부 기기만 관리하는 목적 (내부 IT 부서)
- 개인 프로젝트 / 학습 목적 (단, Codelab은 가능)

> **주의:** 내부 기기 관리 목적이라면 옵션 B (Custom DPC) 또는 Headwind MDM을 검토할 것.

### 1.3 기본 쿼터

- 신규 프로젝트 기본: **500대 기기**
- 쿼터 증가: [Android Enterprise 신청 폼](https://docs.google.com/forms/d/e/1FAIpQLSe-MlODMHr2omwShqCdCT0rYTYXa8Ix11wbVf3sU7GZlJd1HQ/viewform) 제출 필요
- 심사 기간: 7~14 영업일
- 사업 정당성 (비즈니스 모델, 예상 기기 수 등) 필요

---

## 2. GCP 프로젝트 생성

### 2.1 프로젝트 생성

```
1. Google Cloud Console (https://console.cloud.google.com) 접속
2. 상단 프로젝트 선택 드롭다운 → "새 프로젝트"
3. 프로젝트 이름: "android-device-policy" (또는 원하는 이름)
4. 조직: Google Workspace 조직 선택 (있는 경우)
5. "만들기" 클릭
```

### 2.2 프로젝트 ID 확인

```
프로젝트 설정 → 프로젝트 ID 메모
예: android-device-policy-123456
```

이 ID는 이후 API 호출과 서비스 계정 설정에 사용된다.

---

## 3. Android Management API 활성화

### 3.1 API 활성화

```
1. 좌측 메뉴 → APIs & Services → Library
2. 검색: "Android Management API"
3. "Android Management API" 클릭
4. "ENABLE" 버튼 클릭
```

### 3.2 관련 API 추가 활성화 (선택)

| API | 용도 |
|---|---|
| Cloud Pub/Sub API | 기기 이벤트 실시간 수신 |
| Custom App Publishing API | Managed Google Play에 비공개 앱 등록 |
| Google Play EMM API | 앱 관리 (레거시, 일부 기능에 필요) |

```
APIs & Services → Library → 각 API 검색 → Enable
```

---

## 4. 서비스 계정 생성

EMM 백엔드 서버가 AMAPI를 호출할 때 사용할 인증 수단.

### 4.1 서비스 계정 생성

```
1. 좌측 메뉴 → IAM & Admin → Service Accounts
2. "+ CREATE SERVICE ACCOUNT" 클릭
3. 서비스 계정 이름: "emm-server"
4. 서비스 계정 ID: 자동 생성 (예: emm-server@project-id.iam.gserviceaccount.com)
5. "CREATE AND CONTINUE" 클릭
```

### 4.2 역할 부여

```
6. 역할 선택: "Android Management User" (roles/androidmanagement.user)
   - 이 역할이 목록에 없으면 API 활성화를 먼저 확인
7. "CONTINUE" → "DONE"
```

### 4.3 JSON 키 파일 생성

```
8. 생성된 서비스 계정 클릭
9. "Keys" 탭 → "ADD KEY" → "Create new key"
10. Key type: JSON 선택
11. "CREATE" → JSON 파일 자동 다운로드
```

**다운로드된 파일 예시:** `android-device-policy-123456-abcdef123456.json`

```json
{
  "type": "service_account",
  "project_id": "android-device-policy-123456",
  "private_key_id": "...",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
  "client_email": "emm-server@android-device-policy-123456.iam.gserviceaccount.com",
  "client_id": "...",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  ...
}
```

> **보안 주의:** 이 파일은 절대 Git에 커밋하지 않는다. `.gitignore`에 추가할 것.

### 4.4 .gitignore 추가

```gitignore
# GCP 서비스 계정 키
*.json
!package.json
!tsconfig.json
service-account-key*.json
```

---

## 5. Pub/Sub 설정 (선택)

기기 등록, 정책 위반, 상태 변경 등의 이벤트를 실시간으로 수신하기 위한 설정.

### 5.1 Pub/Sub 토픽 생성

```
1. 좌측 메뉴 → Pub/Sub → Topics
2. "+ CREATE TOPIC" 클릭
3. Topic ID: "amapi-notifications"
4. "CREATE" 클릭
```

### 5.2 서비스 계정에 Pub/Sub 권한 부여

AMAPI가 토픽에 메시지를 발행할 수 있도록 Google 관리형 서비스 계정에 권한을 부여한다.

```
1. 생성된 토픽 클릭 → "PERMISSIONS" 탭
2. "ADD PRINCIPAL" 클릭
3. New principal: android-cloud-policy@system.gserviceaccount.com
4. Role: Pub/Sub Publisher
5. "SAVE"
```

### 5.3 구독 생성

```
1. 토픽 상세 → "CREATE SUBSCRIPTION"
2. Subscription ID: "amapi-notifications-sub"
3. Delivery type: Pull (서버에서 폴링) 또는 Push (웹훅)
4. "CREATE"
```

**Pull 방식:** 서버에서 주기적으로 메시지 가져오기
**Push 방식:** Google이 설정한 HTTPS 엔드포인트로 메시지 전송

---

## 6. 로컬 개발 환경 설정

### 6.1 Python 환경 (백엔드 서버용)

```bash
# 가상환경 생성
python3 -m venv venv
source venv/bin/activate

# AMAPI 클라이언트 라이브러리 설치
pip install google-api-python-client google-auth google-auth-oauthlib

# QR 코드 생성
pip install qrcode[pil]

# 웹 프레임워크
pip install flask flask-cors

# Pub/Sub (선택)
pip install google-cloud-pubsub
```

### 6.2 Node.js 환경 (대안)

```bash
npm init -y
npm install googleapis google-auth-library
npm install qrcode
npm install express cors
npm install @google-cloud/pubsub  # 선택
```

### 6.3 인증 테스트

```python
from google.oauth2 import service_account
from googleapiclient.discovery import build

credentials = service_account.Credentials.from_service_account_file(
    'service-account-key.json',
    scopes=['https://www.googleapis.com/auth/androidmanagement']
)
client = build('androidmanagement', 'v1', credentials=credentials)

# API 호출 테스트 - Signup URL 생성으로 인증 확인
# (Enterprise 생성 전이므로, signupUrls.create로 API 연결을 검증)
result = client.signupUrls().create(
    projectId='your-project-id',
    callbackUrl='https://localhost/callback'
).execute()
print(f"인증 성공. Signup URL: {result['url']}")
# 참고: enterprises.list는 AMAPI에 존재하지 않음.
# Enterprise 조회는 enterprises().get(name='enterprises/{id}')를 사용.
```

---

## 7. Enterprise 생성

### 7.1 Signup URL 생성

Enterprise 생성은 관리자의 Google 계정 동의가 필요한 2단계 프로세스이다.

```python
# Step 1: Signup URL 생성
signup_url = client.signupUrls().create(
    projectId='your-project-id',
    callbackUrl='https://your-server.com/callback'  # 동의 후 리다이렉트 URL
).execute()

print(f"관리자에게 이 URL을 보냅니다: {signup_url['url']}")
print(f"Signup URL name: {signup_url['name']}")
```

### 7.2 관리자 동의

```
1. 관리자가 signup_url['url']에 접속
2. Google Workspace/Cloud Identity 계정으로 로그인
3. Android Enterprise 이용약관 동의
4. callbackUrl로 리다이렉트 (enterpriseToken 파라미터 포함)
```

### 7.3 Enterprise 생성 완료

```python
# Step 2: 콜백에서 받은 enterpriseToken으로 Enterprise 생성
enterprise = client.enterprises().create(
    body={
        'enterpriseDisplayName': 'My Company',
        'pubsubTopic': 'projects/your-project-id/topics/amapi-notifications'  # 선택
    },
    projectId='your-project-id',
    signupUrlName=signup_url['name'],
    enterpriseToken='콜백에서_받은_토큰'
).execute()

ENTERPRISE_NAME = enterprise['name']  # enterprises/{enterprise_id}
print(f"Enterprise 생성 완료: {ENTERPRISE_NAME}")
```

> **중요:** `ENTERPRISE_NAME`은 이후 모든 API 호출의 기준이 된다. DB에 저장할 것.

---

## 8. Phase 1 완료 체크리스트

- [ ] GCP 프로젝트 생성 완료
- [ ] Android Management API 활성화
- [ ] 서비스 계정 생성 + JSON 키 다운로드
- [ ] JSON 키 파일 `.gitignore`에 추가
- [ ] (선택) Pub/Sub 토픽/구독 생성
- [ ] 로컬 개발 환경 설정 (Python 또는 Node.js)
- [ ] 인증 테스트 통과
- [ ] Enterprise 생성 완료
- [ ] `ENTERPRISE_NAME` 저장

## 다음 단계

→ [Phase 2: EMM 백엔드 서버 구축](./phase-2-emm-backend.md)
