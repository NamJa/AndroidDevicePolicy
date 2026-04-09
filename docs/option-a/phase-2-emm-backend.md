# Phase 2: EMM 백엔드 서버 구축

> AMAPI를 호출하여 Enterprise, Policy, Enrollment Token, Device를 관리하는 백엔드 서버 구현

**선행 조건:** [Phase 1](./phase-1-gcp-setup.md)이 완료되어 GCP 프로젝트, 서비스 계정, Enterprise가 생성된 상태여야 한다.

---

## 목차

1. [기술 스택 비교 및 선택](#1-기술-스택-비교-및-선택)
2. [프로젝트 스캐폴딩](#2-프로젝트-스캐폴딩)
3. [AMAPI 클라이언트 래퍼](#3-amapi-클라이언트-래퍼)
4. [데이터베이스 설계](#4-데이터베이스-설계)
5. [REST API 엔드포인트 구현](#5-rest-api-엔드포인트-구현)
6. [QR 코드 생성](#6-qr-코드-생성)
7. [배포 설정](#7-배포-설정)
8. [Phase 2 완료 체크리스트](#8-phase-2-완료-체크리스트)

---

## 1. 기술 스택 비교 및 선택

### 1.1 웹 프레임워크 비교

| 항목 | Python Flask | Node.js Express | Java Spring Boot |
|---|---|---|---|
| **학습 곡선** | 낮음 | 낮음 | 높음 |
| **Google API 클라이언트** | `google-api-python-client` (공식, 문서 풍부) | `googleapis` (공식) | `google-api-services-androidmanagement` |
| **프로토타이핑 속도** | 빠름 | 빠름 | 느림 |
| **Codelab 호환** | Google Codelab이 Python 기준으로 작성됨 | 부분 지원 | 미지원 |
| **비동기 처리** | `asyncio` / Celery | 기본 비동기 (event loop) | Spring Async / WebFlux |
| **배포 용이성** | Docker, Cloud Run, Heroku | Docker, Cloud Run, Vercel | Docker, Cloud Run, AWS ECS |
| **타입 안전성** | 약함 (mypy, pydantic으로 보완 가능) | TypeScript 사용 시 강함 | 강함 (컴파일 타임 검증) |
| **생태계** | 데이터/ML/스크립팅 강점 | 프론트엔드 통합 강점 | 엔터프라이즈/대규모 강점 |
| **메모리 사용량** | 중간 (~50MB) | 낮음 (~30MB) | 높음 (~200MB+) |
| **동시 요청 처리** | Gunicorn 워커 기반 | 단일 스레드 이벤트 루프 | 멀티스레드 기반 |
| **ORM 성숙도** | SQLAlchemy (매우 성숙) | Prisma, Sequelize | JPA/Hibernate (최고 수준) |
| **API 문서 자동 생성** | Flask-RESTX (Swagger) | swagger-jsdoc | SpringDoc (OpenAPI) |
| **커뮤니티 규모 (GitHub Stars)** | Flask ~69k | Express ~66k | Spring Boot ~76k |
| **초기 설정 코드량** | ~20줄 | ~15줄 | ~50줄+ (어노테이션 포함) |

### 1.2 권장 선택: Python Flask

**선택 근거:**

1. **공식 문서 호환성**: Google AMAPI 공식 문서와 Codelab, 그리고 GitHub 샘플 코드가 모두 Python 기준으로 작성되어 있다. 문서의 코드를 그대로 복사하여 사용할 수 있다.
2. **클라이언트 라이브러리 성숙도**: `google-api-python-client`는 Google API Python 클라이언트 중 가장 오래되고 안정적이며, AMAPI의 모든 엔드포인트를 지원하고, `discovery` 기반으로 API 스키마를 자동 로딩한다.
3. **빠른 프로토타이핑**: Flask는 마이크로 프레임워크로, 보일러플레이트 코드 없이 즉시 API를 구현할 수 있다.
4. **라이브러리 풍부**: QR 코드 생성(`qrcode[pil]`), Pub/Sub(`google-cloud-pubsub`), 이미지 처리(`Pillow`) 등 필요한 모든 라이브러리가 pip로 설치 가능하다.
5. **운영 확장성**: Gunicorn + Nginx 조합으로 프로덕션 배포가 검증되어 있으며, Flask는 Django보다 가볍지만 확장에 제약이 없다.

> **Node.js가 더 적합한 경우:** 프론트엔드와 백엔드를 JavaScript/TypeScript로 통일하고 싶거나, 실시간 WebSocket 통신이 핵심 요구사항인 경우. 이 문서에서는 Python Flask를 기본으로 하되, 주요 부분에 Node.js 대안 코드를 병기한다.

> **Spring Boot가 더 적합한 경우:** 대규모 엔터프라이즈 환경(1000대 이상 기기)이거나, 기존 Java/Spring 생태계와 통합이 필요한 경우. 초기 설정 비용이 높지만 장기 유지보수에 유리하다.

### 1.3 보조 도구

| 용도 | 도구 | 선택 이유 |
|---|---|---|
| DB | SQLite (개발), PostgreSQL (운영) | SQLite는 설정 없이 즉시 사용, PostgreSQL은 동시성/안정성 검증됨 |
| ORM | SQLAlchemy 2.0 | Python 생태계 최고 성숙도, 동적 쿼리 빌딩 지원 |
| 마이그레이션 | Flask-Migrate (Alembic) | 스키마 변경 추적, 롤백 지원 |
| QR 생성 | `qrcode[pil]` | 순수 Python, Pillow 연동, 커스터마이징 유연 |
| 환경변수 관리 | `python-dotenv` | `.env` 파일 기반, 12-factor app 원칙 준수 |
| API 문서 | Flask-RESTX (Swagger UI) | 자동 Swagger 문서 생성, 요청/응답 모델 정의 |
| CORS | `flask-cors` | SPA 프론트엔드 연동 시 필수 |
| 직렬화/검증 | Marshmallow | 입력 검증, 출력 직렬화 일원화 |
| 태스크 큐 | Celery + Redis (선택) | Pub/Sub 메시지 처리, 기기 동기화 백그라운드 작업 |
| 컨테이너 | Docker + Docker Compose | 개발/운영 환경 일치, 원클릭 배포 |
| WSGI 서버 | Gunicorn | 프로덕션 표준, 멀티 워커 프로세스 |

---

## 2. 프로젝트 스캐폴딩

### 2.1 디렉토리 구조

```
emm-server/
├── app/
│   ├── __init__.py              # Flask 앱 팩토리
│   ├── config.py                # 환경별 설정 (Dev/Prod/Test)
│   ├── models/
│   │   ├── __init__.py          # 모든 모델 import
│   │   ├── enterprise.py        # Enterprise 모델
│   │   ├── policy.py            # Policy 모델
│   │   ├── enrollment_token.py  # EnrollmentToken 모델
│   │   └── device.py            # Device 모델
│   ├── routes/
│   │   ├── __init__.py          # 블루프린트 등록 헬퍼
│   │   ├── enterprise.py        # Enterprise 라우트 (POST /api/enterprises)
│   │   ├── policy.py            # Policy 라우트 (CRUD /api/policies)
│   │   ├── enrollment.py        # Enrollment 라우트 (POST /api/enrollment-tokens)
│   │   ├── device.py            # Device 라우트 (CRUD /api/devices)
│   │   └── qrcode_routes.py     # QR 코드 라우트 (GET /api/enrollment-tokens/{id}/qr)
│   ├── services/
│   │   ├── __init__.py
│   │   ├── amapi_client.py      # AMAPI 클라이언트 래퍼 (핵심)
│   │   ├── enterprise_service.py  # Enterprise 비즈니스 로직
│   │   ├── policy_service.py    # Policy 비즈니스 로직
│   │   ├── enrollment_service.py  # Enrollment 비즈니스 로직
│   │   ├── device_service.py    # Device 비즈니스 로직
│   │   └── pubsub_service.py    # Pub/Sub 구독자 (선택)
│   └── utils/
│       ├── __init__.py
│       ├── qr_generator.py      # QR 코드 생성 유틸리티
│       └── errors.py            # 커스텀 에러 클래스 및 핸들러
├── migrations/                  # Alembic 마이그레이션 (flask db init으로 생성)
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # pytest 픽스처
│   ├── test_enterprise.py
│   ├── test_policy.py
│   ├── test_enrollment.py
│   └── test_device.py
├── secrets/                     # 서비스 계정 키 (Git 제외)
│   └── .gitkeep
├── .env                         # 환경변수 (Git 제외)
├── .env.example                 # 환경변수 템플릿 (Git 포함)
├── .gitignore
├── requirements.txt             # Python 의존성
├── Dockerfile                   # 컨테이너 빌드
├── docker-compose.yml           # 로컬 개발용 오케스트레이션
├── docker-compose.prod.yml      # 프로덕션용 오케스트레이션
└── run.py                       # 진입점
```

### 2.2 requirements.txt

```txt
# ──────────────────────────────────
# 웹 프레임워크
# ──────────────────────────────────
Flask==3.1.0
flask-cors==5.0.0
flask-restx==1.3.0
gunicorn==23.0.0

# ──────────────────────────────────
# Google API 클라이언트
# ──────────────────────────────────
google-api-python-client==2.159.0
google-auth==2.37.0
google-auth-oauthlib==1.2.1
google-cloud-pubsub==2.28.0       # Pub/Sub 이벤트 수신 (선택)

# ──────────────────────────────────
# 데이터베이스
# ──────────────────────────────────
SQLAlchemy==2.0.36
Flask-SQLAlchemy==3.1.1
Flask-Migrate==4.0.7
psycopg2-binary==2.9.10           # PostgreSQL 드라이버 (운영용)

# ──────────────────────────────────
# QR 코드 생성
# ──────────────────────────────────
qrcode[pil]==8.0

# ──────────────────────────────────
# 유틸리티
# ──────────────────────────────────
python-dotenv==1.0.1
requests==2.32.3
marshmallow==3.23.2                # 직렬화/검증
```

### 2.3 .env.example

```env
# ──────────────────────────────────
# Flask 설정
# ──────────────────────────────────
FLASK_APP=run.py
FLASK_DEBUG=1                      # 0 (production) | 1 (development)
APP_ENV=development                # development | production | testing
SECRET_KEY=change-me-in-production-use-random-string

# ──────────────────────────────────
# Google Cloud 설정
# ──────────────────────────────────
GCP_PROJECT_ID=android-device-policy-123456
SERVICE_ACCOUNT_KEY_PATH=./secrets/service-account-key.json

# ──────────────────────────────────
# Enterprise (Phase 1에서 생성한 값)
# ──────────────────────────────────
ENTERPRISE_NAME=enterprises/LC0xxxxx

# ──────────────────────────────────
# 데이터베이스
# ──────────────────────────────────
# 개발: SQLite
DATABASE_URL=sqlite:///emm_dev.db
# 운영: PostgreSQL (Docker Compose에서는 아래 사용)
# DATABASE_URL=postgresql://emm:emm_password@localhost:5432/emm_db

# ──────────────────────────────────
# Pub/Sub (선택 - Phase 1에서 설정한 경우)
# ──────────────────────────────────
PUBSUB_TOPIC=projects/android-device-policy-123456/topics/amapi-notifications
PUBSUB_SUBSCRIPTION=projects/android-device-policy-123456/subscriptions/amapi-notifications-sub

# ──────────────────────────────────
# 서버 설정
# ──────────────────────────────────
HOST=0.0.0.0
PORT=5000
```

### 2.4 .gitignore

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo
*.egg-info/
dist/
build/
venv/
.venv/

# 환경변수
.env

# 서비스 계정 키 (절대 커밋하지 않는다)
secrets/*.json
service-account-key*.json

# 데이터베이스
*.db
*.sqlite3

# IDE
.idea/
.vscode/
*.swp

# Docker
docker-compose.override.yml

# OS
.DS_Store
Thumbs.db
```

### 2.5 Flask 앱 팩토리

```python
# app/__init__.py
from flask import Flask
from flask_cors import CORS
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
from app.config import config_by_name
import os
import logging

db = SQLAlchemy()
migrate = Migrate()


def create_app(config_name=None):
    """Flask 애플리케이션 팩토리

    Args:
        config_name: 설정 이름 ('development', 'production', 'testing')
                     None이면 APP_ENV 환경변수를 사용한다.

    Returns:
        Flask 앱 인스턴스
    """
    if config_name is None:
        config_name = os.environ.get('APP_ENV', 'development')

    app = Flask(__name__)
    app.config.from_object(config_by_name[config_name])

    # 로깅 설정
    logging.basicConfig(
        level=logging.DEBUG if app.config['DEBUG'] else logging.INFO,
        format='%(asctime)s [%(levelname)s] %(name)s: %(message)s',
    )

    # 확장 초기화
    db.init_app(app)
    migrate.init_app(app, db)
    CORS(app, resources={
        r"/api/*": {
            "origins": "*",
            "methods": ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
            "allow_headers": ["Content-Type", "Authorization"],
        }
    })

    # 모델 임포트 (마이그레이션 감지용)
    from app.models import enterprise, policy, enrollment_token, device  # noqa: F401

    # 블루프린트 등록
    from app.routes.enterprise import enterprise_bp
    from app.routes.policy import policy_bp
    from app.routes.enrollment import enrollment_bp
    from app.routes.device import device_bp
    from app.routes.qrcode_routes import qrcode_bp

    app.register_blueprint(enterprise_bp, url_prefix='/api/enterprises')
    app.register_blueprint(policy_bp, url_prefix='/api/policies')
    app.register_blueprint(enrollment_bp, url_prefix='/api/enrollment-tokens')
    app.register_blueprint(device_bp, url_prefix='/api/devices')
    app.register_blueprint(qrcode_bp, url_prefix='/api/enrollment-tokens')

    # 에러 핸들러 등록
    from app.utils.errors import register_error_handlers
    register_error_handlers(app)

    # 상태 확인 엔드포인트
    @app.route('/health')
    def health_check():
        return {'status': 'ok', 'service': 'emm-server'}, 200

    return app
```

### 2.6 설정 파일

```python
# app/config.py
import os
from dotenv import load_dotenv

load_dotenv()


class Config:
    """기본 설정 (공통)"""
    SECRET_KEY = os.environ.get('SECRET_KEY', 'dev-secret-key')
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL', 'sqlite:///emm.db')
    SQLALCHEMY_TRACK_MODIFICATIONS = False

    # Google Cloud
    GCP_PROJECT_ID = os.environ.get('GCP_PROJECT_ID')
    SERVICE_ACCOUNT_KEY_PATH = os.environ.get('SERVICE_ACCOUNT_KEY_PATH')
    ENTERPRISE_NAME = os.environ.get('ENTERPRISE_NAME')

    # Pub/Sub
    PUBSUB_TOPIC = os.environ.get('PUBSUB_TOPIC')
    PUBSUB_SUBSCRIPTION = os.environ.get('PUBSUB_SUBSCRIPTION')

    # 서버
    HOST = os.environ.get('HOST', '0.0.0.0')
    PORT = int(os.environ.get('PORT', 5000))


class DevelopmentConfig(Config):
    """개발 환경 설정"""
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = os.environ.get(
        'DATABASE_URL', 'sqlite:///emm_dev.db'
    )
    # SQLite에서 FK 제약조건 활성화
    SQLALCHEMY_ENGINE_OPTIONS = {
        'connect_args': {'check_same_thread': False},
    }


class ProductionConfig(Config):
    """운영 환경 설정"""
    DEBUG = False
    SQLALCHEMY_DATABASE_URI = os.environ.get(
        'DATABASE_URL', 'postgresql://emm:emm_password@db:5432/emm_db'
    )
    # PostgreSQL 커넥션 풀 설정
    SQLALCHEMY_ENGINE_OPTIONS = {
        'pool_size': 10,
        'pool_recycle': 3600,
        'pool_pre_ping': True,
        'max_overflow': 20,
    }


class TestingConfig(Config):
    """테스트 환경 설정"""
    TESTING = True
    DEBUG = True
    SQLALCHEMY_DATABASE_URI = 'sqlite:///emm_test.db'


config_by_name = {
    'development': DevelopmentConfig,
    'production': ProductionConfig,
    'testing': TestingConfig,
}
```

### 2.7 진입점

```python
# run.py
import os
from app import create_app, db

app = create_app()

if __name__ == '__main__':
    # 개발 환경에서 자동으로 테이블 생성
    with app.app_context():
        db.create_all()

    app.run(
        host=os.environ.get('HOST', '0.0.0.0'),
        port=int(os.environ.get('PORT', 5000)),
        debug=True,
    )
```

### 2.8 Node.js 대안 - package.json

```json
{
  "name": "emm-server",
  "version": "1.0.0",
  "description": "Android MDM EMM Backend Server using AMAPI",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "test": "jest --coverage"
  },
  "dependencies": {
    "express": "^4.21.0",
    "cors": "^2.8.5",
    "helmet": "^8.0.0",
    "googleapis": "^144.0.0",
    "google-auth-library": "^9.14.0",
    "@google-cloud/pubsub": "^4.9.0",
    "qrcode": "^1.5.4",
    "better-sqlite3": "^11.6.0",
    "dotenv": "^16.4.7",
    "express-validator": "^7.2.0",
    "morgan": "^1.10.0"
  },
  "devDependencies": {
    "nodemon": "^3.1.7",
    "jest": "^29.7.0"
  }
}
```

### 2.9 초기 실행 절차

```bash
# 1. 프로젝트 디렉토리 생성
mkdir emm-server && cd emm-server

# 2. 가상환경 생성 및 활성화
python3 -m venv venv
source venv/bin/activate    # macOS/Linux
# venv\Scripts\activate     # Windows

# 3. 의존성 설치
pip install -r requirements.txt

# 4. 환경변수 설정
cp .env.example .env
# .env 파일을 열어 실제 값 입력

# 5. 서비스 계정 키 배치
mkdir -p secrets
cp /path/to/your-service-account-key.json secrets/service-account-key.json

# 6. DB 마이그레이션 초기화
flask db init
flask db migrate -m "initial migration"
flask db upgrade

# 7. 개발 서버 실행
python run.py

# 8. 확인
curl http://localhost:5000/health
# 응답: {"status": "ok", "service": "emm-server"}
```

---

## 3. AMAPI 클라이언트 래퍼

### 3.1 설계 원칙

AMAPI 클라이언트 래퍼는 다음 원칙에 따라 설계한다:

- **싱글톤 패턴**: Google API 서비스 인스턴스를 재사용하여 인증 오버헤드를 최소화
- **자동 재시도**: HTTP 429(Rate Limit), 500, 502, 503, 504 에러 시 지수 백오프로 재시도
- **일관된 에러 핸들링**: Google API 에러를 애플리케이션 에러로 변환
- **로깅**: 모든 API 호출과 에러를 로깅하여 디버깅 용이

### 3.2 전체 클라이언트 구현

```python
# app/services/amapi_client.py
import time
import logging
from functools import wraps
from google.oauth2 import service_account
from googleapiclient.discovery import build
from googleapiclient.errors import HttpError
from flask import current_app

logger = logging.getLogger(__name__)

# ─────────────────────────────────────────────
# 재시도 설정
# ─────────────────────────────────────────────
RETRYABLE_STATUS_CODES = [429, 500, 502, 503, 504]
MAX_RETRIES = 3
INITIAL_BACKOFF = 1  # 초


def retry_on_error(max_retries=MAX_RETRIES, initial_backoff=INITIAL_BACKOFF):
    """지수 백오프를 사용한 재시도 데코레이터

    재시도 가능한 HTTP 상태 코드(429, 5xx)에 대해 자동으로 재시도한다.
    각 재시도 사이에 지수적으로 증가하는 대기 시간을 둔다.

    Args:
        max_retries: 최대 재시도 횟수 (기본 3)
        initial_backoff: 최초 대기 시간(초) (기본 1)

    동작:
        - 1차 재시도: 1초 대기
        - 2차 재시도: 2초 대기
        - 3차 재시도: 4초 대기
        - 이후 최종 예외 발생
    """
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            backoff = initial_backoff
            last_exception = None

            for attempt in range(max_retries + 1):
                try:
                    return func(*args, **kwargs)
                except HttpError as e:
                    last_exception = e
                    status_code = e.resp.status

                    if status_code not in RETRYABLE_STATUS_CODES:
                        logger.error(
                            f"비재시도 오류 (HTTP {status_code}): {e.content}"
                        )
                        raise

                    if attempt < max_retries:
                        wait_time = backoff * (2 ** attempt)
                        logger.warning(
                            f"[{func.__name__}] 재시도 {attempt + 1}/{max_retries} "
                            f"(HTTP {status_code}), {wait_time}초 대기"
                        )
                        time.sleep(wait_time)
                    else:
                        logger.error(
                            f"[{func.__name__}] 최대 재시도 횟수 초과: {e.content}"
                        )
                        raise
                except Exception as e:
                    logger.error(f"[{func.__name__}] 예상치 못한 오류: {str(e)}")
                    raise

            raise last_exception
        return wrapper
    return decorator


class AMAPIClient:
    """Android Management API 클라이언트 래퍼

    싱글톤 패턴으로 구현하여 서비스 인스턴스를 재사용한다.
    인증, 재시도, 에러 핸들링을 캡슐화한다.

    사용법:
        amapi = AMAPIClient()

        # 정책 생성
        policy = amapi.create_or_update_policy('kiosk-mode', {
            'kioskCustomLauncherEnabled': True,
            'applications': [...]
        })

        # 기기 목록 조회
        devices = amapi.list_devices()

        # Enrollment Token 생성
        token = amapi.create_enrollment_token('default-policy')
    """

    _instance = None
    _service = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def _get_service(self):
        """AMAPI 서비스 인스턴스를 반환 (lazy initialization)

        서비스 계정 JSON 키 파일을 사용하여 인증하고,
        Android Management API v1 서비스 인스턴스를 생성한다.
        한 번 생성된 인스턴스는 이후 호출에서 재사용된다.
        """
        if self._service is None:
            key_path = current_app.config['SERVICE_ACCOUNT_KEY_PATH']
            credentials = service_account.Credentials.from_service_account_file(
                key_path,
                scopes=['https://www.googleapis.com/auth/androidmanagement']
            )
            self._service = build(
                'androidmanagement', 'v1',
                credentials=credentials,
                cache_discovery=False  # 멀티스레드 환경에서 파일 캐시 경합 방지
            )
            logger.info("AMAPI 서비스 인스턴스 생성 완료")
        return self._service

    @property
    def service(self):
        """Google API 서비스 인스턴스"""
        return self._get_service()

    @property
    def enterprise_name(self):
        """현재 Enterprise 이름 (예: enterprises/LC0xxxxx)"""
        return current_app.config['ENTERPRISE_NAME']

    @property
    def project_id(self):
        """GCP 프로젝트 ID"""
        return current_app.config['GCP_PROJECT_ID']

    # ═════════════════════════════════════════════
    # Enterprise 관련 메서드
    # ═════════════════════════════════════════════

    @retry_on_error()
    def create_signup_url(self, callback_url):
        """Enterprise 등록을 위한 Signup URL 생성

        관리자가 이 URL에 접속하여 동의하면 enterpriseToken이 발급된다.

        Args:
            callback_url: 관리자 동의 후 리다이렉트될 URL

        Returns:
            dict: {'url': 'https://enterprise.google.com/signup/...', 'name': 'signupUrls/C...'}
        """
        logger.info(f"Signup URL 생성 요청 (callback: {callback_url})")
        return self.service.signupUrls().create(
            projectId=self.project_id,
            callbackUrl=callback_url
        ).execute()

    @retry_on_error()
    def create_enterprise(self, display_name, signup_url_name,
                          enterprise_token, pubsub_topic=None):
        """Enterprise 생성

        Signup URL을 통해 받은 token으로 Enterprise를 최종 생성한다.

        Args:
            display_name: Enterprise 표시 이름
            signup_url_name: signupUrls().create()에서 받은 name
            enterprise_token: 관리자 동의 콜백에서 받은 토큰
            pubsub_topic: Pub/Sub 토픽 (선택)

        Returns:
            dict: 생성된 Enterprise 정보 {'name': 'enterprises/LC0xxx', ...}
        """
        body = {'enterpriseDisplayName': display_name}
        if pubsub_topic:
            body['pubsubTopic'] = pubsub_topic

        logger.info(f"Enterprise 생성 요청: {display_name}")
        return self.service.enterprises().create(
            body=body,
            projectId=self.project_id,
            signupUrlName=signup_url_name,
            enterpriseToken=enterprise_token
        ).execute()

    @retry_on_error()
    def get_enterprise(self):
        """현재 Enterprise 정보 조회

        Returns:
            dict: Enterprise 상세 정보
        """
        return self.service.enterprises().get(
            name=self.enterprise_name
        ).execute()

    # ═════════════════════════════════════════════
    # Policy 관련 메서드
    # ═════════════════════════════════════════════

    @retry_on_error()
    def create_or_update_policy(self, policy_id, policy_body):
        """정책 생성 또는 업데이트

        AMAPI의 policies.patch는 upsert 동작을 한다.
        - policy_id가 존재하지 않으면 새로 생성
        - policy_id가 이미 존재하면 전체 업데이트

        Args:
            policy_id: 정책 식별자 (예: 'default-policy', 'kiosk-mode')
            policy_body: 정책 JSON 본문 (dict)

        Returns:
            dict: AMAPI에 저장된 정책 전체 (name, version 포함)
        """
        policy_name = f"{self.enterprise_name}/policies/{policy_id}"
        logger.info(f"정책 생성/업데이트: {policy_name}")
        return self.service.enterprises().policies().patch(
            name=policy_name,
            body=policy_body
        ).execute()

    @retry_on_error()
    def patch_policy(self, policy_id, policy_body, update_mask):
        """정책 부분 업데이트 (특정 필드만 수정)

        update_mask를 사용하여 변경하려는 필드만 지정할 수 있다.
        지정하지 않은 필드는 기존 값이 유지된다.

        Args:
            policy_id: 정책 식별자
            policy_body: 변경할 필드만 포함한 JSON (dict)
            update_mask: 쉼표로 구분된 필드 경로 (예: 'applications,passwordRequirements')

        Returns:
            dict: 업데이트된 정책 전체
        """
        policy_name = f"{self.enterprise_name}/policies/{policy_id}"
        logger.info(f"정책 부분 업데이트: {policy_name}, mask: {update_mask}")
        return self.service.enterprises().policies().patch(
            name=policy_name,
            body=policy_body,
            updateMask=update_mask
        ).execute()

    @retry_on_error()
    def get_policy(self, policy_id):
        """정책 조회

        Args:
            policy_id: 정책 식별자

        Returns:
            dict: 정책 상세 정보
        """
        policy_name = f"{self.enterprise_name}/policies/{policy_id}"
        return self.service.enterprises().policies().get(
            name=policy_name
        ).execute()

    @retry_on_error()
    def list_policies(self, page_size=100, page_token=None):
        """정책 목록 조회

        Args:
            page_size: 한 페이지당 결과 수 (최대 100)
            page_token: 다음 페이지 토큰

        Returns:
            dict: {'policies': [...], 'nextPageToken': '...'}
        """
        return self.service.enterprises().policies().list(
            parent=self.enterprise_name,
            pageSize=page_size,
            pageToken=page_token
        ).execute()

    @retry_on_error()
    def delete_policy(self, policy_id):
        """정책 삭제

        주의: 해당 정책을 사용 중인 기기가 있으면 삭제할 수 없다.

        Args:
            policy_id: 정책 식별자

        Returns:
            dict: 빈 dict (성공 시)
        """
        policy_name = f"{self.enterprise_name}/policies/{policy_id}"
        logger.info(f"정책 삭제: {policy_name}")
        return self.service.enterprises().policies().delete(
            name=policy_name
        ).execute()

    # ═════════════════════════════════════════════
    # Enrollment Token 관련 메서드
    # ═════════════════════════════════════════════

    @retry_on_error()
    def create_enrollment_token(self, policy_id, duration='3600s',
                                 one_time_only=False,
                                 allow_personal_usage='PERSONAL_USAGE_DISALLOWED',
                                 additional_data=None):
        """Enrollment Token 생성

        생성된 토큰으로 QR 코드를 만들어 기기를 프로비저닝할 수 있다.

        Args:
            policy_id: 적용할 정책의 ID (예: 'default-policy')
            duration: 토큰 유효기간 (예: '3600s' = 1시간, '86400s' = 24시간)
            one_time_only: True이면 1회만 사용 가능
            allow_personal_usage: 개인 사용 허용 여부
                - 'PERSONAL_USAGE_ALLOWED': 개인 사용 허용 (BYOD)
                - 'PERSONAL_USAGE_DISALLOWED': 개인 사용 불허 (회사 소유)
            additional_data: 커스텀 데이터 (최대 1024자, 기기 식별 등에 활용)

        Returns:
            dict: {
                'name': 'enterprises/.../enrollmentTokens/...',
                'value': '토큰값',
                'qrCode': 'QR JSON 문자열',
                'expirationTimestamp': '...',
                ...
            }
        """
        body = {
            'policyName': f"{self.enterprise_name}/policies/{policy_id}",
            'duration': duration,
            'oneTimeOnly': one_time_only,
            'allowPersonalUsage': allow_personal_usage,
        }
        if additional_data:
            body['additionalData'] = additional_data

        logger.info(
            f"Enrollment Token 생성: policy={policy_id}, "
            f"duration={duration}, oneTimeOnly={one_time_only}"
        )
        return self.service.enterprises().enrollmentTokens().create(
            parent=self.enterprise_name,
            body=body
        ).execute()

    @retry_on_error()
    def delete_enrollment_token(self, token_name):
        """Enrollment Token 삭제 (무효화)

        이미 발급된 QR 코드가 더 이상 사용되지 않도록 토큰을 무효화한다.

        Args:
            token_name: AMAPI 토큰의 전체 이름
                        (예: enterprises/LC0xxx/enrollmentTokens/xxxxx)

        Returns:
            dict: 빈 dict (성공 시)
        """
        logger.info(f"Enrollment Token 삭제: {token_name}")
        return self.service.enterprises().enrollmentTokens().delete(
            name=token_name
        ).execute()

    # ═════════════════════════════════════════════
    # Device 관련 메서드
    # ═════════════════════════════════════════════

    @retry_on_error()
    def list_devices(self, page_size=100, page_token=None):
        """기기 목록 조회

        Args:
            page_size: 한 페이지당 결과 수 (최대 100)
            page_token: 다음 페이지 토큰

        Returns:
            dict: {'devices': [...], 'nextPageToken': '...'}
        """
        return self.service.enterprises().devices().list(
            parent=self.enterprise_name,
            pageSize=page_size,
            pageToken=page_token
        ).execute()

    @retry_on_error()
    def get_device(self, device_name):
        """기기 상세 정보 조회

        Args:
            device_name: AMAPI 기기 이름 (예: enterprises/LC0xxx/devices/xxxxx)

        Returns:
            dict: 기기 상세 정보 (hardwareInfo, softwareInfo, state 등)
        """
        return self.service.enterprises().devices().get(
            name=device_name
        ).execute()

    @retry_on_error()
    def update_device(self, device_name, update_body, update_mask=None):
        """기기 정보 업데이트 (정책 변경 등)

        Args:
            device_name: AMAPI 기기 이름
            update_body: 업데이트할 필드 (예: {'policyName': 'enterprises/.../policies/...'})
            update_mask: 업데이트할 필드 마스크 (예: 'policyName')

        Returns:
            dict: 업데이트된 기기 정보
        """
        kwargs = {
            'name': device_name,
            'body': update_body,
        }
        if update_mask:
            kwargs['updateMask'] = update_mask

        logger.info(f"기기 업데이트: {device_name}, mask: {update_mask}")
        return self.service.enterprises().devices().patch(**kwargs).execute()

    @retry_on_error()
    def issue_device_command(self, device_name, command_body):
        """기기에 명령 전송

        Args:
            device_name: AMAPI 기기 이름
            command_body: 명령 본문
                - 잠금: {'type': 'LOCK'}
                - 재부팅: {'type': 'REBOOT'}
                - 비밀번호 초기화: {'type': 'RESET_PASSWORD', 'newPassword': '...'}
                - 초기화: {'type': 'WIPE'}

        Returns:
            dict: Operation 정보 (명령 실행 상태)
        """
        logger.info(
            f"기기 명령 전송: {device_name}, type={command_body.get('type')}"
        )
        return self.service.enterprises().devices().issueCommand(
            name=device_name,
            body=command_body
        ).execute()

    @retry_on_error()
    def delete_device(self, device_name, wipe_data_flags=None):
        """기기 삭제 (등록 해제)

        기기를 Enterprise에서 해제한다. wipe_data_flags를 지정하면
        기기 데이터도 함께 삭제할 수 있다.

        Args:
            device_name: AMAPI 기기 이름
            wipe_data_flags: 초기화 옵션 (리스트)
                - 'WIPE_EXTERNAL_STORAGE': 외부 저장소도 삭제
                - 'PRESERVE_RESET_PROTECTION_DATA': FRP 데이터 보존

        Returns:
            dict: 빈 dict (성공 시)
        """
        kwargs = {'name': device_name}
        if wipe_data_flags:
            kwargs['wipeDataFlags'] = wipe_data_flags

        logger.info(f"기기 삭제: {device_name}")
        return self.service.enterprises().devices().delete(**kwargs).execute()
```

### 3.3 에러 핸들러

```python
# app/utils/errors.py
from flask import jsonify
from googleapiclient.errors import HttpError
import logging

logger = logging.getLogger(__name__)


class APIError(Exception):
    """커스텀 API 에러

    라우트에서 raise하면 자동으로 JSON 응답으로 변환된다.

    사용법:
        raise APIError('policy_id는 필수입니다.', 400)
        raise APIError('권한이 없습니다.', 403, payload={'required_role': 'admin'})
    """
    def __init__(self, message, status_code=400, payload=None):
        super().__init__()
        self.message = message
        self.status_code = status_code
        self.payload = payload

    def to_dict(self):
        rv = dict(self.payload or ())
        rv['error'] = self.message
        rv['status_code'] = self.status_code
        return rv


def register_error_handlers(app):
    """Flask 앱에 에러 핸들러 등록"""

    @app.errorhandler(APIError)
    def handle_api_error(error):
        response = jsonify(error.to_dict())
        response.status_code = error.status_code
        return response

    @app.errorhandler(HttpError)
    def handle_google_api_error(error):
        """Google API 에러를 클라이언트 친화적 메시지로 변환"""
        status_code = error.resp.status
        error_detail = (
            error._get_reason()
            if hasattr(error, '_get_reason')
            else str(error)
        )

        logger.error(f"Google API 오류 (HTTP {status_code}): {error_detail}")

        # 상태 코드별 한국어 메시지 매핑
        error_messages = {
            400: '잘못된 요청입니다. 파라미터를 확인해 주세요.',
            401: '인증에 실패했습니다. 서비스 계정 키를 확인해 주세요.',
            403: '권한이 없습니다. 서비스 계정의 IAM 역할을 확인해 주세요.',
            404: '요청한 리소스를 찾을 수 없습니다.',
            409: '리소스 충돌이 발생했습니다. (이미 존재하는 리소스)',
            429: '요청 한도를 초과했습니다. 잠시 후 다시 시도해 주세요.',
            500: 'Google API 내부 오류입니다. 잠시 후 재시도해 주세요.',
        }

        message = error_messages.get(
            status_code, f'Google API 오류: {error_detail}'
        )

        response = jsonify({
            'error': message,
            'status_code': status_code,
            'detail': error_detail,
        })
        response.status_code = status_code
        return response

    @app.errorhandler(404)
    def not_found(error):
        return jsonify({'error': '엔드포인트를 찾을 수 없습니다.'}), 404

    @app.errorhandler(405)
    def method_not_allowed(error):
        return jsonify({'error': '허용되지 않는 HTTP 메서드입니다.'}), 405

    @app.errorhandler(500)
    def internal_error(error):
        logger.error(f"내부 서버 오류: {str(error)}")
        return jsonify({'error': '내부 서버 오류가 발생했습니다.'}), 500
```

### 3.4 Node.js 대안 - AMAPI 클라이언트

```javascript
// src/services/amapiClient.js
const { google } = require('googleapis');
const { GoogleAuth } = require('google-auth-library');

class AMAPIClient {
  constructor() {
    this.service = null;
  }

  async getService() {
    if (!this.service) {
      const auth = new GoogleAuth({
        keyFile: process.env.SERVICE_ACCOUNT_KEY_PATH,
        scopes: ['https://www.googleapis.com/auth/androidmanagement'],
      });
      this.service = google.androidmanagement({ version: 'v1', auth });
    }
    return this.service;
  }

  get enterpriseName() {
    return process.env.ENTERPRISE_NAME;
  }

  // 재시도 래퍼
  async withRetry(fn, maxRetries = 3) {
    let lastError;
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        return await fn();
      } catch (err) {
        lastError = err;
        const status = err.response?.status || err.code;
        if ([429, 500, 502, 503, 504].includes(status) && attempt < maxRetries) {
          const wait = 1000 * Math.pow(2, attempt);
          console.warn(`Retry ${attempt + 1}/${maxRetries} after ${wait}ms (HTTP ${status})`);
          await new Promise(r => setTimeout(r, wait));
        } else {
          throw err;
        }
      }
    }
    throw lastError;
  }

  async createEnrollmentToken(policyId, duration = '3600s') {
    const svc = await this.getService();
    return this.withRetry(async () => {
      const res = await svc.enterprises.enrollmentTokens.create({
        parent: this.enterpriseName,
        requestBody: {
          policyName: `${this.enterpriseName}/policies/${policyId}`,
          duration,
          allowPersonalUsage: 'PERSONAL_USAGE_DISALLOWED',
        },
      });
      return res.data;
    });
  }

  async listDevices(pageSize = 100, pageToken = null) {
    const svc = await this.getService();
    return this.withRetry(async () => {
      const res = await svc.enterprises.devices.list({
        parent: this.enterpriseName,
        pageSize,
        pageToken,
      });
      return res.data;
    });
  }

  async issueCommand(deviceName, commandBody) {
    const svc = await this.getService();
    return this.withRetry(async () => {
      const res = await svc.enterprises.devices.issueCommand({
        name: deviceName,
        requestBody: commandBody,
      });
      return res.data;
    });
  }

  // ... 나머지 메서드도 동일한 패턴
}

module.exports = new AMAPIClient();
```

---

## 4. 데이터베이스 설계

### 4.1 설계 원칙

AMAPI는 Google 서버에 모든 데이터를 저장하지만, EMM 서버 자체적으로도 메타데이터를 관리해야 한다.

**로컬 DB가 필요한 이유:**

| 목적 | 설명 |
|---|---|
| API 호출 횟수 절감 | AMAPI 쿼터를 절약하기 위한 캐싱 |
| 로컬 검색/필터링 | 태그, 그룹, 메모 등 커스텀 필드로 검색 |
| 커스텀 메타데이터 | AMAPI에 없는 비즈니스 정보(팀, 위치, 사용자 등) 저장 |
| 감사 로그 | 누가 언제 어떤 조작을 했는지 기록 |
| 오프라인 조회 | Google API 장애 시에도 최근 캐시 데이터 조회 가능 |

### 4.2 ER 다이어그램

```
┌─────────────────────┐       ┌─────────────────────┐
│    enterprises      │       │      policies        │
├─────────────────────┤       ├─────────────────────┤
│ id (PK)             │──┐    │ id (PK)             │
│ enterprise_name (UQ)│  │    │ policy_name (UQ)    │
│ display_name        │  │    │ policy_id           │
│ project_id          │  │    │ display_name        │
│ pubsub_topic        │  │    │ description         │
│ signup_url_name     │  ├───>│ enterprise_id (FK)  │
│ created_at          │  │    │ policy_json         │
│ updated_at          │  │    │ is_active           │
└─────────────────────┘  │    │ created_at          │
                         │    │ updated_at          │
                         │    └──────────┬──────────┘
                         │               │ 1:N
                         │    ┌──────────▼──────────┐
                         │    │  enrollment_tokens   │
                         │    ├─────────────────────┤
                         │    │ id (PK)             │
                         │    │ token_name (UQ)     │
                         │    │ token_value         │
                         │    │ policy_id (FK)      │
                         │    │ qr_payload          │
                         │    │ duration_seconds    │
                         │    │ expires_at          │
                         │    │ one_time_only       │
                         │    │ allow_personal_usage│
                         │    │ is_active           │
                         │    │ use_count           │
                         │    │ label               │
                         │    │ created_at          │
                         │    └─────────────────────┘
                         │
                         │    ┌─────────────────────┐
                         │    │      devices         │
                         │    ├─────────────────────┤
                         │    │ id (PK)             │
                         │    │ device_name (UQ)    │
                         └───>│ enterprise_id (FK)  │
                              │ hardware_model      │
                              │ hardware_manufacturer│
                              │ serial_number       │
                              │ imei                │
                              │ android_version     │
                              │ api_level           │
                              │ build_number        │
                              │ state               │
                              │ policy_compliant    │
                              │ applied_policy_name │
                              │ applied_policy_ver  │
                              │ wifi_mac_address    │
                              │ enrollment_time     │
                              │ last_status_report  │
                              │ last_policy_sync    │
                              │ tags (JSON)         │
                              │ notes               │
                              │ group_name          │
                              │ raw_data (JSON)     │
                              │ created_at          │
                              │ updated_at          │
                              └─────────────────────┘
```

### 4.3 SQLAlchemy 모델

#### Enterprise 모델

```python
# app/models/enterprise.py
from app import db
from datetime import datetime, timezone


class Enterprise(db.Model):
    __tablename__ = 'enterprises'

    id = db.Column(db.Integer, primary_key=True)
    # AMAPI enterprise name (예: enterprises/LC0xxxxx)
    enterprise_name = db.Column(db.String(255), unique=True, nullable=False)
    display_name = db.Column(db.String(255), nullable=False)
    project_id = db.Column(db.String(255), nullable=False)
    pubsub_topic = db.Column(db.String(500), nullable=True)
    signup_url_name = db.Column(db.String(500), nullable=True)
    created_at = db.Column(
        db.DateTime, default=lambda: datetime.now(timezone.utc)
    )
    updated_at = db.Column(
        db.DateTime,
        default=lambda: datetime.now(timezone.utc),
        onupdate=lambda: datetime.now(timezone.utc)
    )

    # 관계
    policies = db.relationship('Policy', backref='enterprise', lazy=True)
    devices = db.relationship('Device', backref='enterprise', lazy=True)

    def to_dict(self):
        return {
            'id': self.id,
            'enterprise_name': self.enterprise_name,
            'display_name': self.display_name,
            'project_id': self.project_id,
            'pubsub_topic': self.pubsub_topic,
            'created_at': self.created_at.isoformat() if self.created_at else None,
            'updated_at': self.updated_at.isoformat() if self.updated_at else None,
        }
```

#### Policy 모델

```python
# app/models/policy.py
from app import db
from datetime import datetime, timezone
import json


class Policy(db.Model):
    __tablename__ = 'policies'

    id = db.Column(db.Integer, primary_key=True)
    # AMAPI policy name (예: enterprises/LC0xxx/policies/default-policy)
    policy_name = db.Column(db.String(500), unique=True, nullable=False)
    # 정책 ID만 별도 저장 (예: "default-policy")
    policy_id = db.Column(db.String(255), nullable=False, index=True)
    display_name = db.Column(db.String(255), nullable=True)
    description = db.Column(db.Text, nullable=True)
    # 정책 본문을 JSON 텍스트로 저장
    policy_json = db.Column(db.Text, nullable=False)
    enterprise_id = db.Column(
        db.Integer, db.ForeignKey('enterprises.id'), nullable=False
    )
    is_active = db.Column(db.Boolean, default=True)
    created_at = db.Column(
        db.DateTime, default=lambda: datetime.now(timezone.utc)
    )
    updated_at = db.Column(
        db.DateTime,
        default=lambda: datetime.now(timezone.utc),
        onupdate=lambda: datetime.now(timezone.utc)
    )

    # 관계
    enrollment_tokens = db.relationship(
        'EnrollmentToken', backref='policy', lazy=True
    )

    def get_policy_body(self):
        """저장된 JSON 문자열을 dict로 반환"""
        return json.loads(self.policy_json)

    def set_policy_body(self, body):
        """dict를 JSON 문자열로 변환하여 저장"""
        self.policy_json = json.dumps(body, ensure_ascii=False)

    def to_dict(self):
        return {
            'id': self.id,
            'policy_name': self.policy_name,
            'policy_id': self.policy_id,
            'display_name': self.display_name,
            'description': self.description,
            'policy_body': self.get_policy_body(),
            'is_active': self.is_active,
            'created_at': self.created_at.isoformat() if self.created_at else None,
            'updated_at': self.updated_at.isoformat() if self.updated_at else None,
        }
```

#### EnrollmentToken 모델

```python
# app/models/enrollment_token.py
from app import db
from datetime import datetime, timezone


class EnrollmentToken(db.Model):
    __tablename__ = 'enrollment_tokens'

    id = db.Column(db.Integer, primary_key=True)
    # AMAPI token name (예: enterprises/LC0xxx/enrollmentTokens/xxxxx)
    token_name = db.Column(db.String(500), unique=True, nullable=False)
    # 실제 토큰 값 (QR 코드에 포함됨)
    token_value = db.Column(db.String(500), nullable=False)
    policy_id = db.Column(
        db.Integer, db.ForeignKey('policies.id'), nullable=False
    )
    # QR 코드에 인코딩될 JSON payload
    qr_payload = db.Column(db.Text, nullable=True)
    # 유효기간 (초 단위)
    duration_seconds = db.Column(db.Integer, default=3600)
    expires_at = db.Column(db.DateTime, nullable=True)
    one_time_only = db.Column(db.Boolean, default=False)
    allow_personal_usage = db.Column(
        db.String(50), default='PERSONAL_USAGE_DISALLOWED'
    )
    # 상태 관리
    is_active = db.Column(db.Boolean, default=True)
    use_count = db.Column(db.Integer, default=0)
    # 사용자가 붙이는 식별 라벨 (예: "2층 사무실용", "행사장 키오스크")
    label = db.Column(db.String(255), nullable=True)
    created_at = db.Column(
        db.DateTime, default=lambda: datetime.now(timezone.utc)
    )

    def to_dict(self):
        return {
            'id': self.id,
            'token_name': self.token_name,
            'token_value': self.token_value,
            'policy_id': self.policy_id,
            'duration_seconds': self.duration_seconds,
            'expires_at': self.expires_at.isoformat() if self.expires_at else None,
            'one_time_only': self.one_time_only,
            'allow_personal_usage': self.allow_personal_usage,
            'is_active': self.is_active,
            'use_count': self.use_count,
            'label': self.label,
            'created_at': self.created_at.isoformat() if self.created_at else None,
        }
```

#### Device 모델

```python
# app/models/device.py
from app import db
from datetime import datetime, timezone
import json


class Device(db.Model):
    __tablename__ = 'devices'

    id = db.Column(db.Integer, primary_key=True)
    # AMAPI device name (예: enterprises/LC0xxx/devices/xxxxx)
    device_name = db.Column(db.String(500), unique=True, nullable=False)
    enterprise_id = db.Column(
        db.Integer, db.ForeignKey('enterprises.id'), nullable=False
    )
    # ─── 하드웨어 정보 ───
    hardware_model = db.Column(db.String(255), nullable=True)
    hardware_manufacturer = db.Column(db.String(255), nullable=True)
    serial_number = db.Column(db.String(255), nullable=True)
    imei = db.Column(db.String(50), nullable=True)
    # ─── 소프트웨어 정보 ───
    android_version = db.Column(db.String(50), nullable=True)
    api_level = db.Column(db.Integer, nullable=True)
    build_number = db.Column(db.String(255), nullable=True)
    # ─── 관리 상태 ───
    # ACTIVE, DISABLED, DELETED, PROVISIONING
    state = db.Column(db.String(50), nullable=True, index=True)
    policy_compliant = db.Column(db.Boolean, nullable=True)
    applied_policy_name = db.Column(db.String(500), nullable=True)
    applied_policy_version = db.Column(db.String(50), nullable=True)
    # ─── 네트워크 정보 ───
    wifi_mac_address = db.Column(db.String(50), nullable=True)
    # ─── 시간 정보 ───
    enrollment_time = db.Column(db.DateTime, nullable=True)
    last_status_report_time = db.Column(db.DateTime, nullable=True)
    last_policy_sync_time = db.Column(db.DateTime, nullable=True)
    # ─── 커스텀 메타데이터 ───
    tags = db.Column(db.Text, nullable=True)           # JSON 배열
    notes = db.Column(db.Text, nullable=True)           # 자유 형식 메모
    group_name = db.Column(db.String(255), nullable=True, index=True)
    # ─── AMAPI 응답 원본 캐시 ───
    raw_data = db.Column(db.Text, nullable=True)
    # ─── 시스템 필드 ───
    created_at = db.Column(
        db.DateTime, default=lambda: datetime.now(timezone.utc)
    )
    updated_at = db.Column(
        db.DateTime,
        default=lambda: datetime.now(timezone.utc),
        onupdate=lambda: datetime.now(timezone.utc)
    )

    def get_tags(self):
        return json.loads(self.tags) if self.tags else []

    def set_tags(self, tag_list):
        self.tags = json.dumps(tag_list, ensure_ascii=False)

    def to_dict(self):
        return {
            'id': self.id,
            'device_name': self.device_name,
            'hardware_model': self.hardware_model,
            'hardware_manufacturer': self.hardware_manufacturer,
            'serial_number': self.serial_number,
            'imei': self.imei,
            'android_version': self.android_version,
            'api_level': self.api_level,
            'state': self.state,
            'policy_compliant': self.policy_compliant,
            'applied_policy_name': self.applied_policy_name,
            'enrollment_time': (
                self.enrollment_time.isoformat()
                if self.enrollment_time else None
            ),
            'last_status_report_time': (
                self.last_status_report_time.isoformat()
                if self.last_status_report_time else None
            ),
            'tags': self.get_tags(),
            'notes': self.notes,
            'group_name': self.group_name,
            'created_at': self.created_at.isoformat() if self.created_at else None,
            'updated_at': self.updated_at.isoformat() if self.updated_at else None,
        }
```

#### 모델 __init__.py

```python
# app/models/__init__.py
from app.models.enterprise import Enterprise
from app.models.policy import Policy
from app.models.enrollment_token import EnrollmentToken
from app.models.device import Device

__all__ = ['Enterprise', 'Policy', 'EnrollmentToken', 'Device']
```

### 4.4 SQLite (개발) vs PostgreSQL (운영) 설정

| 항목 | SQLite (개발) | PostgreSQL (운영) |
|---|---|---|
| 설치 | 불필요 (Python 내장) | Docker 또는 시스템 패키지 |
| 동시성 | 단일 쓰기 (개발에 충분) | 완전한 MVCC |
| 접속 | 파일 기반 | TCP/IP 네트워크 |
| 마이그레이션 호환 | 일부 ALTER TABLE 미지원 | 완전 지원 |
| `DATABASE_URL` | `sqlite:///emm_dev.db` | `postgresql://user:pass@host:5432/db` |

**SQLite에서 PostgreSQL로 전환 시 주의사항:**

1. `DATABASE_URL` 환경변수만 변경하면 SQLAlchemy가 자동으로 드라이버를 전환한다.
2. SQLite의 `BOOLEAN`은 `INTEGER(0/1)`로 저장되지만, PostgreSQL은 네이티브 `BOOLEAN`을 사용한다. SQLAlchemy가 이를 자동 처리한다.
3. SQLite는 `ALTER TABLE DROP COLUMN`을 지원하지 않으므로, 마이그레이션 시 `batch_alter_table`을 사용해야 할 수 있다.

### 4.5 DB 초기화 및 마이그레이션

```bash
# 최초 마이그레이션 초기화 (한 번만)
flask db init

# 마이그레이션 파일 생성 (모델 변경 시마다)
flask db migrate -m "initial migration"

# 마이그레이션 적용
flask db upgrade

# 마이그레이션 롤백 (직전 버전으로)
flask db downgrade
```

---

## 5. REST API 엔드포인트 구현

### 5.1 Enterprise 생성 플로우

Enterprise 생성은 OAuth와 유사한 2단계 리다이렉트 플로우이다.

```
[EMM 서버]                  [Google]                    [관리자 브라우저]
    |                          |                              |
    | 1. signupUrls.create()   |                              |
    | ─────────────────────>   |                              |
    |                          |                              |
    | 2. {url, name} 반환      |                              |
    | <─────────────────────   |                              |
    |                          |                              |
    | 3. signup URL 전달       |                              |
    | ─────────────────────────────────────────────────────>  |
    |                          |                              |
    |                          |  4. 관리자 로그인 + 동의      |
    |                          | <──────────────────────────  |
    |                          |                              |
    |                          |  5. callbackUrl로 리다이렉트  |
    |                          |  (enterpriseToken 파라미터)   |
    | <─────────────────────────────────────────────────────  |
    |                          |                              |
    | 6. enterprises.create()  |                              |
    | (signupUrlName +         |                              |
    |  enterpriseToken)        |                              |
    | ─────────────────────>   |                              |
    |                          |                              |
    | 7. Enterprise 생성 완료   |                              |
    | <─────────────────────   |                              |
```

#### `POST /api/enterprises` - Enterprise 생성

```python
# app/routes/enterprise.py
from flask import Blueprint, request, jsonify, current_app
from app import db
from app.models.enterprise import Enterprise
from app.services.amapi_client import AMAPIClient
from app.utils.errors import APIError

enterprise_bp = Blueprint('enterprise', __name__)
amapi = AMAPIClient()


@enterprise_bp.route('/signup-url', methods=['POST'])
def create_signup_url():
    """Step 1: Signup URL 생성"""
    data = request.get_json()
    callback_url = data.get('callback_url')

    if not callback_url:
        raise APIError('callback_url은 필수입니다.', 400)

    result = amapi.create_signup_url(callback_url)

    return jsonify({
        'signup_url': result['url'],
        'signup_url_name': result['name'],
    }), 200
```

**Request:**

```http
POST /api/enterprises/signup-url
Content-Type: application/json

{
    "callback_url": "https://your-server.com/api/enterprises/callback"
}
```

**Response (200):**

```json
{
    "signup_url": "https://enterprise.google.com/signup/chrome/toss?token=abcdef...",
    "signup_url_name": "signupUrls/C1234567890abcdef"
}
```

#### Enterprise 콜백 및 최종 생성

```python
@enterprise_bp.route('/callback', methods=['GET'])
def enterprise_callback():
    """Step 2: 관리자 동의 후 콜백 처리

    Google이 리다이렉트하는 URL:
        GET /api/enterprises/callback?enterpriseToken=xxx
    """
    enterprise_token = request.args.get('enterpriseToken')

    if not enterprise_token:
        raise APIError('enterpriseToken이 누락되었습니다.', 400)

    return jsonify({
        'message': 'Enterprise 생성을 완료하려면 /api/enterprises를 POST 호출하세요.',
        'enterprise_token': enterprise_token,
    }), 200


@enterprise_bp.route('/', methods=['POST'])
def create_enterprise():
    """Step 3: Enterprise 최종 생성"""
    data = request.get_json()

    display_name = data.get('display_name', 'Default Enterprise')
    signup_url_name = data.get('signup_url_name')
    enterprise_token = data.get('enterprise_token')
    pubsub_topic = data.get(
        'pubsub_topic', current_app.config.get('PUBSUB_TOPIC')
    )

    if not signup_url_name or not enterprise_token:
        raise APIError(
            'signup_url_name과 enterprise_token은 필수입니다.', 400
        )

    # AMAPI Enterprise 생성
    result = amapi.create_enterprise(
        display_name=display_name,
        signup_url_name=signup_url_name,
        enterprise_token=enterprise_token,
        pubsub_topic=pubsub_topic,
    )

    # 로컬 DB에 저장
    enterprise = Enterprise(
        enterprise_name=result['name'],
        display_name=display_name,
        project_id=current_app.config['GCP_PROJECT_ID'],
        pubsub_topic=pubsub_topic,
        signup_url_name=signup_url_name,
    )
    db.session.add(enterprise)
    db.session.commit()

    return jsonify({
        'enterprise_name': result['name'],
        'display_name': display_name,
        'message': 'Enterprise가 생성되었습니다. .env의 ENTERPRISE_NAME을 업데이트하세요.',
    }), 201


@enterprise_bp.route('/', methods=['GET'])
def get_enterprise():
    """Enterprise 정보 조회 (AMAPI에서 실시간 조회)"""
    result = amapi.get_enterprise()
    return jsonify(result), 200
```

**Request (Enterprise 최종 생성):**

```http
POST /api/enterprises
Content-Type: application/json

{
    "display_name": "My Company MDM",
    "signup_url_name": "signupUrls/C1234567890abcdef",
    "enterprise_token": "콜백에서_받은_토큰_값",
    "pubsub_topic": "projects/my-project/topics/amapi-notifications"
}
```

**Response (201):**

```json
{
    "enterprise_name": "enterprises/LC04abcde1",
    "display_name": "My Company MDM",
    "message": "Enterprise가 생성되었습니다. .env의 ENTERPRISE_NAME을 업데이트하세요."
}
```

---

### 5.2 정책(Policy) CRUD

#### AMAPI 정책 JSON 구조 참고

AMAPI 정책은 매우 유연한 JSON 구조를 가진다. 아래는 자주 사용하는 필드의 종합 예시이다.

```json
{
    "applications": [
        {
            "packageName": "com.example.myapp",
            "installType": "FORCE_INSTALLED",
            "defaultPermissionPolicy": "GRANT",
            "autoUpdateMode": "AUTO_UPDATE_HIGH_PRIORITY",
            "managedConfiguration": {
                "server_url": "https://api.example.com",
                "api_key": "xxxxx"
            }
        },
        {
            "packageName": "com.android.chrome",
            "installType": "FORCE_INSTALLED",
            "managedConfiguration": {
                "URLBlocklist": ["*"],
                "URLAllowlist": ["*.example.com"]
            }
        }
    ],
    "passwordRequirements": {
        "passwordMinimumLength": 6,
        "passwordQuality": "NUMERIC",
        "passwordHistoryLength": 3,
        "maximumFailedPasswordsForWipe": 10
    },
    "factoryResetDisabled": true,
    "statusBarDisabled": false,
    "cameraDisabled": false,
    "screenCaptureDisabled": false,
    "addUserDisabled": true,
    "removeUserDisabled": true,
    "locationMode": "LOCATION_ENFORCED",
    "systemUpdate": {
        "type": "WINDOWED",
        "startMinutes": 120,
        "endMinutes": 360
    },
    "kioskCustomLauncherEnabled": false
}
```

#### `POST /api/policies` - 정책 생성

```python
# app/routes/policy.py
from flask import Blueprint, request, jsonify
from app import db
from app.models.policy import Policy
from app.models.enterprise import Enterprise
from app.services.amapi_client import AMAPIClient
from app.utils.errors import APIError
import re

policy_bp = Blueprint('policy', __name__)
amapi = AMAPIClient()


@policy_bp.route('/', methods=['POST'])
def create_policy():
    """정책 생성

    AMAPI의 policies.patch는 upsert 동작이므로,
    같은 policy_id로 호출하면 기존 정책이 업데이트된다.
    """
    data = request.get_json()

    policy_id = data.get('policy_id')
    display_name = data.get('display_name', '')
    description = data.get('description', '')
    policy_body = data.get('policy_body')

    if not policy_id:
        raise APIError('policy_id는 필수입니다.', 400)
    if not policy_body:
        raise APIError('policy_body는 필수입니다.', 400)

    # 정책 ID 유효성 검사 (영숫자, 하이픈, 언더스코어만 허용)
    if not re.match(r'^[a-zA-Z0-9_-]+$', policy_id):
        raise APIError(
            'policy_id는 영숫자, 하이픈(-), 언더스코어(_)만 허용됩니다.', 400
        )

    # AMAPI에 정책 생성/업데이트
    result = amapi.create_or_update_policy(policy_id, policy_body)

    # DB에 저장 (upsert)
    enterprise = Enterprise.query.filter_by(
        enterprise_name=amapi.enterprise_name
    ).first()

    if not enterprise:
        raise APIError(
            'Enterprise가 등록되지 않았습니다. '
            '먼저 POST /api/enterprises로 Enterprise를 생성하세요.',
            404
        )

    policy = Policy.query.filter_by(policy_id=policy_id).first()
    if policy:
        # 기존 정책 업데이트
        policy.display_name = display_name
        policy.description = description
        policy.set_policy_body(policy_body)
    else:
        # 새 정책 생성
        policy = Policy(
            policy_name=result['name'],
            policy_id=policy_id,
            display_name=display_name,
            description=description,
            enterprise_id=enterprise.id,
        )
        policy.set_policy_body(policy_body)
        db.session.add(policy)

    db.session.commit()

    return jsonify({
        'policy_name': result['name'],
        'policy_id': policy_id,
        'display_name': display_name,
        'policy_body': policy_body,
        'message': '정책이 성공적으로 저장되었습니다.',
    }), 201
```

**Request:**

```http
POST /api/policies
Content-Type: application/json

{
    "policy_id": "kiosk-mode",
    "display_name": "키오스크 모드 정책",
    "description": "전시장 키오스크 전용 기기에 적용하는 정책",
    "policy_body": {
        "applications": [
            {
                "packageName": "com.example.kiosk",
                "installType": "FORCE_INSTALLED",
                "defaultPermissionPolicy": "GRANT",
                "lockTaskAllowed": true
            }
        ],
        "kioskCustomLauncherEnabled": true,
        "kioskCustomization": {
            "powerButtonActions": "POWER_BUTTON_AVAILABLE",
            "statusBar": "NOTIFICATIONS_AND_SYSTEM_INFO_ENABLED",
            "systemNavigation": "HOME_BUTTON_ONLY",
            "systemErrorWarnings": "ERROR_AND_WARNINGS_MUTED",
            "deviceSettings": "SETTINGS_ACCESS_BLOCKED"
        },
        "factoryResetDisabled": true,
        "safeBootDisabled": true,
        "statusBarDisabled": true,
        "screenCaptureDisabled": true
    }
}
```

**Response (201):**

```json
{
    "policy_name": "enterprises/LC04abcde1/policies/kiosk-mode",
    "policy_id": "kiosk-mode",
    "display_name": "키오스크 모드 정책",
    "policy_body": {
        "applications": [
            {
                "packageName": "com.example.kiosk",
                "installType": "FORCE_INSTALLED",
                "defaultPermissionPolicy": "GRANT",
                "lockTaskAllowed": true
            }
        ],
        "kioskCustomLauncherEnabled": true,
        "kioskCustomization": {
            "powerButtonActions": "POWER_BUTTON_AVAILABLE",
            "statusBar": "NOTIFICATIONS_AND_SYSTEM_INFO_ENABLED",
            "systemNavigation": "HOME_BUTTON_ONLY",
            "systemErrorWarnings": "ERROR_AND_WARNINGS_MUTED",
            "deviceSettings": "SETTINGS_ACCESS_BLOCKED"
        },
        "factoryResetDisabled": true,
        "safeBootDisabled": true,
        "statusBarDisabled": true,
        "screenCaptureDisabled": true
    },
    "message": "정책이 성공적으로 저장되었습니다."
}
```

#### `PATCH /api/policies/{id}` - 정책 부분 수정

```python
@policy_bp.route('/<policy_id>', methods=['PATCH'])
def patch_policy(policy_id):
    """정책 부분 업데이트 (특정 필드만 수정)

    update_mask를 사용하여 변경하려는 필드만 지정할 수 있다.
    지정하지 않은 필드는 기존 값이 유지된다.
    """
    data = request.get_json()
    policy_body = data.get('policy_body')
    update_mask = data.get('update_mask')

    if not policy_body:
        raise APIError('policy_body는 필수입니다.', 400)

    if not update_mask:
        raise APIError(
            'update_mask는 필수입니다. '
            '변경할 필드 경로를 쉼표로 구분하여 지정하세요. '
            '예: "applications,passwordRequirements"',
            400
        )

    # AMAPI 부분 업데이트
    result = amapi.patch_policy(policy_id, policy_body, update_mask)

    # 로컬 DB 업데이트 (AMAPI에서 최신 전체 정책을 가져와 저장)
    policy = Policy.query.filter_by(policy_id=policy_id).first()
    if policy:
        if 'display_name' in data:
            policy.display_name = data['display_name']
        if 'description' in data:
            policy.description = data['description']
        # AMAPI 응답에서 전체 정책 본문을 저장 (부분 업데이트 결과 반영)
        policy.set_policy_body(result)
        db.session.commit()

    return jsonify({
        'policy_name': result['name'],
        'policy_id': policy_id,
        'updated_fields': update_mask,
        'policy_body': result,
        'message': f'정책의 [{update_mask}] 필드가 업데이트되었습니다.',
    }), 200
```

**Request:**

```http
PATCH /api/policies/kiosk-mode
Content-Type: application/json

{
    "policy_body": {
        "passwordRequirements": {
            "passwordMinimumLength": 8,
            "passwordQuality": "ALPHANUMERIC"
        }
    },
    "update_mask": "passwordRequirements"
}
```

**Response (200):**

```json
{
    "policy_name": "enterprises/LC04abcde1/policies/kiosk-mode",
    "policy_id": "kiosk-mode",
    "updated_fields": "passwordRequirements",
    "policy_body": {
        "name": "enterprises/LC04abcde1/policies/kiosk-mode",
        "version": "2",
        "applications": [
            {
                "packageName": "com.example.kiosk",
                "installType": "FORCE_INSTALLED",
                "defaultPermissionPolicy": "GRANT",
                "lockTaskAllowed": true
            }
        ],
        "kioskCustomLauncherEnabled": true,
        "passwordRequirements": {
            "passwordMinimumLength": 8,
            "passwordQuality": "ALPHANUMERIC"
        },
        "factoryResetDisabled": true
    },
    "message": "정책의 [passwordRequirements] 필드가 업데이트되었습니다."
}
```

#### `GET /api/policies` - 정책 목록

```python
@policy_bp.route('/', methods=['GET'])
def list_policies():
    """정책 목록 조회 (로컬 DB 캐시에서)"""
    policies = Policy.query.filter_by(is_active=True).all()

    return jsonify({
        'policies': [p.to_dict() for p in policies],
        'total': len(policies),
    }), 200
```

**Request:**

```http
GET /api/policies
```

**Response (200):**

```json
{
    "policies": [
        {
            "id": 1,
            "policy_name": "enterprises/LC04abcde1/policies/default-policy",
            "policy_id": "default-policy",
            "display_name": "기본 정책",
            "description": "일반 업무용 기기 기본 정책",
            "policy_body": { "..." : "..." },
            "is_active": true,
            "created_at": "2026-04-08T09:00:00",
            "updated_at": "2026-04-08T09:00:00"
        },
        {
            "id": 2,
            "policy_name": "enterprises/LC04abcde1/policies/kiosk-mode",
            "policy_id": "kiosk-mode",
            "display_name": "키오스크 모드 정책",
            "description": "전시장 키오스크 전용",
            "policy_body": { "..." : "..." },
            "is_active": true,
            "created_at": "2026-04-08T10:30:00",
            "updated_at": "2026-04-08T11:00:00"
        }
    ],
    "total": 2
}
```

#### 정책 상세 조회, 전체 업데이트, 삭제

```python
@policy_bp.route('/<policy_id>', methods=['GET'])
def get_policy(policy_id):
    """정책 상세 조회 (AMAPI에서 최신 정보)"""
    result = amapi.get_policy(policy_id)
    return jsonify(result), 200


@policy_bp.route('/<policy_id>', methods=['PUT'])
def update_policy(policy_id):
    """정책 전체 업데이트 (policy_body 전체 교체)"""
    data = request.get_json()
    policy_body = data.get('policy_body')

    if not policy_body:
        raise APIError('policy_body는 필수입니다.', 400)

    # AMAPI 업데이트 (전체 교체)
    result = amapi.create_or_update_policy(policy_id, policy_body)

    # DB 업데이트
    policy = Policy.query.filter_by(policy_id=policy_id).first()
    if policy:
        policy.display_name = data.get('display_name', policy.display_name)
        policy.description = data.get('description', policy.description)
        policy.set_policy_body(policy_body)
        db.session.commit()

    return jsonify({
        'policy_name': result['name'],
        'policy_body': result,
        'message': '정책이 업데이트되었습니다.',
    }), 200


@policy_bp.route('/<policy_id>', methods=['DELETE'])
def delete_policy(policy_id):
    """정책 삭제

    주의: 해당 정책을 사용 중인 기기가 있으면 AMAPI에서 에러가 발생한다.
    """
    # AMAPI에서 삭제
    amapi.delete_policy(policy_id)

    # DB에서 비활성화 (소프트 삭제)
    policy = Policy.query.filter_by(policy_id=policy_id).first()
    if policy:
        policy.is_active = False
        db.session.commit()

    return jsonify({'message': '정책이 삭제되었습니다.'}), 200
```

**DELETE Request:**

```http
DELETE /api/policies/old-policy
```

**DELETE Response (200):**

```json
{
    "message": "정책이 삭제되었습니다."
}
```

#### 자주 사용하는 정책 템플릿 (참고)

```python
# 기본 업무용 정책
DEFAULT_POLICY = {
    'applications': [
        {
            'packageName': 'com.example.myapp',
            'installType': 'FORCE_INSTALLED',
            'defaultPermissionPolicy': 'GRANT',
        }
    ],
    'passwordRequirements': {
        'passwordMinimumLength': 6,
        'passwordQuality': 'NUMERIC',
    },
    'factoryResetDisabled': True,
    'addUserDisabled': True,
    'statusBarDisabled': False,
    'locationMode': 'LOCATION_ENFORCED',
    'systemUpdate': {
        'type': 'WINDOWED',
        'startMinutes': 120,   # 오전 2시
        'endMinutes': 360,     # 오전 6시
    },
}

# 키오스크 정책
KIOSK_POLICY = {
    'applications': [
        {
            'packageName': 'com.example.kiosk',
            'installType': 'FORCE_INSTALLED',
            'defaultPermissionPolicy': 'GRANT',
            'lockTaskAllowed': True,
        }
    ],
    'kioskCustomLauncherEnabled': True,
    'kioskCustomization': {
        'powerButtonActions': 'POWER_BUTTON_AVAILABLE',
        'statusBar': 'NOTIFICATIONS_AND_SYSTEM_INFO_ENABLED',
        'systemNavigation': 'HOME_BUTTON_ONLY',
        'systemErrorWarnings': 'ERROR_AND_WARNINGS_MUTED',
        'deviceSettings': 'SETTINGS_ACCESS_BLOCKED',
    },
    'factoryResetDisabled': True,
    'safeBootDisabled': True,
    'statusBarDisabled': True,
    'addUserDisabled': True,
    'removeUserDisabled': True,
    'screenCaptureDisabled': True,
    'usbDataAccessDisabled': True,
    'systemUpdate': {'type': 'AUTOMATIC'},
}

# 제한적 업무용 정책 (Work Profile)
WORK_POLICY = {
    'applications': [
        {
            'packageName': 'com.example.workapp',
            'installType': 'FORCE_INSTALLED',
            'defaultPermissionPolicy': 'GRANT',
        },
        {
            'packageName': 'com.google.android.apps.docs',
            'installType': 'AVAILABLE',
        },
        {
            'packageName': 'com.whatsapp',
            'installType': 'BLOCKED',
        }
    ],
    'passwordRequirements': {
        'passwordMinimumLength': 8,
        'passwordQuality': 'ALPHANUMERIC',
        'passwordHistoryLength': 5,
        'maximumFailedPasswordsForWipe': 10,
    },
    'factoryResetDisabled': True,
    'cameraDisabled': False,
    'screenCaptureDisabled': True,
    'locationMode': 'LOCATION_ENFORCED',
    'autoTimeRequired': True,
    'networkEscapeHatchEnabled': True,
}
```

---

### 5.3 Enrollment Token 생성

#### `POST /api/enrollment-tokens` - Enrollment Token 생성

```python
# app/routes/enrollment.py
from flask import Blueprint, request, jsonify
from app import db
from app.models.enrollment_token import EnrollmentToken
from app.models.policy import Policy
from app.services.amapi_client import AMAPIClient
from app.utils.qr_generator import generate_qr_payload, generate_qr_image_base64
from app.utils.errors import APIError
from datetime import datetime, timedelta, timezone

enrollment_bp = Blueprint('enrollment', __name__)
amapi = AMAPIClient()


@enrollment_bp.route('/', methods=['POST'])
def create_enrollment_token():
    """Enrollment Token 생성

    정책을 지정하여 토큰을 생성한다. 생성된 토큰의 값(value)으로
    QR 코드를 만들어 기기 프로비저닝에 사용할 수 있다.
    """
    data = request.get_json()

    policy_id = data.get('policy_id', 'default-policy')
    duration_seconds = data.get('duration_seconds', 86400)  # 기본 24시간
    one_time_only = data.get('one_time_only', False)
    allow_personal_usage = data.get(
        'allow_personal_usage', 'PERSONAL_USAGE_DISALLOWED'
    )
    label = data.get('label', '')

    # WiFi 설정 (선택 - QR 코드에 포함하면 프로비저닝 시 자동 연결)
    wifi_ssid = data.get('wifi_ssid')
    wifi_password = data.get('wifi_password')
    wifi_security_type = data.get('wifi_security_type', 'WPA')

    # 정책 존재 확인
    policy = Policy.query.filter_by(
        policy_id=policy_id, is_active=True
    ).first()
    if not policy:
        raise APIError(f'정책 "{policy_id}"을 찾을 수 없습니다.', 404)

    # AMAPI Enrollment Token 생성
    duration_str = f'{duration_seconds}s'
    result = amapi.create_enrollment_token(
        policy_id=policy_id,
        duration=duration_str,
        one_time_only=one_time_only,
        allow_personal_usage=allow_personal_usage,
    )

    token_value = result['value']
    token_name = result['name']

    # QR 코드 페이로드 생성
    qr_payload = generate_qr_payload(
        token_value=token_value,
        wifi_ssid=wifi_ssid,
        wifi_password=wifi_password,
        wifi_security_type=wifi_security_type,
    )

    # QR 코드 이미지 생성 (Base64)
    qr_image_base64 = generate_qr_image_base64(qr_payload)

    # 만료 시간 계산
    expires_at = datetime.now(timezone.utc) + timedelta(
        seconds=duration_seconds
    )

    # DB에 저장
    enrollment_token = EnrollmentToken(
        token_name=token_name,
        token_value=token_value,
        policy_id=policy.id,
        qr_payload=qr_payload,
        duration_seconds=duration_seconds,
        expires_at=expires_at,
        one_time_only=one_time_only,
        allow_personal_usage=allow_personal_usage,
        label=label,
    )
    db.session.add(enrollment_token)
    db.session.commit()

    return jsonify({
        'id': enrollment_token.id,
        'token_name': token_name,
        'token_value': token_value,
        'qr_payload': qr_payload,
        'qr_image_base64': qr_image_base64,
        'expires_at': expires_at.isoformat(),
        'one_time_only': one_time_only,
        'label': label,
    }), 201
```

**Request:**

```http
POST /api/enrollment-tokens
Content-Type: application/json

{
    "policy_id": "default-policy",
    "duration_seconds": 86400,
    "one_time_only": false,
    "allow_personal_usage": "PERSONAL_USAGE_DISALLOWED",
    "label": "2층 사무실용",
    "wifi_ssid": "Company-WiFi",
    "wifi_password": "wifi-pass-1234",
    "wifi_security_type": "WPA"
}
```

**Response (201):**

```json
{
    "id": 1,
    "token_name": "enterprises/LC04abcde1/enrollmentTokens/Axxxxx_yyyyyy",
    "token_value": "ABCDEFGHIJKLMNOPQRSTUVWXYZ123456",
    "qr_payload": "{\"android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME\":\"com.google.android.apps.work.clouddpc/.receivers.CloudDeviceAdminReceiver\",\"android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM\":\"I5YvS0O5hXY46mb01BlRjq4oJJGs2kuUcHvVkAPEXlg\",\"android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION\":\"https://play.google.com/managed/downloadManagingApp?identifier=setup\",\"android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE\":{\"com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN\":\"ABCDEFGHIJKLMNOPQRSTUVWXYZ123456\"},\"android.app.extra.PROVISIONING_WIFI_SSID\":\"Company-WiFi\",\"android.app.extra.PROVISIONING_WIFI_PASSWORD\":\"wifi-pass-1234\",\"android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE\":\"WPA\"}",
    "qr_image_base64": "data:image/png;base64,iVBORw0KGgoAAAANSUh...(생략)...",
    "expires_at": "2026-04-09T12:00:00+00:00",
    "one_time_only": false,
    "label": "2층 사무실용"
}
```

#### Enrollment Token 목록 및 무효화

```python
@enrollment_bp.route('/', methods=['GET'])
def list_enrollment_tokens():
    """활성 Enrollment Token 목록 조회"""
    tokens = EnrollmentToken.query.filter_by(is_active=True).order_by(
        EnrollmentToken.created_at.desc()
    ).all()

    return jsonify({
        'tokens': [t.to_dict() for t in tokens],
        'total': len(tokens),
    }), 200


@enrollment_bp.route('/<int:token_id>', methods=['DELETE'])
def revoke_enrollment_token(token_id):
    """Enrollment Token 무효화

    토큰을 무효화하면 해당 QR 코드로 더 이상 기기를 등록할 수 없다.
    """
    token = EnrollmentToken.query.get_or_404(token_id)

    # AMAPI에서 삭제
    try:
        amapi.delete_enrollment_token(token.token_name)
    except Exception:
        # 이미 만료된 토큰은 삭제 시 404가 발생할 수 있음
        pass

    # DB에서 비활성화
    token.is_active = False
    db.session.commit()

    return jsonify({'message': '토큰이 무효화되었습니다.'}), 200
```

**GET Request:**

```http
GET /api/enrollment-tokens
```

**GET Response (200):**

```json
{
    "tokens": [
        {
            "id": 1,
            "token_name": "enterprises/LC04abcde1/enrollmentTokens/Axxxxx",
            "token_value": "ABCDEFGHIJKLMNOPQRSTUVWXYZ123456",
            "policy_id": 1,
            "duration_seconds": 86400,
            "expires_at": "2026-04-09T12:00:00",
            "one_time_only": false,
            "allow_personal_usage": "PERSONAL_USAGE_DISALLOWED",
            "is_active": true,
            "use_count": 0,
            "label": "2층 사무실용",
            "created_at": "2026-04-08T12:00:00"
        }
    ],
    "total": 1
}
```

**DELETE Request:**

```http
DELETE /api/enrollment-tokens/1
```

**DELETE Response (200):**

```json
{
    "message": "토큰이 무효화되었습니다."
}
```

---

### 5.4 QR 코드 이미지 반환

#### `GET /api/enrollment-tokens/{id}/qr` - QR 코드 이미지

```python
# app/routes/qrcode_routes.py
from flask import Blueprint, request, jsonify, send_file
from app.models.enrollment_token import EnrollmentToken
from app.utils.qr_generator import generate_qr_image_base64
import io
import qrcode as qrcode_lib
from qrcode.constants import ERROR_CORRECT_M

qrcode_bp = Blueprint('qrcode', __name__)


@qrcode_bp.route('/<int:token_id>/qr', methods=['GET'])
def get_qr_code(token_id):
    """특정 Enrollment Token의 QR 코드 이미지 반환

    Query Parameters:
        format: "png" (기본) 또는 "base64"
        size: QR 코드 박스 크기 (기본 10, 범위 5~20)
    """
    token = EnrollmentToken.query.get_or_404(token_id)

    if not token.is_active:
        return jsonify({'error': '비활성화된 토큰입니다.'}), 410

    if not token.qr_payload:
        return jsonify({'error': 'QR 페이로드가 없습니다.'}), 404

    output_format = request.args.get('format', 'png')
    box_size = min(max(int(request.args.get('size', 10)), 5), 20)

    if output_format == 'base64':
        qr_base64 = generate_qr_image_base64(
            token.qr_payload, box_size=box_size
        )
        return jsonify({
            'token_id': token_id,
            'qr_image_base64': qr_base64,
            'label': token.label,
            'expires_at': (
                token.expires_at.isoformat() if token.expires_at else None
            ),
        }), 200

    # PNG 이미지 직접 반환
    qr = qrcode_lib.QRCode(
        version=None,
        error_correction=ERROR_CORRECT_M,
        box_size=box_size,
        border=4,
    )
    qr.add_data(token.qr_payload)
    qr.make(fit=True)
    img = qr.make_image(fill_color='black', back_color='white')

    buffer = io.BytesIO()
    img.save(buffer, format='PNG')
    buffer.seek(0)

    return send_file(
        buffer,
        mimetype='image/png',
        as_attachment=False,
        download_name=f'enrollment_qr_{token_id}.png'
    )


@qrcode_bp.route('/<int:token_id>/qr/print', methods=['GET'])
def get_qr_code_printable(token_id):
    """인쇄용 QR 코드 HTML 페이지 반환

    QR 코드 이미지, 토큰 정보, 프로비저닝 절차 안내를
    포함하는 인쇄 가능한 HTML 페이지를 반환한다.
    """
    token = EnrollmentToken.query.get_or_404(token_id)

    if not token.is_active:
        return jsonify({'error': '비활성화된 토큰입니다.'}), 410

    qr_base64 = generate_qr_image_base64(token.qr_payload, box_size=12)

    html = f"""<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>기기 프로비저닝 QR 코드</title>
    <style>
        body {{ font-family: 'Noto Sans KR', sans-serif; text-align: center; padding: 40px; }}
        .qr-container {{ margin: 20px auto; }}
        .info {{ margin-top: 20px; font-size: 14px; color: #666; }}
        .info p {{ margin: 4px 0; }}
        .instructions {{ margin-top: 30px; text-align: left;
                        max-width: 500px; margin-left: auto; margin-right: auto; }}
        .instructions li {{ margin: 8px 0; }}
        @media print {{ .no-print {{ display: none; }} }}
    </style>
</head>
<body>
    <h1>기기 프로비저닝 QR 코드</h1>
    <div class="qr-container">
        <img src="{qr_base64}" alt="QR Code" />
    </div>
    <div class="info">
        <p><strong>라벨:</strong> {token.label or 'N/A'}</p>
        <p><strong>만료:</strong> {token.expires_at.strftime('%Y-%m-%d %H:%M') if token.expires_at else 'N/A'}</p>
        <p><strong>1회용:</strong> {'예' if token.one_time_only else '아니오 (다회 사용 가능)'}</p>
    </div>
    <div class="instructions">
        <h3>프로비저닝 절차</h3>
        <ol>
            <li>기기를 <strong>공장 초기화</strong>합니다 (설정 > 시스템 > 초기화).</li>
            <li>"환영합니다" 초기 설정 화면에서 <strong>빈 공간을 연속 7번 탭</strong>합니다.</li>
            <li>QR 코드 스캐너가 활성화되면 위 <strong>QR 코드를 스캔</strong>합니다.</li>
            <li>WiFi 연결 후 Android Device Policy 앱이 <strong>자동 설치</strong>됩니다.</li>
            <li>설정이 완료되면 지정된 정책이 기기에 <strong>자동 적용</strong>됩니다.</li>
        </ol>
    </div>
    <br/>
    <button class="no-print" onclick="window.print()">인쇄하기</button>
</body>
</html>"""

    return html, 200, {'Content-Type': 'text/html; charset=utf-8'}
```

**QR 코드 PNG 이미지 요청:**

```http
GET /api/enrollment-tokens/1/qr
```

> 응답: `image/png` 바이너리 이미지

**QR 코드 Base64 요청:**

```http
GET /api/enrollment-tokens/1/qr?format=base64&size=12
```

**Base64 응답 (200):**

```json
{
    "token_id": 1,
    "qr_image_base64": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
    "label": "2층 사무실용",
    "expires_at": "2026-04-09T12:00:00"
}
```

**인쇄용 HTML 요청:**

```http
GET /api/enrollment-tokens/1/qr/print
```

> 응답: `text/html` - QR 코드, 토큰 정보, 프로비저닝 절차가 포함된 인쇄용 HTML 페이지

---

### 5.5 기기 관리 API

#### `GET /api/devices` - 기기 목록

```python
# app/routes/device.py
from flask import Blueprint, request, jsonify
from app import db
from app.models.device import Device
from app.models.enterprise import Enterprise
from app.services.amapi_client import AMAPIClient
from app.utils.errors import APIError
from datetime import datetime, timezone
import json

device_bp = Blueprint('device', __name__)
amapi = AMAPIClient()


@device_bp.route('/', methods=['GET'])
def list_devices():
    """기기 목록 조회

    Query Parameters:
        page: 페이지 번호 (기본 1)
        per_page: 페이지당 항목 수 (기본 20, 최대 100)
        state: 상태 필터 (ACTIVE, DISABLED, DELETED, PROVISIONING)
        group: 그룹명 필터
        sync: "true"이면 AMAPI에서 최신 데이터를 가져와 DB 동기화
    """
    page = request.args.get('page', 1, type=int)
    per_page = min(request.args.get('per_page', 20, type=int), 100)
    state_filter = request.args.get('state')
    group_filter = request.args.get('group')
    sync = request.args.get('sync', 'false').lower() == 'true'

    # AMAPI 동기화 요청 시
    if sync:
        _sync_devices_from_amapi()

    # DB 쿼리
    query = Device.query

    if state_filter:
        query = query.filter_by(state=state_filter)
    if group_filter:
        query = query.filter_by(group_name=group_filter)

    pagination = query.order_by(Device.created_at.desc()).paginate(
        page=page, per_page=per_page, error_out=False
    )

    return jsonify({
        'devices': [d.to_dict() for d in pagination.items],
        'total': pagination.total,
        'page': page,
        'per_page': per_page,
        'pages': pagination.pages,
    }), 200
```

**Request:**

```http
GET /api/devices?sync=true&state=ACTIVE&page=1&per_page=20
```

**Response (200):**

```json
{
    "devices": [
        {
            "id": 1,
            "device_name": "enterprises/LC04abcde1/devices/3a4b5c6d7e8f",
            "hardware_model": "Pixel 7",
            "hardware_manufacturer": "Google",
            "serial_number": "ABC123DEF456",
            "imei": "123456789012345",
            "android_version": "14",
            "api_level": 34,
            "state": "ACTIVE",
            "policy_compliant": true,
            "applied_policy_name": "enterprises/LC04abcde1/policies/default-policy",
            "enrollment_time": "2026-04-08T10:30:00",
            "last_status_report_time": "2026-04-08T14:00:00",
            "tags": ["2층", "개발팀"],
            "notes": "김개발 주기기",
            "group_name": "development",
            "created_at": "2026-04-08T10:30:00",
            "updated_at": "2026-04-08T14:00:00"
        },
        {
            "id": 2,
            "device_name": "enterprises/LC04abcde1/devices/9a8b7c6d5e4f",
            "hardware_model": "Galaxy Tab S9",
            "hardware_manufacturer": "Samsung",
            "serial_number": "XYZ789GHI012",
            "imei": "987654321098765",
            "android_version": "14",
            "api_level": 34,
            "state": "ACTIVE",
            "policy_compliant": true,
            "applied_policy_name": "enterprises/LC04abcde1/policies/kiosk-mode",
            "enrollment_time": "2026-04-08T11:00:00",
            "last_status_report_time": "2026-04-08T13:50:00",
            "tags": ["1층", "로비"],
            "notes": "1층 로비 키오스크",
            "group_name": "kiosk",
            "created_at": "2026-04-08T11:00:00",
            "updated_at": "2026-04-08T13:50:00"
        }
    ],
    "total": 2,
    "page": 1,
    "per_page": 20,
    "pages": 1
}
```

#### `POST /api/devices/{id}/commands` - 기기 명령

```python
@device_bp.route('/<int:device_id>/commands', methods=['POST'])
def issue_command(device_id):
    """기기에 명령 전송

    지원 명령:
        - LOCK: 기기 화면 잠금
        - RESET_PASSWORD: 비밀번호 초기화
        - REBOOT: 기기 재부팅 (Android 7.0+)
        - WIPE: 기기 초기화 (공장 초기화)
    """
    device = Device.query.get_or_404(device_id)
    data = request.get_json()

    command_type = data.get('type')

    if not command_type:
        raise APIError('command type은 필수입니다.', 400)

    valid_commands = ['LOCK', 'RESET_PASSWORD', 'REBOOT', 'WIPE']
    if command_type not in valid_commands:
        raise APIError(
            f'유효하지 않은 명령입니다. 지원되는 명령: {valid_commands}', 400
        )

    # 명령 본문 구성
    command_body = {'type': command_type}

    if command_type == 'RESET_PASSWORD':
        new_password = data.get('new_password')
        if not new_password:
            raise APIError(
                'RESET_PASSWORD 명령에는 new_password가 필요합니다.', 400
            )
        command_body['newPassword'] = new_password
        command_body['resetPasswordFlags'] = ['REQUIRE_ENTRY']

    # AMAPI 명령 전송
    result = amapi.issue_device_command(device.device_name, command_body)

    return jsonify({
        'message': f'{command_type} 명령이 전송되었습니다.',
        'device_id': device_id,
        'device_name': device.device_name,
        'command_type': command_type,
        'operation': result,
    }), 200
```

**LOCK 요청:**

```http
POST /api/devices/1/commands
Content-Type: application/json

{
    "type": "LOCK"
}
```

**LOCK 응답 (200):**

```json
{
    "message": "LOCK 명령이 전송되었습니다.",
    "device_id": 1,
    "device_name": "enterprises/LC04abcde1/devices/3a4b5c6d7e8f",
    "command_type": "LOCK",
    "operation": {
        "name": "enterprises/LC04abcde1/devices/3a4b5c6d7e8f/operations/abc123",
        "metadata": {
            "@type": "type.googleapis.com/google.android.management.v1.OperationMetadata"
        },
        "done": false
    }
}
```

**RESET_PASSWORD 요청:**

```http
POST /api/devices/1/commands
Content-Type: application/json

{
    "type": "RESET_PASSWORD",
    "new_password": "123456"
}
```

**WIPE 요청:**

```http
POST /api/devices/1/commands
Content-Type: application/json

{
    "type": "WIPE"
}
```

#### `DELETE /api/devices/{id}` - 기기 등록 해제

```python
@device_bp.route('/<int:device_id>', methods=['DELETE'])
def delete_device(device_id):
    """기기 등록 해제 (삭제)

    Query Parameters:
        wipe: "true"이면 기기 데이터 초기화도 함께 수행
    """
    device = Device.query.get_or_404(device_id)
    wipe = request.args.get('wipe', 'false').lower() == 'true'

    wipe_flags = ['WIPE_EXTERNAL_STORAGE'] if wipe else None

    try:
        amapi.delete_device(device.device_name, wipe_data_flags=wipe_flags)
    except Exception:
        pass  # 이미 삭제된 기기일 수 있음

    device.state = 'DELETED'
    db.session.commit()

    return jsonify({
        'message': '기기가 삭제되었습니다.',
        'device_id': device_id,
        'wiped': wipe,
    }), 200
```

**Request (초기화 없이 등록만 해제):**

```http
DELETE /api/devices/1
```

**Request (기기 초기화와 함께 등록 해제):**

```http
DELETE /api/devices/1?wipe=true
```

**Response (200):**

```json
{
    "message": "기기가 삭제되었습니다.",
    "device_id": 1,
    "wiped": true
}
```

#### 기기 정책 변경, 메타데이터 수정, 동기화 헬퍼

```python
@device_bp.route('/<int:device_id>/policy', methods=['PUT'])
def update_device_policy(device_id):
    """기기에 적용된 정책 변경"""
    device = Device.query.get_or_404(device_id)
    data = request.get_json()
    policy_id = data.get('policy_id')

    if not policy_id:
        raise APIError('policy_id는 필수입니다.', 400)

    policy_name = f"{amapi.enterprise_name}/policies/{policy_id}"

    result = amapi.update_device(
        device_name=device.device_name,
        update_body={'policyName': policy_name},
        update_mask='policyName',
    )

    device.applied_policy_name = policy_name
    db.session.commit()

    return jsonify({
        'message': f'정책이 {policy_id}로 변경되었습니다.',
        'device': device.to_dict(),
    }), 200


@device_bp.route('/<int:device_id>', methods=['PUT'])
def update_device_metadata(device_id):
    """기기 커스텀 메타데이터 업데이트 (태그, 메모, 그룹)

    이 데이터는 로컬 DB에만 저장되며 AMAPI에는 전송되지 않는다.
    """
    device = Device.query.get_or_404(device_id)
    data = request.get_json()

    if 'tags' in data:
        device.set_tags(data['tags'])
    if 'notes' in data:
        device.notes = data['notes']
    if 'group_name' in data:
        device.group_name = data['group_name']

    db.session.commit()

    return jsonify({
        'message': '기기 메타데이터가 업데이트되었습니다.',
        'device': device.to_dict(),
    }), 200


# ─────────────────────────────────────────────
# 내부 헬퍼 함수
# ─────────────────────────────────────────────

def _sync_devices_from_amapi():
    """AMAPI에서 전체 기기 목록을 가져와 로컬 DB와 동기화

    페이지네이션을 사용하여 모든 기기를 순회한다.
    새 기기는 추가하고, 기존 기기는 최신 정보로 갱신한다.
    """
    enterprise = Enterprise.query.filter_by(
        enterprise_name=amapi.enterprise_name
    ).first()
    if not enterprise:
        return

    page_token = None
    while True:
        result = amapi.list_devices(page_size=100, page_token=page_token)
        devices = result.get('devices', [])

        for amapi_device in devices:
            device_name = amapi_device['name']
            device = Device.query.filter_by(device_name=device_name).first()

            if not device:
                device = Device(
                    device_name=device_name,
                    enterprise_id=enterprise.id,
                )
                db.session.add(device)

            _update_device_from_amapi(device, amapi_device)

        page_token = result.get('nextPageToken')
        if not page_token:
            break

    db.session.commit()


def _update_device_from_amapi(device, amapi_device):
    """AMAPI 응답 데이터로 로컬 Device 모델의 필드를 갱신"""
    hardware_info = amapi_device.get('hardwareInfo', {})
    software_info = amapi_device.get('softwareInfo', {})
    network_info = amapi_device.get('networkInfo', {})

    device.hardware_model = hardware_info.get('model')
    device.hardware_manufacturer = hardware_info.get('manufacturer')
    device.serial_number = hardware_info.get('serialNumber')
    device.android_version = software_info.get('androidVersion')
    device.api_level = software_info.get('apiLevel')
    device.build_number = software_info.get('androidBuildNumber')
    device.state = amapi_device.get('state')
    device.policy_compliant = amapi_device.get('policyCompliant')
    device.applied_policy_name = amapi_device.get('appliedPolicyName')
    device.applied_policy_version = amapi_device.get('appliedPolicyVersion')
    device.wifi_mac_address = network_info.get('wifiMacAddress')

    # IMEI (networkInfo.networkOperators[0].imei)
    network_operators = network_info.get('networkOperators', [])
    if network_operators:
        device.imei = network_operators[0].get('imei')

    # 시간 필드 파싱
    enrollment_time = amapi_device.get('enrollmentTime')
    if enrollment_time:
        device.enrollment_time = datetime.fromisoformat(
            enrollment_time.replace('Z', '+00:00')
        )

    last_report = amapi_device.get('lastStatusReportTime')
    if last_report:
        device.last_status_report_time = datetime.fromisoformat(
            last_report.replace('Z', '+00:00')
        )

    last_sync = amapi_device.get('lastPolicySyncTime')
    if last_sync:
        device.last_policy_sync_time = datetime.fromisoformat(
            last_sync.replace('Z', '+00:00')
        )

    # 원본 데이터 캐시 (디버깅/추가 분석용)
    device.raw_data = json.dumps(amapi_device, ensure_ascii=False)
```

---

### 5.6 전체 API 엔드포인트 요약

| Method | Endpoint | 설명 |
|---|---|---|
| `POST` | `/api/enterprises/signup-url` | Signup URL 생성 |
| `GET` | `/api/enterprises/callback` | Enterprise 생성 콜백 |
| `POST` | `/api/enterprises` | Enterprise 최종 생성 |
| `GET` | `/api/enterprises` | Enterprise 정보 조회 |
| `POST` | `/api/policies` | 정책 생성 |
| `GET` | `/api/policies` | 정책 목록 조회 |
| `GET` | `/api/policies/{policy_id}` | 정책 상세 조회 (AMAPI 실시간) |
| `PUT` | `/api/policies/{policy_id}` | 정책 전체 업데이트 |
| `PATCH` | `/api/policies/{policy_id}` | 정책 부분 수정 (update_mask) |
| `DELETE` | `/api/policies/{policy_id}` | 정책 삭제 |
| `POST` | `/api/enrollment-tokens` | Enrollment Token 생성 |
| `GET` | `/api/enrollment-tokens` | Token 목록 조회 |
| `DELETE` | `/api/enrollment-tokens/{id}` | Token 무효화 |
| `GET` | `/api/enrollment-tokens/{id}/qr` | QR 코드 이미지 반환 (PNG/Base64) |
| `GET` | `/api/enrollment-tokens/{id}/qr/print` | 인쇄용 QR 코드 HTML 페이지 |
| `GET` | `/api/devices` | 기기 목록 조회 (필터/페이지네이션) |
| `GET` | `/api/devices/{id}` | 기기 상세 조회 |
| `POST` | `/api/devices/{id}/commands` | 기기 명령 전송 (LOCK/WIPE/REBOOT/RESET_PASSWORD) |
| `PUT` | `/api/devices/{id}/policy` | 기기 정책 변경 |
| `PUT` | `/api/devices/{id}` | 기기 메타데이터 수정 (태그/메모/그룹) |
| `DELETE` | `/api/devices/{id}` | 기기 등록 해제 |

### 5.7 API 테스트 (curl 예시)

```bash
# ─── 정책 생성 ───
curl -X POST http://localhost:5000/api/policies \
  -H "Content-Type: application/json" \
  -d '{
    "policy_id": "default-policy",
    "display_name": "기본 정책",
    "description": "일반 업무용 기기에 적용하는 기본 정책",
    "policy_body": {
      "applications": [
        {
          "packageName": "com.example.myapp",
          "installType": "FORCE_INSTALLED",
          "defaultPermissionPolicy": "GRANT"
        }
      ],
      "factoryResetDisabled": true,
      "statusBarDisabled": false
    }
  }'

# ─── 정책 부분 수정 ───
curl -X PATCH http://localhost:5000/api/policies/default-policy \
  -H "Content-Type: application/json" \
  -d '{
    "policy_body": {
      "passwordRequirements": {
        "passwordMinimumLength": 8,
        "passwordQuality": "ALPHANUMERIC"
      }
    },
    "update_mask": "passwordRequirements"
  }'

# ─── 정책 목록 ───
curl http://localhost:5000/api/policies

# ─── Enrollment Token 생성 (QR 코드 포함) ───
curl -X POST http://localhost:5000/api/enrollment-tokens \
  -H "Content-Type: application/json" \
  -d '{
    "policy_id": "default-policy",
    "duration_seconds": 86400,
    "one_time_only": false,
    "wifi_ssid": "Company-WiFi",
    "wifi_password": "password123",
    "wifi_security_type": "WPA",
    "label": "사무실용"
  }'

# ─── QR 코드 이미지 다운로드 ───
curl http://localhost:5000/api/enrollment-tokens/1/qr -o enrollment_qr.png

# ─── QR 코드 Base64 조회 ───
curl "http://localhost:5000/api/enrollment-tokens/1/qr?format=base64"

# ─── 기기 목록 조회 (AMAPI 동기화) ───
curl "http://localhost:5000/api/devices?sync=true"

# ─── 기기 잠금 명령 ───
curl -X POST http://localhost:5000/api/devices/1/commands \
  -H "Content-Type: application/json" \
  -d '{"type": "LOCK"}'

# ─── 기기 비밀번호 초기화 ───
curl -X POST http://localhost:5000/api/devices/1/commands \
  -H "Content-Type: application/json" \
  -d '{"type": "RESET_PASSWORD", "new_password": "123456"}'

# ─── 기기 초기화 ───
curl -X POST http://localhost:5000/api/devices/1/commands \
  -H "Content-Type: application/json" \
  -d '{"type": "WIPE"}'

# ─── 기기 메타데이터 수정 ───
curl -X PUT http://localhost:5000/api/devices/1 \
  -H "Content-Type: application/json" \
  -d '{
    "tags": ["2층", "개발팀"],
    "notes": "김개발 업무용",
    "group_name": "development"
  }'

# ─── 기기 정책 변경 ───
curl -X PUT http://localhost:5000/api/devices/1/policy \
  -H "Content-Type: application/json" \
  -d '{"policy_id": "kiosk-mode"}'

# ─── 기기 등록 해제 (초기화 포함) ───
curl -X DELETE "http://localhost:5000/api/devices/1?wipe=true"

# ─── Enrollment Token 무효화 ───
curl -X DELETE http://localhost:5000/api/enrollment-tokens/1

# ─── 상태 확인 ───
curl http://localhost:5000/health
```

---

## 6. QR 코드 생성

### 6.1 QR 코드 페이로드 구조

Android 기기를 프로비저닝할 때 사용하는 QR 코드는 특정 JSON 구조를 따라야 한다. 이 JSON에는 Android Device Policy(Google DPC)의 설정과 enrollment token이 포함된다.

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
            "<실제 enrollment token 값>"
    },
    "android.app.extra.PROVISIONING_WIFI_SSID": "Company-WiFi",
    "android.app.extra.PROVISIONING_WIFI_PASSWORD": "wifi-password",
    "android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE": "WPA"
}
```

**각 필드 설명:**

| 필드 | 설명 | 필수 |
|---|---|---|
| `PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME` | Google DPC의 DeviceAdminReceiver 컴포넌트 이름. 고정값이다. | 예 |
| `PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM` | Google DPC APK의 서명 체크섬. 고정값이다. | 예 |
| `PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION` | Google DPC APK 다운로드 URL. Google Play에서 자동 다운로드한다. | 예 |
| `PROVISIONING_ADMIN_EXTRAS_BUNDLE` | DPC에 전달할 추가 데이터. enrollment token을 여기에 포함한다. | 예 |
| `PROVISIONING_WIFI_SSID` | 프로비저닝 시 자동 연결할 WiFi SSID | 아니오 |
| `PROVISIONING_WIFI_PASSWORD` | WiFi 비밀번호 | 아니오 |
| `PROVISIONING_WIFI_SECURITY_TYPE` | WiFi 보안 타입 (`WPA`, `WPA2`, `WEP`, `NONE`) | 아니오 |

### 6.2 QR 코드 생성 유틸리티 (전체 코드)

```python
# app/utils/qr_generator.py
import json
import io
import base64
import qrcode
from qrcode.constants import ERROR_CORRECT_M


def generate_qr_payload(token_value, wifi_ssid=None, wifi_password=None,
                         wifi_security_type='WPA'):
    """프로비저닝용 QR 코드 JSON 페이로드 생성

    enrollment token 값을 Android Device Policy가 인식하는
    QR 코드 JSON 포맷으로 변환한다.

    Args:
        token_value: AMAPI enrollment token 값
            (enrollmentTokens.create() 응답의 'value' 필드)
        wifi_ssid: WiFi SSID (선택, 지정 시 프로비저닝 중 자동 연결)
        wifi_password: WiFi 비밀번호 (선택)
        wifi_security_type: WiFi 보안 타입 (WPA, WPA2, WEP, NONE)

    Returns:
        JSON 문자열 (QR 코드에 인코딩할 내용)
    """
    payload = {
        'android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME':
            'com.google.android.apps.work.clouddpc/'
            '.receivers.CloudDeviceAdminReceiver',
        'android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM':
            'I5YvS0O5hXY46mb01BlRjq4oJJGs2kuUcHvVkAPEXlg',
        'android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION':
            'https://play.google.com/managed/downloadManagingApp?identifier=setup',
        'android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE': {
            'com.google.android.apps.work.clouddpc.EXTRA_ENROLLMENT_TOKEN':
                token_value
        },
    }

    # WiFi 설정 추가 (선택)
    if wifi_ssid:
        payload['android.app.extra.PROVISIONING_WIFI_SSID'] = wifi_ssid
        if wifi_password:
            payload['android.app.extra.PROVISIONING_WIFI_PASSWORD'] = wifi_password
        if wifi_security_type and wifi_security_type != 'NONE':
            payload['android.app.extra.PROVISIONING_WIFI_SECURITY_TYPE'] = (
                wifi_security_type
            )

    return json.dumps(payload, ensure_ascii=False)


def generate_qr_image_base64(qr_data, box_size=10, border=4):
    """QR 코드 이미지를 Base64 문자열로 생성

    HTML <img> 태그에서 직접 사용할 수 있는 data URI 형식으로 반환한다.
    예: <img src="data:image/png;base64,iVBORw0KGgo..." />

    Args:
        qr_data: QR 코드에 인코딩할 문자열 (JSON payload)
        box_size: 각 QR 모듈(점)의 픽셀 크기 (기본 10)
        border: QR 코드 주변 여백 모듈 수 (기본 4, QR 규격 최소값)

    Returns:
        'data:image/png;base64,...' 형식의 문자열
    """
    qr = qrcode.QRCode(
        version=None,              # 데이터 크기에 맞게 자동 결정
        error_correction=ERROR_CORRECT_M,  # 중간 수준 오류 보정 (15% 복원)
        box_size=box_size,
        border=border,
    )
    qr.add_data(qr_data)
    qr.make(fit=True)

    img = qr.make_image(fill_color='black', back_color='white')

    # BytesIO로 메모리에 PNG 저장
    buffer = io.BytesIO()
    img.save(buffer, format='PNG')
    buffer.seek(0)

    # Base64 인코딩
    img_base64 = base64.b64encode(buffer.getvalue()).decode('utf-8')
    return f'data:image/png;base64,{img_base64}'


def generate_qr_image_bytes(qr_data, box_size=10, border=4):
    """QR 코드 이미지를 PNG 바이트로 생성

    Flask의 send_file()과 함께 사용하거나 파일로 저장할 때 사용한다.

    Args:
        qr_data: QR 코드에 인코딩할 문자열
        box_size: 각 QR 모듈의 픽셀 크기
        border: QR 코드 주변 여백 모듈 수

    Returns:
        io.BytesIO 객체 (PNG 이미지 데이터)
    """
    qr = qrcode.QRCode(
        version=None,
        error_correction=ERROR_CORRECT_M,
        box_size=box_size,
        border=border,
    )
    qr.add_data(qr_data)
    qr.make(fit=True)

    img = qr.make_image(fill_color='black', back_color='white')

    buffer = io.BytesIO()
    img.save(buffer, format='PNG')
    buffer.seek(0)

    return buffer


def generate_qr_image_file(qr_data, output_path='enrollment_qr.png',
                            box_size=10, border=4):
    """QR 코드 이미지를 파일로 저장

    디버깅이나 배치 QR 생성 시 사용한다.

    Args:
        qr_data: QR 코드에 인코딩할 문자열
        output_path: 저장할 파일 경로
        box_size: 각 QR 모듈의 픽셀 크기
        border: QR 코드 주변 여백 모듈 수

    Returns:
        저장된 파일 경로
    """
    qr = qrcode.QRCode(
        version=None,
        error_correction=ERROR_CORRECT_M,
        box_size=box_size,
        border=border,
    )
    qr.add_data(qr_data)
    qr.make(fit=True)

    img = qr.make_image(fill_color='black', back_color='white')
    img.save(output_path)

    return output_path
```

### 6.3 QR 코드 오류 보정 수준

`qrcode` 라이브러리는 4가지 오류 보정 수준을 지원한다.

| 상수 | 수준 | 복원율 | 용도 |
|---|---|---|---|
| `ERROR_CORRECT_L` | Low | 7% | QR 크기 최소화가 중요할 때 |
| `ERROR_CORRECT_M` | Medium | 15% | **권장 (기본값)** - 일반적인 인쇄 환경 |
| `ERROR_CORRECT_Q` | Quartile | 25% | 인쇄 품질이 낮거나 스티커 부착 시 |
| `ERROR_CORRECT_H` | High | 30% | QR 코드 위에 로고를 넣을 때 |

프로비저닝 QR 코드는 JSON 데이터가 길어서 QR 코드 크기가 커진다. `ERROR_CORRECT_M`이 크기와 안정성의 균형점이다.

---

## 7. 배포 설정

### 7.1 Dockerfile

```dockerfile
# ─── 빌드 단계 ───
FROM python:3.12-slim AS builder

WORKDIR /app

# 시스템 의존성 (PostgreSQL 클라이언트, Pillow 빌드용)
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
    libjpeg-dev \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# Python 의존성 설치
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ─── 실행 단계 ───
FROM python:3.12-slim

WORKDIR /app

# 런타임 시스템 의존성만 설치
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    libjpeg62-turbo \
    && rm -rf /var/lib/apt/lists/*

# 빌드 단계에서 설치한 Python 패키지 복사
COPY --from=builder /install /usr/local

# 소스 코드 복사
COPY . .

# 비루트 사용자로 실행
RUN useradd -m appuser && chown -R appuser:appuser /app
USER appuser

# 환경변수
ENV FLASK_APP=run.py
ENV APP_ENV=production
ENV PYTHONUNBUFFERED=1

# 포트 노출
EXPOSE 5000

# 헬스 체크
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1

# Gunicorn으로 실행
CMD ["gunicorn", \
     "--bind", "0.0.0.0:5000", \
     "--workers", "4", \
     "--threads", "2", \
     "--timeout", "120", \
     "--access-logfile", "-", \
     "--error-logfile", "-", \
     "run:app"]
```

### 7.2 docker-compose.yml (개발 환경)

```yaml
# docker-compose.yml - 개발 환경
version: '3.8'

services:
  emm-server:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    environment:
      - APP_ENV=development
      - DATABASE_URL=sqlite:///emm_dev.db
      - GCP_PROJECT_ID=${GCP_PROJECT_ID}
      - ENTERPRISE_NAME=${ENTERPRISE_NAME}
      - SERVICE_ACCOUNT_KEY_PATH=/app/secrets/service-account-key.json
      - SECRET_KEY=${SECRET_KEY:-dev-secret-key}
    volumes:
      - ./app:/app/app                  # 소스 코드 핫 리로드
      - ./secrets:/app/secrets:ro       # 서비스 계정 키
    command: >
      python run.py
    restart: unless-stopped
```

### 7.3 docker-compose.prod.yml (운영 환경)

```yaml
# docker-compose.prod.yml - 운영 환경
version: '3.8'

services:
  emm-server:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    environment:
      - APP_ENV=production
      - DATABASE_URL=postgresql://emm:${DB_PASSWORD}@db:5432/emm_db
      - GCP_PROJECT_ID=${GCP_PROJECT_ID}
      - ENTERPRISE_NAME=${ENTERPRISE_NAME}
      - SERVICE_ACCOUNT_KEY_PATH=/app/secrets/service-account-key.json
      - SECRET_KEY=${SECRET_KEY}
      - PUBSUB_TOPIC=${PUBSUB_TOPIC}
      - PUBSUB_SUBSCRIPTION=${PUBSUB_SUBSCRIPTION}
    volumes:
      - ./secrets:/app/secrets:ro
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: '1.0'

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=emm
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=emm_db
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5432:5432"         # 로컬에서만 접근 허용
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U emm"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 256M

volumes:
  pgdata:
    driver: local
```

### 7.4 환경별 실행 명령

```bash
# ─── 개발 환경 (SQLite, 핫 리로드) ───
# 방법 1: 직접 실행
python run.py

# 방법 2: Docker Compose
docker compose up --build

# ─── 운영 환경 (PostgreSQL, Gunicorn) ───
# .env에 운영 환경 변수 설정 후
docker compose -f docker-compose.prod.yml up --build -d

# DB 마이그레이션 (운영 환경)
docker compose -f docker-compose.prod.yml exec emm-server flask db upgrade

# 로그 확인
docker compose -f docker-compose.prod.yml logs -f emm-server

# 서비스 중지
docker compose -f docker-compose.prod.yml down

# 서비스 중지 + 볼륨 삭제 (DB 데이터 포함)
# docker compose -f docker-compose.prod.yml down -v
```

### 7.5 GCP Cloud Run 배포 (선택)

```bash
# 1. Container Registry에 이미지 빌드 및 푸시
gcloud builds submit --tag gcr.io/${GCP_PROJECT_ID}/emm-server

# 2. Cloud Run 배포
gcloud run deploy emm-server \
  --image gcr.io/${GCP_PROJECT_ID}/emm-server \
  --platform managed \
  --region asia-northeast3 \
  --allow-unauthenticated \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 0 \
  --max-instances 5 \
  --set-env-vars "GCP_PROJECT_ID=${GCP_PROJECT_ID}" \
  --set-env-vars "ENTERPRISE_NAME=${ENTERPRISE_NAME}" \
  --set-env-vars "APP_ENV=production" \
  --set-secrets "SERVICE_ACCOUNT_KEY=service-account-key:latest"

# 3. 배포 확인
gcloud run services describe emm-server --region asia-northeast3
```

---

## 8. Phase 2 완료 체크리스트

### 프로젝트 설정

- [ ] 프로젝트 디렉토리 구조 생성 (`emm-server/`)
- [ ] `requirements.txt` 의존성 설치 확인
- [ ] `.env` 파일 작성 (GCP_PROJECT_ID, ENTERPRISE_NAME, SERVICE_ACCOUNT_KEY_PATH)
- [ ] `.gitignore`에 비밀 파일 등록 (서비스 계정 키, .env, *.db)
- [ ] Flask 앱 팩토리 구현 및 `python run.py`로 서버 기동 확인
- [ ] `curl http://localhost:5000/health`로 상태 확인

### AMAPI 클라이언트

- [ ] AMAPIClient 클래스 구현 (싱글톤, 인증, 재시도)
- [ ] 에러 핸들러 등록 (Google API 에러 -> JSON 응답 변환)
- [ ] `amapi.get_enterprise()` 호출로 인증 테스트 통과

### 데이터베이스

- [ ] SQLAlchemy 모델 정의 (Enterprise, Policy, EnrollmentToken, Device)
- [ ] `flask db init` / `flask db migrate` / `flask db upgrade` 실행
- [ ] DB 테이블 생성 확인

### API 엔드포인트

- [ ] `POST /api/enterprises` - Enterprise 생성 플로우 테스트
- [ ] `POST /api/policies` - 정책 생성 테스트
- [ ] `PATCH /api/policies/{id}` - 정책 부분 수정 테스트
- [ ] `GET /api/policies` - 정책 목록 조회 확인
- [ ] `POST /api/enrollment-tokens` - Enrollment Token 생성 확인
- [ ] `GET /api/enrollment-tokens/{id}/qr` - QR 코드 PNG 이미지 반환 확인
- [ ] `GET /api/enrollment-tokens/{id}/qr?format=base64` - QR 코드 Base64 확인
- [ ] `GET /api/devices?sync=true` - 기기 목록 조회 (AMAPI 동기화)
- [ ] `POST /api/devices/{id}/commands` - 기기 명령 (LOCK) 테스트
- [ ] `DELETE /api/devices/{id}` - 기기 삭제 테스트

### QR 코드

- [ ] QR 코드 생성 유틸리티 구현 (`qr_generator.py`)
- [ ] enrollment token -> QR payload JSON 변환 확인
- [ ] QR 코드 이미지 생성 (PNG, Base64)
- [ ] 인쇄용 HTML 페이지 확인

### 배포

- [ ] Dockerfile 작성 및 `docker build` 성공
- [ ] `docker-compose.yml` (개발) 작동 확인
- [ ] `docker-compose.prod.yml` (운영, PostgreSQL) 작동 확인
- [ ] (선택) Cloud Run 배포 테스트

---

## 이전/다음 단계

← [Phase 1: Google Cloud 프로젝트 설정](./phase-1-gcp-setup.md)

→ [Phase 3: 추가 앱 배포 (APK 설치)](./phase-3-app-deployment.md)
