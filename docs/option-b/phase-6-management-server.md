# Phase 6: 관리 서버 구축 (선택)

## 목표

DPC 앱을 원격으로 관리할 수 있는 백엔드 서버를 구축합니다. 웹 관리 콘솔에서 정책을 생성하고, FCM을 통해 기기에 명령을 전달하며, 기기 상태를 실시간으로 모니터링하는 전체 파이프라인을 구현합니다.

> **참고:** 이 Phase는 선택 사항입니다. DPC 앱만으로도 로컬 정책 적용, 앱 설치, 키오스크 모드 등 핵심 MDM 기능을 사용할 수 있습니다. 서버는 **다수의 기기를 중앙에서 원격 관리**해야 할 때 필요합니다.

---

## 6.1 서버 개요

### 6.1.1 왜 서버가 필요한가?

| 시나리오 | 서버 없이 (로컬 전용) | 서버 있을 때 (원격 관리) |
|----------|----------------------|------------------------|
| 정책 적용 | 앱 내 하드코딩 또는 수동 설정 | 웹 콘솔에서 원격 배포 |
| 앱 설치 | 수동 APK URL 입력 | 관리자가 웹에서 APK 등록 후 푸시 |
| 기기 잠금/초기화 | 물리적 접근 필요 | 웹 콘솔에서 원격 실행 |
| 기기 상태 확인 | 기기 화면에서만 확인 | 대시보드에서 전체 기기 모니터링 |
| 다수 기기 관리 | 불가 (기기별 개별 설정) | 정책 한 번으로 수백 대 적용 |

### 6.1.2 전체 아키텍처

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          관리자 영역                                     │
│                                                                         │
│  ┌──────────────┐    HTTPS     ┌──────────────────┐    FCM HTTP v1     │
│  │  웹 관리 콘솔  │───────────>│   백엔드 서버       │─────────────────┐  │
│  │  (React)     │<───────────│   (FastAPI)        │                  │  │
│  │              │   REST API  │                    │                  │  │
│  │  - 대시보드   │            │  ┌──────────────┐  │                  │  │
│  │  - 정책 관리  │            │  │ PostgreSQL   │  │                  │  │
│  │  - 기기 목록  │            │  │ (devices,    │  │                  │  │
│  │  - 명령 전송  │            │  │  policies,   │  │                  │  │
│  │  - 앱 관리   │            │  │  commands,   │  │                  │  │
│  │              │            │  │  apps,       │  │                  │  │
│  └──────────────┘            │  │  audit_log)  │  │                  │  │
│                               │  └──────────────┘  │                  │  │
│  ┌──────────────┐            │                    │                  │  │
│  │  APK 저장소   │            │  ┌──────────────┐  │                  │  │
│  │  (S3/로컬)   │            │  │ Redis        │  │                  │  │
│  │              │            │  │ (캐시/세션)    │  │                  │  │
│  └──────────────┘            │  └──────────────┘  │                  │  │
│                               └──────────────────┘                  │  │
└──────────────────────────────────────────────────────────────────────┼──┘
                                                                       │
                                     FCM Push                          │
┌──────────────────────────────────────────────────────────────────────┼──┐
│                                                                      ▼  │
│  ┌───────────────────────────────────────────────────────────────┐      │
│  │                  Custom DPC 앱 (Device Owner)                  │      │
│  │                                                               │      │
│  │  ┌────────────────┐  ┌─────────────────┐  ┌───────────────┐  │      │
│  │  │ PolicyFCM      │  │ DeviceRegistration│  │ StatusReporter│  │      │
│  │  │ Service        │  │ (서버 등록)       │  │ (상태 보고)    │  │      │
│  │  │ (FCM 수신)     │  │                  │  │               │  │      │
│  │  └────────────────┘  └─────────────────┘  └───────────────┘  │      │
│  │                                                               │      │
│  │  ┌────────────────┐  ┌─────────────────┐  ┌───────────────┐  │      │
│  │  │ DeviceInfo     │  │ CommandExecutor  │  │ PolicySync    │  │      │
│  │  │ Collector      │  │ (명령 실행)       │  │ Worker        │  │      │
│  │  │ (정보 수집)     │  │                  │  │ (정책 동기화)  │  │      │
│  │  └────────────────┘  └─────────────────┘  └───────────────┘  │      │
│  └───────────────────────────────────────────────────────────────┘      │
│                                                                         │
│                           Android 기기                                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.1.3 통신 흐름

```
관리자 → 웹 콘솔 → REST API → 서버 → DB 저장 → FCM 발송 → DPC 앱 수신
DPC 앱 → REST API → 서버 → DB 저장 → 웹 콘솔 갱신 (폴링 또는 WebSocket)
```

**주요 통신 경로:**

1. **관리자 → 기기 (명령 전달):** 웹 콘솔 → 서버 API → FCM → DPC 앱
2. **기기 → 서버 (상태 보고):** DPC 앱 → 서버 API (REST) → DB 저장
3. **기기 등록:** 프로비저닝 완료 → DPC가 서버에 `/api/devices/register` 호출
4. **정책 동기화:** FCM SYNC_POLICY 수신 → DPC가 `/api/devices/{id}/policy` 조회 → 로컬 적용

---

## 6.2 기술 스택

### 6.2.1 추천 기술 스택

| 계층 | 기술 | 선택 이유 |
|------|------|-----------|
| **백엔드 프레임워크** | Python FastAPI | 비동기 지원, 자동 OpenAPI 문서, 타입 힌트, 빠른 성능 |
| **데이터베이스 (운영)** | PostgreSQL 16 | JSONB 지원, 확장성, 안정성 |
| **데이터베이스 (개발)** | SQLite | 설치 불필요, 빠른 프로토타이핑 |
| **ORM** | SQLAlchemy 2.0 + Alembic | 비동기 지원, 마이그레이션 관리 |
| **푸시 알림** | Firebase Cloud Messaging (FCM) | Android 기본 지원, 무료 |
| **캐시/세션** | Redis 7 | 토큰 블랙리스트, API 응답 캐시 |
| **프론트엔드** | React 18 + TypeScript + Ant Design | 관리 콘솔에 적합한 컴포넌트 |
| **파일 저장** | 로컬 (개발) / AWS S3 (운영) | APK 파일 저장 |
| **컨테이너** | Docker + Docker Compose | 일관된 배포 환경 |
| **배포** | AWS EC2 또는 Firebase Cloud Run | 자유도/관리 편의성 선택 |
| **리버스 프록시** | Nginx | HTTPS 종단, 로드 밸런싱 |

### 6.2.2 대안 기술 스택

| 계층 | 대안 1 | 대안 2 |
|------|--------|--------|
| 백엔드 | Flask + Flask-RESTful | Node.js + Express + TypeScript |
| ORM | Peewee (경량) | Prisma (Node.js) |
| 프론트엔드 | Vue 3 + Vuetify | Next.js + shadcn/ui |
| 배포 | DigitalOcean Droplet | Google Cloud Run (서버리스) |

### 6.2.3 Python 의존성

```
# requirements.txt

# 웹 프레임워크
fastapi==0.115.12
uvicorn[standard]==0.34.2
python-multipart==0.0.20

# 데이터베이스
sqlalchemy[asyncio]==2.0.40
asyncpg==0.30.0          # PostgreSQL 비동기 드라이버
aiosqlite==0.21.0        # SQLite 비동기 드라이버 (개발용)
alembic==1.15.2          # DB 마이그레이션

# 인증
pyjwt==2.10.1
passlib[bcrypt]==1.7.4
python-jose==3.4.0

# Firebase
firebase-admin==6.7.0

# Redis
redis[hiredis]==5.3.0

# 유틸리티
pydantic==2.11.1
pydantic-settings==2.9.1
python-dotenv==1.1.0
httpx==0.28.1

# 파일 처리
aiofiles==24.1.0
python-magic==0.4.27

# 로깅
structlog==25.4.0

# 테스트
pytest==8.3.5
pytest-asyncio==0.26.0
httpx==0.28.1  # TestClient용
```

---

## 6.3 데이터베이스 스키마

### 6.3.1 ER 다이어그램

```
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│   policies   │       │   devices    │       │   commands   │
├──────────────┤       ├──────────────┤       ├──────────────┤
│ policy_id PK │<──┐   │ device_id PK │<──┐   │ command_id PK│
│ name         │   │   │ serial       │   │   │ device_id FK │──> devices
│ description  │   └──>│ policy_id FK │   │   │ type         │
│ config_json  │       │ model        │   │   │ payload      │
│ is_default   │       │ manufacturer │   │   │ status       │
│ created_at   │       │ os_version   │   │   │ result       │
│ updated_at   │       │ api_level    │   │   │ created_at   │
└──────────────┘       │ dpc_version  │   │   │ sent_at      │
                       │ fcm_token    │   │   │ delivered_at │
┌──────────────┐       │ api_key      │   │   │ executed_at  │
│    apps      │       │ last_seen    │   │   └──────────────┘
├──────────────┤       │ status       │   │
│ app_id PK    │       │ enrolled_at  │   │   ┌──────────────┐
│ package_name │       │ created_at   │   │   │  audit_log   │
│ app_name     │       │ updated_at   │   │   ├──────────────┤
│ version_code │       └──────────────┘   │   │ log_id PK    │
│ version_name │                          │   │ action       │
│ apk_url      │                          │   │ actor        │
│ file_size    │                          │   │ actor_type   │
│ checksum     │                          │   │ target_type  │
│ min_sdk      │                          │   │ target_id    │
│ is_active    │                          │   │ details      │
│ created_at   │                          │   │ ip_address   │
│ updated_at   │                          │   │ timestamp    │
└──────────────┘                          │   └──────────────┘
                                          │
┌──────────────┐                          │   ┌──────────────┐
│    admins    │                          │   │ device_apps  │
├──────────────┤                          │   ├──────────────┤
│ admin_id PK  │                          │   │ id PK        │
│ username     │                          └───│ device_id FK │
│ email        │                              │ package_name │
│ password_hash│                              │ app_name     │
│ role         │                              │ version_code │
│ is_active    │                              │ version_name │
│ last_login   │                              │ installed_at │
│ created_at   │                              │ updated_at   │
└──────────────┘                              └──────────────┘
```

### 6.3.2 SQL CREATE 문 (PostgreSQL)

```sql
-- ════════════════════════════════════════════════════════════════
-- 관리 서버 데이터베이스 스키마
-- 대상 DB: PostgreSQL 16
-- 문자셋: UTF-8
-- ════════════════════════════════════════════════════════════════

-- 확장 기능 활성화
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ────────────────────────────────────────────────────────────────
-- 1. admins (관리자)
-- ────────────────────────────────────────────────────────────────
CREATE TABLE admins (
    admin_id    UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    username    VARCHAR(50)  NOT NULL UNIQUE,
    email       VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role        VARCHAR(20)  NOT NULL DEFAULT 'admin'
                CHECK (role IN ('super_admin', 'admin', 'viewer')),
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    last_login  TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_admins_username ON admins(username);
CREATE INDEX idx_admins_email ON admins(email);

-- ────────────────────────────────────────────────────────────────
-- 2. policies (정책)
-- ────────────────────────────────────────────────────────────────
CREATE TABLE policies (
    policy_id   UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name        VARCHAR(100) NOT NULL,
    description TEXT,
    config_json JSONB NOT NULL DEFAULT '{}'::jsonb,
    is_default  BOOLEAN NOT NULL DEFAULT FALSE,
    created_by  UUID REFERENCES admins(admin_id),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_policies_name ON policies(name);
CREATE INDEX idx_policies_is_default ON policies(is_default);

-- config_json 예시:
-- Phase 3의 DevicePolicy 모델(@Serializable)과 동일한 키 이름을 사용합니다.
-- DPC 앱이 이 JSON을 DevicePolicy 객체로 직접 역직렬화합니다.
-- {
--   "password_min_length": 6,
--   "password_complexity": "high",
--   "restrictions": {
--     "disable_camera": false,
--     "disable_screen_capture": true,
--     "disable_usb_file_transfer": false,
--     "disable_install_apps": true,
--     "disable_uninstall_apps": true,
--     "disable_bluetooth": false,
--     "disable_wifi_config": false,
--     "disable_factory_reset": true,
--     "disable_safe_boot": true,
--     "disable_add_user": true,
--     "disable_adjust_volume": false
--   },
--   "kiosk": {
--     "enabled": false,
--     "packages": ["com.example.kioskapp"],
--     "lock_task_features": 0
--   },
--   "system_update": {
--     "policy": "WINDOWED",
--     "start_minutes": 120,
--     "end_minutes": 300
--   },
--   "apps": {
--     "required": ["com.example.app1", "com.example.app2"],
--     "blocked": ["com.example.blocked"],
--     "auto_update": true
--   }
-- }

-- ────────────────────────────────────────────────────────────────
-- 3. devices (기기)
-- ────────────────────────────────────────────────────────────────
CREATE TABLE devices (
    device_id    UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    -- 기기 식별 정보
    device_uid   VARCHAR(64) NOT NULL UNIQUE,  -- DPC 앱이 생성한 고유 ID
    serial       VARCHAR(50),
    imei         VARCHAR(20),
    -- 기기 하드웨어 정보
    model        VARCHAR(100),
    manufacturer VARCHAR(100),
    brand        VARCHAR(100),
    hardware     VARCHAR(100),
    -- 소프트웨어 정보
    os_version   VARCHAR(20),
    api_level    INTEGER,
    security_patch VARCHAR(20),
    build_number VARCHAR(100),
    dpc_version_code INTEGER,
    dpc_version_name VARCHAR(20),
    -- 네트워크/푸시
    fcm_token    TEXT,
    api_key      VARCHAR(64) NOT NULL UNIQUE,
    -- 관리 상태
    policy_id    UUID REFERENCES policies(policy_id),
    status       VARCHAR(20) NOT NULL DEFAULT 'pending'
                 CHECK (status IN ('pending', 'active', 'inactive', 'wiped', 'lost')),
    policy_applied BOOLEAN NOT NULL DEFAULT FALSE,
    policy_applied_at TIMESTAMPTZ,
    -- 최근 상태
    last_seen    TIMESTAMPTZ,
    last_ip      VARCHAR(45),
    battery_level INTEGER,
    storage_free_mb BIGINT,
    -- 타임스탬프
    enrolled_at  TIMESTAMPTZ,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_devices_device_uid ON devices(device_uid);
CREATE INDEX idx_devices_serial ON devices(serial);
CREATE INDEX idx_devices_status ON devices(status);
CREATE INDEX idx_devices_policy_id ON devices(policy_id);
CREATE INDEX idx_devices_last_seen ON devices(last_seen);
CREATE INDEX idx_devices_api_key ON devices(api_key);

-- ────────────────────────────────────────────────────────────────
-- 4. apps (관리 앱)
-- ────────────────────────────────────────────────────────────────
CREATE TABLE apps (
    app_id       UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    package_name VARCHAR(255) NOT NULL,
    app_name     VARCHAR(100) NOT NULL,
    version_code INTEGER NOT NULL,
    version_name VARCHAR(50) NOT NULL,
    apk_url      TEXT NOT NULL,
    file_size    BIGINT,
    checksum     VARCHAR(64) NOT NULL,  -- SHA-256
    min_sdk      INTEGER,
    description  TEXT,
    is_active    BOOLEAN NOT NULL DEFAULT TRUE,
    uploaded_by  UUID REFERENCES admins(admin_id),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    -- 같은 패키지의 같은 버전은 중복 불가
    UNIQUE(package_name, version_code)
);

CREATE INDEX idx_apps_package_name ON apps(package_name);
CREATE INDEX idx_apps_is_active ON apps(is_active);

-- ────────────────────────────────────────────────────────────────
-- 5. commands (원격 명령)
-- ────────────────────────────────────────────────────────────────
CREATE TABLE commands (
    command_id   UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    device_id    UUID NOT NULL REFERENCES devices(device_id) ON DELETE CASCADE,
    type         VARCHAR(30) NOT NULL
                 CHECK (type IN (
                     'LOCK', 'WIPE', 'REBOOT',
                     'INSTALL_APP', 'UNINSTALL_APP',
                     'SYNC_POLICY', 'SET_KIOSK',
                     'CLEAR_DATA', 'SET_PASSWORD',
                     'SEND_MESSAGE', 'RING'
                 )),
    payload      JSONB DEFAULT '{}'::jsonb,
    status       VARCHAR(20) NOT NULL DEFAULT 'PENDING'
                 CHECK (status IN ('PENDING', 'SENT', 'DELIVERED', 'EXECUTED', 'FAILED', 'EXPIRED')),
    result       JSONB,           -- 실행 결과 (성공/실패 상세)
    error_message TEXT,
    issued_by    UUID REFERENCES admins(admin_id),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    sent_at      TIMESTAMPTZ,     -- FCM 발송 시각
    delivered_at TIMESTAMPTZ,     -- 기기 수신 확인 시각
    executed_at  TIMESTAMPTZ,     -- 실행 완료 시각
    expires_at   TIMESTAMPTZ      -- 만료 시각 (이후 무시)
);

CREATE INDEX idx_commands_device_id ON commands(device_id);
CREATE INDEX idx_commands_status ON commands(status);
CREATE INDEX idx_commands_type ON commands(type);
CREATE INDEX idx_commands_created_at ON commands(created_at DESC);

-- ────────────────────────────────────────────────────────────────
-- 6. device_apps (기기별 설치된 앱)
-- ────────────────────────────────────────────────────────────────
CREATE TABLE device_apps (
    id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    device_id    UUID NOT NULL REFERENCES devices(device_id) ON DELETE CASCADE,
    package_name VARCHAR(255) NOT NULL,
    app_name     VARCHAR(100),
    version_code INTEGER,
    version_name VARCHAR(50),
    is_system    BOOLEAN DEFAULT FALSE,
    installed_at TIMESTAMPTZ,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(device_id, package_name)
);

CREATE INDEX idx_device_apps_device_id ON device_apps(device_id);
CREATE INDEX idx_device_apps_package ON device_apps(package_name);

-- ────────────────────────────────────────────────────────────────
-- 7. audit_log (감사 로그)
-- ────────────────────────────────────────────────────────────────
CREATE TABLE audit_log (
    log_id      UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    action      VARCHAR(50) NOT NULL,  -- 예: 'DEVICE_REGISTERED', 'POLICY_CREATED', 'COMMAND_SENT'
    actor       VARCHAR(255),          -- 실행자 (관리자 이메일 또는 device_uid)
    actor_type  VARCHAR(10) NOT NULL DEFAULT 'admin'
                CHECK (actor_type IN ('admin', 'device', 'system')),
    target_type VARCHAR(20),           -- 대상 타입 (device, policy, app, command)
    target_id   VARCHAR(36),           -- 대상 UUID
    details     JSONB,                 -- 상세 정보
    ip_address  VARCHAR(45),
    user_agent  TEXT,
    timestamp   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_log_action ON audit_log(action);
CREATE INDEX idx_audit_log_actor ON audit_log(actor);
CREATE INDEX idx_audit_log_target ON audit_log(target_type, target_id);
CREATE INDEX idx_audit_log_timestamp ON audit_log(timestamp DESC);

-- 오래된 로그 자동 삭제를 위한 파티셔닝 (선택)
-- audit_log를 월별로 파티셔닝하면 오래된 데이터 정리가 용이합니다.

-- ────────────────────────────────────────────────────────────────
-- 8. 트리거: updated_at 자동 갱신
-- ────────────────────────────────────────────────────────────────
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_admins_updated_at
    BEFORE UPDATE ON admins
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_policies_updated_at
    BEFORE UPDATE ON policies
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_devices_updated_at
    BEFORE UPDATE ON devices
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_apps_updated_at
    BEFORE UPDATE ON apps
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- ────────────────────────────────────────────────────────────────
-- 9. 초기 데이터
-- ────────────────────────────────────────────────────────────────

-- 기본 관리자 (비밀번호: admin123 - 반드시 운영 전 변경)
INSERT INTO admins (username, email, password_hash, role)
VALUES (
    'admin',
    'admin@example.com',
    '$2b$12$LJ3m4ys3Lz0YVfNJK5RXxeZbXHzGQN5V1qJ4K5mGvZzL8v6Y2jCKe',
    'super_admin'
);

-- 기본 정책
INSERT INTO policies (name, description, config_json, is_default)
VALUES (
    'Default Policy',
    '기본 정책 - 최소한의 제한',
    '{
        "password": {
            "require_complexity": "PASSWORD_COMPLEXITY_LOW",
            "min_length": 4
        },
        "restrictions": {
            "camera_disabled": false,
            "screen_capture_disabled": false,
            "usb_file_transfer_disabled": false,
            "install_apps_disabled": false,
            "factory_reset_disabled": true
        },
        "kiosk": {
            "enabled": false,
            "packages": [],
            "lock_task_features": 0
        },
        "system_update": {
            "policy": "AUTOMATIC"
        }
    }'::jsonb,
    TRUE
);
```

### 6.3.3 SQLAlchemy 모델 (Python)

```python
# app/models.py

import uuid
from datetime import datetime
from typing import Optional

from sqlalchemy import (
    Boolean, Column, DateTime, ForeignKey, Integer, BigInteger,
    String, Text, func, Enum as SAEnum, CheckConstraint, UniqueConstraint,
)
from sqlalchemy.dialects.postgresql import UUID, JSONB
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    pass


class Admin(Base):
    __tablename__ = "admins"

    admin_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    username: Mapped[str] = mapped_column(String(50), unique=True, nullable=False)
    email: Mapped[str] = mapped_column(String(255), unique=True, nullable=False)
    password_hash: Mapped[str] = mapped_column(String(255), nullable=False)
    role: Mapped[str] = mapped_column(
        String(20), nullable=False, default="admin"
    )
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    last_login: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )


class Policy(Base):
    __tablename__ = "policies"

    policy_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    name: Mapped[str] = mapped_column(String(100), nullable=False)
    description: Mapped[Optional[str]] = mapped_column(Text)
    config_json: Mapped[dict] = mapped_column(JSONB, default=dict)
    is_default: Mapped[bool] = mapped_column(Boolean, default=False)
    created_by: Mapped[Optional[uuid.UUID]] = mapped_column(
        UUID(as_uuid=True), ForeignKey("admins.admin_id")
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )

    # 관계
    devices: Mapped[list["Device"]] = relationship(back_populates="policy")


class Device(Base):
    __tablename__ = "devices"

    device_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    # 기기 식별
    device_uid: Mapped[str] = mapped_column(String(64), unique=True, nullable=False)
    serial: Mapped[Optional[str]] = mapped_column(String(50))
    imei: Mapped[Optional[str]] = mapped_column(String(20))
    # 하드웨어
    model: Mapped[Optional[str]] = mapped_column(String(100))
    manufacturer: Mapped[Optional[str]] = mapped_column(String(100))
    brand: Mapped[Optional[str]] = mapped_column(String(100))
    hardware: Mapped[Optional[str]] = mapped_column(String(100))
    # 소프트웨어
    os_version: Mapped[Optional[str]] = mapped_column(String(20))
    api_level: Mapped[Optional[int]] = mapped_column(Integer)
    security_patch: Mapped[Optional[str]] = mapped_column(String(20))
    build_number: Mapped[Optional[str]] = mapped_column(String(100))
    dpc_version_code: Mapped[Optional[int]] = mapped_column(Integer)
    dpc_version_name: Mapped[Optional[str]] = mapped_column(String(20))
    # 네트워크
    fcm_token: Mapped[Optional[str]] = mapped_column(Text)
    api_key: Mapped[str] = mapped_column(String(64), unique=True, nullable=False)
    # 관리 상태
    policy_id: Mapped[Optional[uuid.UUID]] = mapped_column(
        UUID(as_uuid=True), ForeignKey("policies.policy_id")
    )
    status: Mapped[str] = mapped_column(String(20), default="pending")
    policy_applied: Mapped[bool] = mapped_column(Boolean, default=False)
    policy_applied_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))
    # 최근 상태
    last_seen: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))
    last_ip: Mapped[Optional[str]] = mapped_column(String(45))
    battery_level: Mapped[Optional[int]] = mapped_column(Integer)
    storage_free_mb: Mapped[Optional[int]] = mapped_column(BigInteger)
    # 타임스탬프
    enrolled_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )

    # 관계
    policy: Mapped[Optional["Policy"]] = relationship(back_populates="devices")
    commands: Mapped[list["Command"]] = relationship(back_populates="device")
    installed_apps: Mapped[list["DeviceApp"]] = relationship(back_populates="device")


class App(Base):
    __tablename__ = "apps"

    app_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    package_name: Mapped[str] = mapped_column(String(255), nullable=False)
    app_name: Mapped[str] = mapped_column(String(100), nullable=False)
    version_code: Mapped[int] = mapped_column(Integer, nullable=False)
    version_name: Mapped[str] = mapped_column(String(50), nullable=False)
    apk_url: Mapped[str] = mapped_column(Text, nullable=False)
    file_size: Mapped[Optional[int]] = mapped_column(BigInteger)
    checksum: Mapped[str] = mapped_column(String(64), nullable=False)  # SHA-256
    min_sdk: Mapped[Optional[int]] = mapped_column(Integer)
    description: Mapped[Optional[str]] = mapped_column(Text)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    uploaded_by: Mapped[Optional[uuid.UUID]] = mapped_column(
        UUID(as_uuid=True), ForeignKey("admins.admin_id")
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )

    __table_args__ = (
        UniqueConstraint("package_name", "version_code", name="uq_app_version"),
    )


class Command(Base):
    __tablename__ = "commands"

    command_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    device_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("devices.device_id", ondelete="CASCADE"),
        nullable=False,
    )
    type: Mapped[str] = mapped_column(String(30), nullable=False)
    payload: Mapped[dict] = mapped_column(JSONB, default=dict)
    status: Mapped[str] = mapped_column(String(20), default="PENDING")
    result: Mapped[Optional[dict]] = mapped_column(JSONB)
    error_message: Mapped[Optional[str]] = mapped_column(Text)
    issued_by: Mapped[Optional[uuid.UUID]] = mapped_column(
        UUID(as_uuid=True), ForeignKey("admins.admin_id")
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
    sent_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))
    delivered_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))
    executed_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))
    expires_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))

    # 관계
    device: Mapped["Device"] = relationship(back_populates="commands")


class DeviceApp(Base):
    __tablename__ = "device_apps"

    id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    device_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("devices.device_id", ondelete="CASCADE"),
        nullable=False,
    )
    package_name: Mapped[str] = mapped_column(String(255), nullable=False)
    app_name: Mapped[Optional[str]] = mapped_column(String(100))
    version_code: Mapped[Optional[int]] = mapped_column(Integer)
    version_name: Mapped[Optional[str]] = mapped_column(String(50))
    is_system: Mapped[bool] = mapped_column(Boolean, default=False)
    installed_at: Mapped[Optional[datetime]] = mapped_column(DateTime(timezone=True))
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), onupdate=func.now()
    )

    __table_args__ = (
        UniqueConstraint("device_id", "package_name", name="uq_device_app"),
    )

    # 관계
    device: Mapped["Device"] = relationship(back_populates="installed_apps")


class AuditLog(Base):
    __tablename__ = "audit_log"

    log_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    action: Mapped[str] = mapped_column(String(50), nullable=False)
    actor: Mapped[Optional[str]] = mapped_column(String(255))
    actor_type: Mapped[str] = mapped_column(String(10), default="admin")
    target_type: Mapped[Optional[str]] = mapped_column(String(20))
    target_id: Mapped[Optional[str]] = mapped_column(String(36))
    details: Mapped[Optional[dict]] = mapped_column(JSONB)
    ip_address: Mapped[Optional[str]] = mapped_column(String(45))
    user_agent: Mapped[Optional[str]] = mapped_column(Text)
    timestamp: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
```

---

## 6.4 REST API 설계

### 6.4.1 API 엔드포인트 목록

| Method | 경로 | 인증 | 설명 |
|--------|------|------|------|
| `POST` | `/api/auth/login` | 없음 | 관리자 로그인 |
| `POST` | `/api/auth/refresh` | JWT | 토큰 갱신 |
| `POST` | `/api/devices/register` | 없음* | 기기 등록 |
| `GET` | `/api/devices` | JWT | 기기 목록 |
| `GET` | `/api/devices/{id}` | JWT | 기기 상세 |
| `DELETE` | `/api/devices/{id}` | JWT | 기기 삭제 |
| `GET` | `/api/devices/{id}/policy` | API Key | 기기 정책 조회 |
| `POST` | `/api/devices/{id}/status` | API Key | 기기 상태 보고 |
| `POST` | `/api/devices/{id}/commands` | JWT | 원격 명령 전송 |
| `GET` | `/api/devices/{id}/commands` | JWT | 명령 이력 조회 |
| `PUT` | `/api/commands/{id}/result` | API Key | 명령 결과 보고 |
| `GET` | `/api/policies` | JWT | 정책 목록 |
| `POST` | `/api/policies` | JWT | 정책 생성 |
| `GET` | `/api/policies/{id}` | JWT | 정책 상세 |
| `PUT` | `/api/policies/{id}` | JWT | 정책 수정 |
| `DELETE` | `/api/policies/{id}` | JWT | 정책 삭제 |
| `POST` | `/api/policies/{id}/assign` | JWT | 정책 할당 (기기에) |
| `GET` | `/api/apps` | JWT | 앱 목록 |
| `POST` | `/api/apps` | JWT | 앱 등록 (APK 업로드) |
| `GET` | `/api/apps/{id}` | JWT | 앱 상세 |
| `DELETE` | `/api/apps/{id}` | JWT | 앱 삭제 |
| `GET` | `/api/audit-log` | JWT | 감사 로그 조회 |

> \* 기기 등록은 프로비저닝 토큰(서버에서 미리 생성한 등록 코드)으로 인증합니다.

### 6.4.2 API Request/Response 상세

#### (1) `POST /api/auth/login` - 관리자 로그인

**Request:**
```json
{
    "username": "admin",
    "password": "admin123"
}
```

**Response (200):**
```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "bearer",
    "expires_in": 3600,
    "admin": {
        "admin_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "username": "admin",
        "email": "admin@example.com",
        "role": "super_admin"
    }
}
```

**Response (401):**
```json
{
    "detail": "Invalid username or password"
}
```

#### (2) `POST /api/devices/register` - 기기 등록

DPC 앱이 프로비저닝 완료 후 호출합니다.

**Request:**
```json
{
    "device_uid": "dpc_a1b2c3d4e5f6789012345678",
    "serial": "R5CR90XXXXX",
    "imei": "351234567890123",
    "model": "SM-A536N",
    "manufacturer": "samsung",
    "brand": "samsung",
    "hardware": "exynos1280",
    "os_version": "14",
    "api_level": 34,
    "security_patch": "2025-12-01",
    "build_number": "UP1A.231005.007",
    "dpc_version_code": 1,
    "dpc_version_name": "1.0.0",
    "fcm_token": "dGhpcyBpcyBhIGZjbSB0b2tlbg==:APA91bH..."
}
```

**Response (201):**
```json
{
    "device_id": "d1e2f3a4-b5c6-7890-1234-567890abcdef",
    "api_key": "dk_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6",
    "policy": {
        "policy_id": "p1o2l3i4-c5y6-7890-abcd-ef1234567890",
        "name": "Default Policy",
        "config_json": {
            "password": {
                "require_complexity": "PASSWORD_COMPLEXITY_LOW",
                "min_length": 4
            },
            "restrictions": {
                "camera_disabled": false,
                "factory_reset_disabled": true
            },
            "kiosk": {
                "enabled": false
            }
        }
    },
    "message": "Device registered successfully"
}
```

**Response (409):**
```json
{
    "detail": "Device with this device_uid already registered",
    "device_id": "d1e2f3a4-b5c6-7890-1234-567890abcdef"
}
```

#### (3) `GET /api/devices` - 기기 목록

**Query Parameters:**
- `status` (선택): `active`, `inactive`, `pending`, `wiped`, `lost`
- `policy_id` (선택): 특정 정책이 할당된 기기
- `search` (선택): 시리얼, 모델명 검색
- `page` (선택, 기본 1): 페이지 번호
- `size` (선택, 기본 20): 페이지 크기

**Response (200):**
```json
{
    "items": [
        {
            "device_id": "d1e2f3a4-b5c6-7890-1234-567890abcdef",
            "device_uid": "dpc_a1b2c3d4e5f6789012345678",
            "serial": "R5CR90XXXXX",
            "model": "SM-A536N",
            "manufacturer": "samsung",
            "os_version": "14",
            "api_level": 34,
            "dpc_version_name": "1.0.0",
            "status": "active",
            "policy_name": "Default Policy",
            "policy_applied": true,
            "last_seen": "2026-04-08T10:30:00Z",
            "battery_level": 85,
            "storage_free_mb": 12800,
            "enrolled_at": "2026-04-01T09:00:00Z"
        }
    ],
    "total": 42,
    "page": 1,
    "size": 20,
    "pages": 3
}
```

#### (4) `GET /api/devices/{id}` - 기기 상세

**Response (200):**
```json
{
    "device_id": "d1e2f3a4-b5c6-7890-1234-567890abcdef",
    "device_uid": "dpc_a1b2c3d4e5f6789012345678",
    "serial": "R5CR90XXXXX",
    "imei": "351234567890123",
    "model": "SM-A536N",
    "manufacturer": "samsung",
    "brand": "samsung",
    "hardware": "exynos1280",
    "os_version": "14",
    "api_level": 34,
    "security_patch": "2025-12-01",
    "build_number": "UP1A.231005.007",
    "dpc_version_code": 1,
    "dpc_version_name": "1.0.0",
    "status": "active",
    "policy": {
        "policy_id": "p1o2l3i4-c5y6-7890-abcd-ef1234567890",
        "name": "Default Policy",
        "applied": true,
        "applied_at": "2026-04-01T09:05:00Z"
    },
    "last_seen": "2026-04-08T10:30:00Z",
    "last_ip": "192.168.1.100",
    "battery_level": 85,
    "storage_free_mb": 12800,
    "installed_apps": [
        {
            "package_name": "com.example.app1",
            "app_name": "Example App",
            "version_code": 10,
            "version_name": "2.1.0",
            "is_system": false
        }
    ],
    "recent_commands": [
        {
            "command_id": "c1m2d3a4-5678-90ab-cdef-123456789012",
            "type": "SYNC_POLICY",
            "status": "EXECUTED",
            "created_at": "2026-04-08T09:00:00Z",
            "executed_at": "2026-04-08T09:00:05Z"
        }
    ],
    "enrolled_at": "2026-04-01T09:00:00Z",
    "created_at": "2026-04-01T09:00:00Z"
}
```

#### (5) `GET /api/devices/{id}/policy` - 기기 정책 조회

DPC 앱이 호출합니다 (API Key 인증).

**Headers:**
```
Authorization: Bearer dk_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6
```

**Response (200):**
```json
{
    "policy_id": "p1o2l3i4-c5y6-7890-abcd-ef1234567890",
    "name": "Default Policy",
    "config": {
        "password": {
            "require_complexity": "PASSWORD_COMPLEXITY_LOW",
            "min_length": 4
        },
        "restrictions": {
            "camera_disabled": false,
            "screen_capture_disabled": false,
            "usb_file_transfer_disabled": false,
            "install_apps_disabled": false,
            "uninstall_apps_disabled": false,
            "bluetooth_disabled": false,
            "wifi_config_disabled": false,
            "factory_reset_disabled": true,
            "safe_boot_disabled": true,
            "add_user_disabled": true,
            "adjust_volume_disabled": false
        },
        "kiosk": {
            "enabled": false,
            "packages": [],
            "lock_task_features": 0
        },
        "system_update": {
            "policy": "AUTOMATIC"
        },
        "apps": {
            "required": ["com.example.app1"],
            "blocked": [],
            "auto_update": true
        }
    },
    "updated_at": "2026-04-08T08:00:00Z"
}
```

#### (6) `POST /api/devices/{id}/status` - 기기 상태 보고

DPC 앱이 주기적으로 호출합니다 (15분~1시간 간격).

**Headers:**
```
Authorization: Bearer dk_a1b2c3d4...
```

**Request:**
```json
{
    "battery_level": 85,
    "battery_charging": true,
    "storage_total_mb": 57344,
    "storage_used_mb": 44544,
    "storage_free_mb": 12800,
    "network": {
        "type": "WIFI",
        "wifi_ssid": "Office_5G",
        "ip_address": "192.168.1.100",
        "mac_address": "AA:BB:CC:DD:EE:FF"
    },
    "location": {
        "latitude": 37.5665,
        "longitude": 126.9780,
        "accuracy": 15.0,
        "timestamp": "2026-04-08T10:29:50Z"
    },
    "installed_apps": [
        {
            "package_name": "com.example.app1",
            "app_name": "Example App",
            "version_code": 10,
            "version_name": "2.1.0",
            "is_system": false
        },
        {
            "package_name": "com.android.chrome",
            "app_name": "Chrome",
            "version_code": 6531,
            "version_name": "124.0.6367.82",
            "is_system": true
        }
    ],
    "policy_applied": true,
    "policy_id": "p1o2l3i4-c5y6-7890-abcd-ef1234567890",
    "dpc_version_code": 1,
    "dpc_version_name": "1.0.0",
    "fcm_token": "dGhpcyBpcyBhIGZjbSB0b2tlbg==:APA91bH...",
    "uptime_seconds": 345600
}
```

**Response (200):**
```json
{
    "status": "ok",
    "pending_commands": [
        {
            "command_id": "c1m2d3a4-5678-90ab-cdef-123456789012",
            "type": "SYNC_POLICY",
            "payload": {},
            "created_at": "2026-04-08T10:25:00Z"
        }
    ],
    "server_time": "2026-04-08T10:30:01Z"
}
```

> **핵심:** 상태 보고 응답에 대기 중인 명령(pending_commands)을 포함합니다. FCM이 실패해도 폴링 방식으로 명령을 수신할 수 있는 폴백 메커니즘입니다.

#### (7) `POST /api/devices/{id}/commands` - 원격 명령 전송

**Request (기기 잠금):**
```json
{
    "type": "LOCK",
    "payload": {
        "message": "관리자에 의해 잠금되었습니다.",
        "phone_number": "010-1234-5678"
    }
}
```

**Request (공장 초기화):**
```json
{
    "type": "WIPE",
    "payload": {
        "reason": "기기 분실 신고",
        "wipe_external_storage": true,
        "wipe_reset_protection_data": false
    }
}
```

**Request (앱 설치):**
```json
{
    "type": "INSTALL_APP",
    "payload": {
        "package_name": "com.example.app1",
        "app_id": "a1p2p3i4-d5e6-7890-abcd-ef1234567890",
        "apk_url": "https://server.example.com/apks/com.example.app1-v10.apk",
        "checksum": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2",
        "version_code": 10,
        "version_name": "2.1.0"
    }
}
```

**Request (키오스크 모드 설정):**
```json
{
    "type": "SET_KIOSK",
    "payload": {
        "enabled": true,
        "packages": ["com.example.kioskapp"],
        "lock_task_features": 16
    }
}
```

**Request (정책 동기화):**
```json
{
    "type": "SYNC_POLICY",
    "payload": {}
}
```

**Response (201):**
```json
{
    "command_id": "c1m2d3a4-5678-90ab-cdef-123456789012",
    "device_id": "d1e2f3a4-b5c6-7890-1234-567890abcdef",
    "type": "LOCK",
    "status": "SENT",
    "created_at": "2026-04-08T10:35:00Z",
    "message": "Command sent via FCM"
}
```

**Response (503 - FCM 발송 실패):**
```json
{
    "command_id": "c1m2d3a4-5678-90ab-cdef-123456789012",
    "device_id": "d1e2f3a4-b5c6-7890-1234-567890abcdef",
    "type": "LOCK",
    "status": "PENDING",
    "created_at": "2026-04-08T10:35:00Z",
    "message": "FCM delivery failed. Command queued for next device check-in."
}
```

#### (8) `GET /api/policies` - 정책 목록

**Response (200):**
```json
{
    "items": [
        {
            "policy_id": "p1o2l3i4-c5y6-7890-abcd-ef1234567890",
            "name": "Default Policy",
            "description": "기본 정책 - 최소한의 제한",
            "is_default": true,
            "device_count": 35,
            "created_at": "2026-04-01T00:00:00Z",
            "updated_at": "2026-04-08T08:00:00Z"
        },
        {
            "policy_id": "p2o3l4i5-c6y7-8901-bcde-f12345678901",
            "name": "Kiosk Policy",
            "description": "키오스크 전용 정책",
            "is_default": false,
            "device_count": 7,
            "created_at": "2026-04-05T12:00:00Z",
            "updated_at": "2026-04-07T15:30:00Z"
        }
    ],
    "total": 2
}
```

#### (9) `POST /api/policies` - 정책 생성

**Request:**
```json
{
    "name": "High Security Policy",
    "description": "고보안 환경용 정책",
    "config_json": {
        "password": {
            "require_complexity": "PASSWORD_COMPLEXITY_HIGH",
            "min_length": 8
        },
        "restrictions": {
            "camera_disabled": true,
            "screen_capture_disabled": true,
            "usb_file_transfer_disabled": true,
            "install_apps_disabled": true,
            "uninstall_apps_disabled": true,
            "bluetooth_disabled": true,
            "wifi_config_disabled": true,
            "factory_reset_disabled": true,
            "safe_boot_disabled": true,
            "add_user_disabled": true,
            "adjust_volume_disabled": false
        },
        "kiosk": {
            "enabled": false
        },
        "system_update": {
            "policy": "WINDOWED",
            "start_minutes": 120,
            "end_minutes": 300
        }
    }
}
```

**Response (201):**
```json
{
    "policy_id": "p3o4l5i6-c7y8-9012-cdef-234567890123",
    "name": "High Security Policy",
    "description": "고보안 환경용 정책",
    "config_json": { ... },
    "is_default": false,
    "created_at": "2026-04-08T11:00:00Z"
}
```

#### (10) `PUT /api/policies/{id}` - 정책 수정

**Request:**
```json
{
    "name": "High Security Policy v2",
    "config_json": {
        "password": {
            "require_complexity": "PASSWORD_COMPLEXITY_HIGH",
            "min_length": 10
        },
        "restrictions": {
            "camera_disabled": true,
            "screen_capture_disabled": true,
            "usb_file_transfer_disabled": true,
            "install_apps_disabled": true,
            "uninstall_apps_disabled": true,
            "bluetooth_disabled": false,
            "wifi_config_disabled": true,
            "factory_reset_disabled": true,
            "safe_boot_disabled": true,
            "add_user_disabled": true,
            "adjust_volume_disabled": false
        }
    },
    "notify_devices": true
}
```

> `notify_devices: true`이면 해당 정책이 할당된 모든 기기에 FCM `SYNC_POLICY` 명령을 자동 발송합니다.

**Response (200):**
```json
{
    "policy_id": "p3o4l5i6-c7y8-9012-cdef-234567890123",
    "name": "High Security Policy v2",
    "config_json": { ... },
    "updated_at": "2026-04-08T11:30:00Z",
    "notified_devices": 12
}
```

#### (11) `GET /api/apps` - 앱 목록

**Response (200):**
```json
{
    "items": [
        {
            "app_id": "a1p2p3i4-d5e6-7890-abcd-ef1234567890",
            "package_name": "com.example.app1",
            "app_name": "Example App",
            "version_code": 10,
            "version_name": "2.1.0",
            "file_size": 15728640,
            "checksum": "a1b2c3d4e5f6...",
            "is_active": true,
            "created_at": "2026-04-05T10:00:00Z"
        }
    ],
    "total": 1
}
```

#### (12) `POST /api/apps` - 앱 등록 (APK 업로드)

**Request:** `multipart/form-data`
```
file: (APK 바이너리)
package_name: com.example.app1
app_name: Example App
version_code: 10
version_name: 2.1.0
description: 예제 앱
min_sdk: 28
```

**Response (201):**
```json
{
    "app_id": "a1p2p3i4-d5e6-7890-abcd-ef1234567890",
    "package_name": "com.example.app1",
    "app_name": "Example App",
    "version_code": 10,
    "version_name": "2.1.0",
    "apk_url": "https://server.example.com/apks/com.example.app1-v10.apk",
    "file_size": 15728640,
    "checksum": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2",
    "created_at": "2026-04-08T12:00:00Z"
}
```

### 6.4.3 완전한 FastAPI 서버 코드

#### 프로젝트 구조

```
server/
├── app/
│   ├── __init__.py
│   ├── main.py                    # FastAPI 앱 진입점
│   ├── config.py                  # 환경 설정
│   ├── database.py                # DB 연결 관리
│   ├── models.py                  # SQLAlchemy 모델 (6.3.3에서 정의)
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── auth.py                # 인증 스키마
│   │   ├── device.py              # 기기 스키마
│   │   ├── policy.py              # 정책 스키마
│   │   ├── command.py             # 명령 스키마
│   │   └── app.py                 # 앱 스키마
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth.py                # 인증 라우터
│   │   ├── devices.py             # 기기 라우터
│   │   ├── policies.py            # 정책 라우터
│   │   ├── commands.py            # 명령 라우터
│   │   ├── apps.py                # 앱 라우터
│   │   └── audit.py               # 감사 로그 라우터
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth_service.py        # 인증 비즈니스 로직
│   │   ├── device_service.py      # 기기 비즈니스 로직
│   │   ├── policy_service.py      # 정책 비즈니스 로직
│   │   ├── command_service.py     # 명령 비즈니스 로직
│   │   ├── fcm_service.py         # FCM 발송
│   │   └── audit_service.py       # 감사 로그
│   ├── middleware/
│   │   ├── __init__.py
│   │   └── auth_middleware.py     # 인증 미들웨어
│   └── utils/
│       ├── __init__.py
│       ├── security.py            # JWT, 해싱
│       └── helpers.py             # 유틸리티 함수
├── alembic/                       # DB 마이그레이션
│   ├── versions/
│   └── env.py
├── alembic.ini
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
```

#### `app/config.py` - 환경 설정

```python
# app/config.py

from pydantic_settings import BaseSettings
from functools import lru_cache


class Settings(BaseSettings):
    """애플리케이션 환경 설정."""

    # 앱 기본 설정
    APP_NAME: str = "MDM Management Server"
    APP_VERSION: str = "1.0.0"
    DEBUG: bool = False
    API_PREFIX: str = "/api"

    # 데이터베이스
    DATABASE_URL: str = "postgresql+asyncpg://mdm:mdm_password@localhost:5432/mdm_db"
    # 개발용 SQLite: "sqlite+aiosqlite:///./mdm_dev.db"

    # Redis
    REDIS_URL: str = "redis://localhost:6379/0"

    # JWT 설정
    JWT_SECRET_KEY: str = "your-super-secret-key-change-this-in-production"
    JWT_ALGORITHM: str = "HS256"
    JWT_ACCESS_TOKEN_EXPIRE_MINUTES: int = 60
    JWT_REFRESH_TOKEN_EXPIRE_DAYS: int = 7

    # Firebase
    FIREBASE_CREDENTIALS_PATH: str = "./firebase-service-account.json"
    FIREBASE_PROJECT_ID: str = "your-firebase-project-id"

    # 파일 업로드
    UPLOAD_DIR: str = "./uploads/apks"
    MAX_APK_SIZE_MB: int = 200
    SERVER_BASE_URL: str = "http://localhost:8000"

    # CORS
    CORS_ORIGINS: list[str] = ["http://localhost:3000", "http://localhost:5173"]

    class Config:
        env_file = ".env"
        case_sensitive = True


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

#### `app/database.py` - 데이터베이스 연결

```python
# app/database.py

from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker
from app.config import get_settings

settings = get_settings()

engine = create_async_engine(
    settings.DATABASE_URL,
    echo=settings.DEBUG,
    pool_size=20,
    max_overflow=10,
    pool_timeout=30,
    pool_recycle=1800,
)

AsyncSessionLocal = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)


async def get_db() -> AsyncSession:
    """FastAPI Dependency: DB 세션을 제공합니다."""
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()
```

#### `app/schemas/device.py` - Pydantic 스키마

```python
# app/schemas/device.py

from datetime import datetime
from typing import Optional
from uuid import UUID

from pydantic import BaseModel, Field


# ── 기기 등록 ──────────────────────────────────────────────

class DeviceRegisterRequest(BaseModel):
    """DPC 앱이 프로비저닝 완료 후 전송하는 기기 등록 요청."""

    device_uid: str = Field(..., description="DPC 앱이 생성한 기기 고유 ID")
    serial: Optional[str] = Field(None, description="기기 시리얼 번호")
    imei: Optional[str] = Field(None, description="IMEI 번호")
    model: Optional[str] = Field(None, description="기기 모델명")
    manufacturer: Optional[str] = Field(None, description="제조사")
    brand: Optional[str] = Field(None, description="브랜드")
    hardware: Optional[str] = Field(None, description="하드웨어")
    os_version: Optional[str] = Field(None, description="Android 버전")
    api_level: Optional[int] = Field(None, description="API 레벨")
    security_patch: Optional[str] = Field(None, description="보안 패치 날짜")
    build_number: Optional[str] = Field(None, description="빌드 번호")
    dpc_version_code: Optional[int] = Field(None, description="DPC 버전 코드")
    dpc_version_name: Optional[str] = Field(None, description="DPC 버전 이름")
    fcm_token: Optional[str] = Field(None, description="FCM 토큰")


class DeviceRegisterResponse(BaseModel):
    """기기 등록 응답. api_key를 발급합니다."""

    device_id: UUID
    api_key: str
    policy: Optional[dict] = None
    message: str = "Device registered successfully"


# ── 기기 상태 보고 ──────────────────────────────────────────

class NetworkInfo(BaseModel):
    type: Optional[str] = None          # WIFI, CELLULAR, ETHERNET
    wifi_ssid: Optional[str] = None
    ip_address: Optional[str] = None
    mac_address: Optional[str] = None

class LocationInfo(BaseModel):
    latitude: Optional[float] = None
    longitude: Optional[float] = None
    accuracy: Optional[float] = None
    timestamp: Optional[datetime] = None

class InstalledAppInfo(BaseModel):
    package_name: str
    app_name: Optional[str] = None
    version_code: Optional[int] = None
    version_name: Optional[str] = None
    is_system: bool = False

class DeviceStatusRequest(BaseModel):
    """DPC 앱이 주기적으로 보고하는 기기 상태."""

    battery_level: Optional[int] = None
    battery_charging: Optional[bool] = None
    storage_total_mb: Optional[int] = None
    storage_used_mb: Optional[int] = None
    storage_free_mb: Optional[int] = None
    network: Optional[NetworkInfo] = None
    location: Optional[LocationInfo] = None
    installed_apps: Optional[list[InstalledAppInfo]] = None
    policy_applied: Optional[bool] = None
    policy_id: Optional[str] = None
    dpc_version_code: Optional[int] = None
    dpc_version_name: Optional[str] = None
    fcm_token: Optional[str] = None
    uptime_seconds: Optional[int] = None


class PendingCommandItem(BaseModel):
    command_id: UUID
    type: str
    payload: dict = {}
    created_at: datetime

class DeviceStatusResponse(BaseModel):
    status: str = "ok"
    pending_commands: list[PendingCommandItem] = []
    server_time: datetime


# ── 기기 목록/상세 ──────────────────────────────────────────

class DeviceListItem(BaseModel):
    device_id: UUID
    device_uid: str
    serial: Optional[str]
    model: Optional[str]
    manufacturer: Optional[str]
    os_version: Optional[str]
    api_level: Optional[int]
    dpc_version_name: Optional[str]
    status: str
    policy_name: Optional[str]
    policy_applied: bool
    last_seen: Optional[datetime]
    battery_level: Optional[int]
    storage_free_mb: Optional[int]
    enrolled_at: Optional[datetime]

    class Config:
        from_attributes = True

class DeviceListResponse(BaseModel):
    items: list[DeviceListItem]
    total: int
    page: int
    size: int
    pages: int
```

#### `app/schemas/command.py` - 명령 스키마

```python
# app/schemas/command.py

from datetime import datetime
from typing import Optional
from uuid import UUID
from enum import Enum

from pydantic import BaseModel, Field


class CommandType(str, Enum):
    LOCK = "LOCK"
    WIPE = "WIPE"
    REBOOT = "REBOOT"
    INSTALL_APP = "INSTALL_APP"
    UNINSTALL_APP = "UNINSTALL_APP"
    SYNC_POLICY = "SYNC_POLICY"
    SET_KIOSK = "SET_KIOSK"
    CLEAR_DATA = "CLEAR_DATA"
    SET_PASSWORD = "SET_PASSWORD"
    SEND_MESSAGE = "SEND_MESSAGE"
    RING = "RING"


class CommandStatus(str, Enum):
    PENDING = "PENDING"
    SENT = "SENT"
    DELIVERED = "DELIVERED"
    EXECUTED = "EXECUTED"
    FAILED = "FAILED"
    EXPIRED = "EXPIRED"


class CommandCreateRequest(BaseModel):
    """원격 명령 생성 요청."""
    type: CommandType
    payload: dict = Field(default_factory=dict)
    expires_in_minutes: Optional[int] = Field(
        None,
        description="명령 만료 시간(분). None이면 만료 없음."
    )


class CommandCreateResponse(BaseModel):
    command_id: UUID
    device_id: UUID
    type: str
    status: str
    created_at: datetime
    message: str


class CommandResultRequest(BaseModel):
    """DPC 앱이 보고하는 명령 실행 결과."""
    status: CommandStatus  # EXECUTED 또는 FAILED
    result: Optional[dict] = None
    error_message: Optional[str] = None
    executed_at: datetime


class CommandDetailResponse(BaseModel):
    command_id: UUID
    device_id: UUID
    type: str
    payload: dict
    status: str
    result: Optional[dict]
    error_message: Optional[str]
    created_at: datetime
    sent_at: Optional[datetime]
    delivered_at: Optional[datetime]
    executed_at: Optional[datetime]

    class Config:
        from_attributes = True
```

#### `app/schemas/policy.py` - 정책 스키마

```python
# app/schemas/policy.py

from datetime import datetime
from typing import Optional
from uuid import UUID

from pydantic import BaseModel, Field


class PolicyCreateRequest(BaseModel):
    name: str = Field(..., max_length=100)
    description: Optional[str] = None
    config_json: dict = Field(default_factory=dict)
    is_default: bool = False


class PolicyUpdateRequest(BaseModel):
    name: Optional[str] = Field(None, max_length=100)
    description: Optional[str] = None
    config_json: Optional[dict] = None
    notify_devices: bool = False  # True면 할당된 기기에 SYNC_POLICY 발송


class PolicyResponse(BaseModel):
    policy_id: UUID
    name: str
    description: Optional[str]
    config_json: dict
    is_default: bool
    device_count: int = 0
    created_at: datetime
    updated_at: datetime

    class Config:
        from_attributes = True


class PolicyAssignRequest(BaseModel):
    """정책을 기기에 할당."""
    device_ids: list[UUID]
    notify: bool = True  # 할당 후 SYNC_POLICY 발송
```

#### `app/schemas/auth.py` - 인증 스키마

```python
# app/schemas/auth.py

from typing import Optional
from uuid import UUID
from pydantic import BaseModel


class LoginRequest(BaseModel):
    username: str
    password: str


class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"
    expires_in: int
    admin: "AdminInfo"


class AdminInfo(BaseModel):
    admin_id: UUID
    username: str
    email: str
    role: str


class RefreshTokenRequest(BaseModel):
    refresh_token: str
```

#### `app/utils/security.py` - 보안 유틸리티

```python
# app/utils/security.py

import secrets
from datetime import datetime, timedelta, timezone
from typing import Optional
from uuid import UUID

import jwt
from passlib.context import CryptContext

from app.config import get_settings

settings = get_settings()
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_password(password: str) -> str:
    """비밀번호 해싱."""
    return pwd_context.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    """비밀번호 검증."""
    return pwd_context.verify(plain_password, hashed_password)


def create_access_token(admin_id: UUID, role: str) -> str:
    """JWT Access Token 생성."""
    expire = datetime.now(timezone.utc) + timedelta(
        minutes=settings.JWT_ACCESS_TOKEN_EXPIRE_MINUTES
    )
    payload = {
        "sub": str(admin_id),
        "role": role,
        "type": "access",
        "exp": expire,
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, settings.JWT_SECRET_KEY, algorithm=settings.JWT_ALGORITHM)


def create_refresh_token(admin_id: UUID) -> str:
    """JWT Refresh Token 생성."""
    expire = datetime.now(timezone.utc) + timedelta(
        days=settings.JWT_REFRESH_TOKEN_EXPIRE_DAYS
    )
    payload = {
        "sub": str(admin_id),
        "type": "refresh",
        "exp": expire,
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, settings.JWT_SECRET_KEY, algorithm=settings.JWT_ALGORITHM)


def decode_token(token: str) -> Optional[dict]:
    """JWT 토큰 디코딩."""
    try:
        payload = jwt.decode(
            token,
            settings.JWT_SECRET_KEY,
            algorithms=[settings.JWT_ALGORITHM],
        )
        return payload
    except jwt.ExpiredSignatureError:
        return None
    except jwt.InvalidTokenError:
        return None


def generate_api_key() -> str:
    """기기용 API Key 생성 (dk_ 접두사 + 64자 랜덤 문자열)."""
    return f"dk_{secrets.token_urlsafe(48)}"
```

#### `app/middleware/auth_middleware.py` - 인증 미들웨어

```python
# app/middleware/auth_middleware.py

from typing import Optional
from uuid import UUID

from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models import Admin, Device
from app.utils.security import decode_token

security = HTTPBearer()


async def get_current_admin(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db),
) -> Admin:
    """
    JWT 토큰에서 현재 관리자를 추출합니다.
    웹 콘솔에서 호출하는 모든 API에 사용합니다.
    """
    token = credentials.credentials
    payload = decode_token(token)

    if payload is None or payload.get("type") != "access":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
            headers={"WWW-Authenticate": "Bearer"},
        )

    admin_id = payload.get("sub")
    if not admin_id:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token payload",
        )

    result = await db.execute(
        select(Admin).where(Admin.admin_id == UUID(admin_id))
    )
    admin = result.scalar_one_or_none()

    if admin is None or not admin.is_active:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Admin not found or inactive",
        )

    return admin


async def get_current_device(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db),
) -> Device:
    """
    API Key에서 현재 기기를 추출합니다.
    DPC 앱에서 호출하는 API에 사용합니다.
    API Key 형식: dk_xxx...
    """
    api_key = credentials.credentials

    if not api_key.startswith("dk_"):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid API key format",
        )

    result = await db.execute(
        select(Device).where(Device.api_key == api_key)
    )
    device = result.scalar_one_or_none()

    if device is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid API key",
        )

    return device


def require_role(*roles: str):
    """
    특정 역할만 접근 가능하도록 제한합니다.

    사용 예: @router.get("/admin-only", dependencies=[Depends(require_role("super_admin"))])
    """
    async def role_checker(admin: Admin = Depends(get_current_admin)):
        if admin.role not in roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Requires one of roles: {', '.join(roles)}",
            )
        return admin
    return role_checker
```

#### `app/services/fcm_service.py` - FCM 서비스

```python
# app/services/fcm_service.py

import json
import logging
from typing import Optional

import firebase_admin
from firebase_admin import credentials, messaging

from app.config import get_settings

logger = logging.getLogger(__name__)
settings = get_settings()

# Firebase 앱 초기화 (한 번만)
_firebase_app: Optional[firebase_admin.App] = None


def _init_firebase():
    """Firebase Admin SDK 초기화."""
    global _firebase_app
    if _firebase_app is None:
        cred = credentials.Certificate(settings.FIREBASE_CREDENTIALS_PATH)
        _firebase_app = firebase_admin.initialize_app(cred)
        logger.info("Firebase Admin SDK initialized")


def send_command_to_device(
    fcm_token: str,
    command_id: str,
    command_type: str,
    payload: dict,
) -> bool:
    """
    FCM을 통해 기기에 명령을 전송합니다.

    data message만 사용합니다 (notification 아님).
    data message는 앱이 백그라운드에 있어도 onMessageReceived()가 호출됩니다.

    Args:
        fcm_token: 대상 기기의 FCM 토큰
        command_id: 명령 UUID (결과 보고 시 사용)
        command_type: 명령 타입 (LOCK, WIPE, SYNC_POLICY 등)
        payload: 명령 추가 데이터

    Returns:
        True: 발송 성공, False: 발송 실패
    """
    _init_firebase()

    try:
        # data 메시지 구성 (모든 값은 문자열이어야 함)
        data = {
            "command_id": str(command_id),
            "command_type": command_type,
            "payload": json.dumps(payload),
            "timestamp": str(int(__import__("time").time())),
        }

        message = messaging.Message(
            data=data,
            token=fcm_token,
            android=messaging.AndroidConfig(
                # 높은 우선순위: 기기가 Doze 모드에서도 즉시 수신
                priority="high",
                # TTL: 24시간 (기기가 오프라인이면 FCM이 이 기간 동안 보관)
                ttl=86400,
            ),
        )

        # FCM 발송
        response = messaging.send(message)
        logger.info(
            f"FCM sent successfully: command={command_id}, "
            f"type={command_type}, response={response}"
        )
        return True

    except messaging.UnregisteredError:
        # FCM 토큰이 만료됨 -> DB에서 토큰 무효화 필요
        logger.warning(
            f"FCM token unregistered for command={command_id}. "
            f"Token needs refresh."
        )
        return False

    except messaging.SenderIdMismatchError:
        logger.error(
            f"FCM sender ID mismatch for command={command_id}. "
            f"Check Firebase project configuration."
        )
        return False

    except Exception as e:
        logger.error(
            f"FCM send failed: command={command_id}, error={e}"
        )
        return False


def send_to_multiple_devices(
    fcm_tokens: list[str],
    command_type: str,
    payload: dict,
) -> dict:
    """
    여러 기기에 동시에 명령을 전송합니다.
    정책 변경 시 해당 정책이 적용된 모든 기기에 알림을 보낼 때 사용합니다.

    Returns:
        {"success_count": int, "failure_count": int, "failed_tokens": list[str]}
    """
    _init_firebase()

    if not fcm_tokens:
        return {"success_count": 0, "failure_count": 0, "failed_tokens": []}

    data = {
        "command_type": command_type,
        "payload": json.dumps(payload),
        "timestamp": str(int(__import__("time").time())),
    }

    message = messaging.MulticastMessage(
        data=data,
        tokens=fcm_tokens,
        android=messaging.AndroidConfig(
            priority="high",
            ttl=86400,
        ),
    )

    try:
        response = messaging.send_each_for_multicast(message)
        failed_tokens = []
        for i, send_response in enumerate(response.responses):
            if not send_response.success:
                failed_tokens.append(fcm_tokens[i])

        result = {
            "success_count": response.success_count,
            "failure_count": response.failure_count,
            "failed_tokens": failed_tokens,
        }
        logger.info(
            f"FCM multicast: type={command_type}, "
            f"success={response.success_count}, failure={response.failure_count}"
        )
        return result

    except Exception as e:
        logger.error(f"FCM multicast failed: {e}")
        return {
            "success_count": 0,
            "failure_count": len(fcm_tokens),
            "failed_tokens": fcm_tokens,
        }
```

#### `app/services/command_service.py` - 명령 서비스

```python
# app/services/command_service.py

import logging
from datetime import datetime, timedelta, timezone
from typing import Optional
from uuid import UUID

from sqlalchemy import select, update
from sqlalchemy.ext.asyncio import AsyncSession

from app.models import Command, Device
from app.schemas.command import CommandCreateRequest, CommandStatus
from app.services.fcm_service import send_command_to_device

logger = logging.getLogger(__name__)


async def create_and_send_command(
    db: AsyncSession,
    device_id: UUID,
    request: CommandCreateRequest,
    issued_by: Optional[UUID] = None,
) -> Command:
    """
    명령을 생성하고 FCM으로 발송합니다.

    흐름:
    1. DB에 명령 레코드 생성 (status=PENDING)
    2. 기기의 FCM 토큰 조회
    3. FCM 발송 시도
    4. 성공 시 status=SENT, 실패 시 status=PENDING 유지
    """
    # 1. 기기 조회
    result = await db.execute(
        select(Device).where(Device.device_id == device_id)
    )
    device = result.scalar_one_or_none()
    if device is None:
        raise ValueError(f"Device not found: {device_id}")

    # 2. 명령 레코드 생성
    expires_at = None
    if request.expires_in_minutes:
        expires_at = datetime.now(timezone.utc) + timedelta(
            minutes=request.expires_in_minutes
        )

    command = Command(
        device_id=device_id,
        type=request.type.value,
        payload=request.payload,
        status=CommandStatus.PENDING.value,
        issued_by=issued_by,
        expires_at=expires_at,
    )
    db.add(command)
    await db.flush()  # command_id 생성

    # 3. FCM 발송
    fcm_success = False
    if device.fcm_token:
        fcm_success = send_command_to_device(
            fcm_token=device.fcm_token,
            command_id=str(command.command_id),
            command_type=request.type.value,
            payload=request.payload,
        )

    # 4. 상태 업데이트
    if fcm_success:
        command.status = CommandStatus.SENT.value
        command.sent_at = datetime.now(timezone.utc)
    else:
        # FCM 실패 → PENDING 유지 (다음 상태 보고 시 폴링으로 전달)
        logger.warning(
            f"FCM failed for command {command.command_id}. "
            f"Will be delivered on next device check-in."
        )

    await db.flush()
    return command


async def get_pending_commands(
    db: AsyncSession, device_id: UUID
) -> list[Command]:
    """
    기기에 대한 미전달 명령을 조회합니다.
    상태 보고 응답에 포함하여 폴링 방식으로 전달합니다.
    """
    now = datetime.now(timezone.utc)
    result = await db.execute(
        select(Command)
        .where(
            Command.device_id == device_id,
            Command.status.in_([
                CommandStatus.PENDING.value,
                CommandStatus.SENT.value,
            ]),
            # 만료되지 않은 명령만
            (Command.expires_at.is_(None)) | (Command.expires_at > now),
        )
        .order_by(Command.created_at.asc())
    )
    return list(result.scalars().all())


async def update_command_result(
    db: AsyncSession,
    command_id: UUID,
    status: str,
    result_data: Optional[dict] = None,
    error_message: Optional[str] = None,
) -> Optional[Command]:
    """명령 실행 결과를 업데이트합니다."""
    stmt = (
        update(Command)
        .where(Command.command_id == command_id)
        .values(
            status=status,
            result=result_data,
            error_message=error_message,
            executed_at=datetime.now(timezone.utc),
        )
        .returning(Command)
    )
    result = await db.execute(stmt)
    return result.scalar_one_or_none()
```

#### `app/services/audit_service.py` - 감사 로그 서비스

```python
# app/services/audit_service.py

from typing import Optional
from sqlalchemy.ext.asyncio import AsyncSession
from app.models import AuditLog


async def log_action(
    db: AsyncSession,
    action: str,
    actor: Optional[str] = None,
    actor_type: str = "admin",
    target_type: Optional[str] = None,
    target_id: Optional[str] = None,
    details: Optional[dict] = None,
    ip_address: Optional[str] = None,
    user_agent: Optional[str] = None,
):
    """
    감사 로그를 기록합니다.

    action 예시:
        ADMIN_LOGIN, ADMIN_LOGOUT,
        DEVICE_REGISTERED, DEVICE_DELETED,
        POLICY_CREATED, POLICY_UPDATED, POLICY_DELETED, POLICY_ASSIGNED,
        COMMAND_SENT, COMMAND_EXECUTED, COMMAND_FAILED,
        APP_UPLOADED, APP_DELETED
    """
    audit = AuditLog(
        action=action,
        actor=actor,
        actor_type=actor_type,
        target_type=target_type,
        target_id=target_id,
        details=details,
        ip_address=ip_address,
        user_agent=user_agent,
    )
    db.add(audit)
    await db.flush()
    return audit
```

#### `app/routers/devices.py` - 기기 라우터

```python
# app/routers/devices.py

import logging
from datetime import datetime, timezone
from typing import Optional
from uuid import UUID

from fastapi import APIRouter, Depends, HTTPException, Query, Request, status
from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectinload

from app.database import get_db
from app.middleware.auth_middleware import get_current_admin, get_current_device
from app.models import Admin, Command, Device, DeviceApp, Policy
from app.schemas.command import CommandCreateRequest, CommandStatus
from app.schemas.device import (
    DeviceListItem,
    DeviceListResponse,
    DeviceRegisterRequest,
    DeviceRegisterResponse,
    DeviceStatusRequest,
    DeviceStatusResponse,
    PendingCommandItem,
)
from app.services.audit_service import log_action
from app.services.command_service import create_and_send_command, get_pending_commands
from app.utils.security import generate_api_key

logger = logging.getLogger(__name__)
router = APIRouter(prefix="/api/devices", tags=["devices"])


# ── 기기 등록 (DPC 앱이 호출) ─────────────────────────────

@router.post(
    "/register",
    response_model=DeviceRegisterResponse,
    status_code=status.HTTP_201_CREATED,
)
async def register_device(
    request: DeviceRegisterRequest,
    http_request: Request,
    db: AsyncSession = Depends(get_db),
):
    """
    DPC 앱이 프로비저닝 완료 후 서버에 기기를 등록합니다.

    - 기기 고유 ID(device_uid)로 중복 등록을 방지합니다.
    - API Key를 발급하여 이후 기기 인증에 사용합니다.
    - 기본(default) 정책을 자동 할당합니다.
    """
    # 중복 확인
    existing = await db.execute(
        select(Device).where(Device.device_uid == request.device_uid)
    )
    if existing.scalar_one_or_none():
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="Device with this device_uid already registered",
        )

    # 기본 정책 조회
    default_policy_result = await db.execute(
        select(Policy).where(Policy.is_default.is_(True)).limit(1)
    )
    default_policy = default_policy_result.scalar_one_or_none()

    # API Key 생성
    api_key = generate_api_key()

    # 기기 생성
    device = Device(
        device_uid=request.device_uid,
        serial=request.serial,
        imei=request.imei,
        model=request.model,
        manufacturer=request.manufacturer,
        brand=request.brand,
        hardware=request.hardware,
        os_version=request.os_version,
        api_level=request.api_level,
        security_patch=request.security_patch,
        build_number=request.build_number,
        dpc_version_code=request.dpc_version_code,
        dpc_version_name=request.dpc_version_name,
        fcm_token=request.fcm_token,
        api_key=api_key,
        policy_id=default_policy.policy_id if default_policy else None,
        status="active",
        enrolled_at=datetime.now(timezone.utc),
        last_seen=datetime.now(timezone.utc),
        last_ip=http_request.client.host if http_request.client else None,
    )
    db.add(device)
    await db.flush()

    # 감사 로그
    await log_action(
        db=db,
        action="DEVICE_REGISTERED",
        actor=request.device_uid,
        actor_type="device",
        target_type="device",
        target_id=str(device.device_id),
        details={
            "model": request.model,
            "serial": request.serial,
            "os_version": request.os_version,
        },
        ip_address=http_request.client.host if http_request.client else None,
    )

    # 응답 구성
    policy_data = None
    if default_policy:
        policy_data = {
            "policy_id": str(default_policy.policy_id),
            "name": default_policy.name,
            "config_json": default_policy.config_json,
        }

    return DeviceRegisterResponse(
        device_id=device.device_id,
        api_key=api_key,
        policy=policy_data,
    )


# ── 기기 목록 (관리자용) ─────────────────────────────────

@router.get("", response_model=DeviceListResponse)
async def list_devices(
    status_filter: Optional[str] = Query(None, alias="status"),
    policy_id: Optional[UUID] = None,
    search: Optional[str] = None,
    page: int = Query(1, ge=1),
    size: int = Query(20, ge=1, le=100),
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """기기 목록을 조회합니다."""
    query = select(Device).outerjoin(Policy)

    # 필터
    if status_filter:
        query = query.where(Device.status == status_filter)
    if policy_id:
        query = query.where(Device.policy_id == policy_id)
    if search:
        search_term = f"%{search}%"
        query = query.where(
            (Device.serial.ilike(search_term))
            | (Device.model.ilike(search_term))
            | (Device.device_uid.ilike(search_term))
        )

    # 총 개수
    count_query = select(func.count()).select_from(query.subquery())
    total = (await db.execute(count_query)).scalar() or 0

    # 페이징 및 정렬
    query = query.order_by(Device.last_seen.desc().nullslast())
    query = query.offset((page - 1) * size).limit(size)

    result = await db.execute(query)
    devices = result.scalars().all()

    items = []
    for d in devices:
        # 정책 이름을 위한 별도 조회 (또는 join으로 처리)
        policy_name = None
        if d.policy_id:
            p = await db.execute(
                select(Policy.name).where(Policy.policy_id == d.policy_id)
            )
            policy_name = p.scalar_one_or_none()

        items.append(DeviceListItem(
            device_id=d.device_id,
            device_uid=d.device_uid,
            serial=d.serial,
            model=d.model,
            manufacturer=d.manufacturer,
            os_version=d.os_version,
            api_level=d.api_level,
            dpc_version_name=d.dpc_version_name,
            status=d.status,
            policy_name=policy_name,
            policy_applied=d.policy_applied,
            last_seen=d.last_seen,
            battery_level=d.battery_level,
            storage_free_mb=d.storage_free_mb,
            enrolled_at=d.enrolled_at,
        ))

    pages = (total + size - 1) // size
    return DeviceListResponse(
        items=items, total=total, page=page, size=size, pages=pages
    )


# ── 기기 상세 (관리자용) ─────────────────────────────────

@router.get("/{device_id}")
async def get_device(
    device_id: UUID,
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """기기 상세 정보를 조회합니다."""
    result = await db.execute(
        select(Device).where(Device.device_id == device_id)
    )
    device = result.scalar_one_or_none()
    if not device:
        raise HTTPException(status_code=404, detail="Device not found")

    # 정책 정보
    policy_info = None
    if device.policy_id:
        p = await db.execute(
            select(Policy).where(Policy.policy_id == device.policy_id)
        )
        policy = p.scalar_one_or_none()
        if policy:
            policy_info = {
                "policy_id": str(policy.policy_id),
                "name": policy.name,
                "applied": device.policy_applied,
                "applied_at": (
                    device.policy_applied_at.isoformat()
                    if device.policy_applied_at else None
                ),
            }

    # 설치된 앱
    apps_result = await db.execute(
        select(DeviceApp).where(DeviceApp.device_id == device_id)
    )
    installed_apps = [
        {
            "package_name": a.package_name,
            "app_name": a.app_name,
            "version_code": a.version_code,
            "version_name": a.version_name,
            "is_system": a.is_system,
        }
        for a in apps_result.scalars().all()
    ]

    # 최근 명령
    cmds_result = await db.execute(
        select(Command)
        .where(Command.device_id == device_id)
        .order_by(Command.created_at.desc())
        .limit(10)
    )
    recent_commands = [
        {
            "command_id": str(c.command_id),
            "type": c.type,
            "status": c.status,
            "created_at": c.created_at.isoformat(),
            "executed_at": c.executed_at.isoformat() if c.executed_at else None,
        }
        for c in cmds_result.scalars().all()
    ]

    return {
        "device_id": str(device.device_id),
        "device_uid": device.device_uid,
        "serial": device.serial,
        "imei": device.imei,
        "model": device.model,
        "manufacturer": device.manufacturer,
        "brand": device.brand,
        "hardware": device.hardware,
        "os_version": device.os_version,
        "api_level": device.api_level,
        "security_patch": device.security_patch,
        "build_number": device.build_number,
        "dpc_version_code": device.dpc_version_code,
        "dpc_version_name": device.dpc_version_name,
        "status": device.status,
        "policy": policy_info,
        "last_seen": device.last_seen.isoformat() if device.last_seen else None,
        "last_ip": device.last_ip,
        "battery_level": device.battery_level,
        "storage_free_mb": device.storage_free_mb,
        "installed_apps": installed_apps,
        "recent_commands": recent_commands,
        "enrolled_at": device.enrolled_at.isoformat() if device.enrolled_at else None,
        "created_at": device.created_at.isoformat(),
    }


# ── 기기 정책 조회 (DPC 앱이 호출) ───────────────────────

@router.get("/{device_id}/policy")
async def get_device_policy(
    device_id: UUID,
    device: Device = Depends(get_current_device),
    db: AsyncSession = Depends(get_db),
):
    """
    기기에 할당된 정책을 조회합니다.
    DPC 앱이 API Key로 인증하여 호출합니다.
    """
    # 요청한 기기가 자신의 정책만 조회할 수 있도록 검증
    if device.device_id != device_id:
        raise HTTPException(status_code=403, detail="Access denied")

    if not device.policy_id:
        return {"policy_id": None, "name": None, "config": {}, "updated_at": None}

    result = await db.execute(
        select(Policy).where(Policy.policy_id == device.policy_id)
    )
    policy = result.scalar_one_or_none()
    if not policy:
        return {"policy_id": None, "name": None, "config": {}, "updated_at": None}

    return {
        "policy_id": str(policy.policy_id),
        "name": policy.name,
        "config": policy.config_json,
        "updated_at": policy.updated_at.isoformat(),
    }


# ── 기기 상태 보고 (DPC 앱이 호출) ───────────────────────

@router.post("/{device_id}/status", response_model=DeviceStatusResponse)
async def report_device_status(
    device_id: UUID,
    status_report: DeviceStatusRequest,
    http_request: Request,
    device: Device = Depends(get_current_device),
    db: AsyncSession = Depends(get_db),
):
    """
    DPC 앱이 주기적으로 기기 상태를 보고합니다.

    응답에 대기 중인 명령을 포함하여, FCM이 실패한 경우에도
    폴링 방식으로 명령을 전달할 수 있습니다.
    """
    if device.device_id != device_id:
        raise HTTPException(status_code=403, detail="Access denied")

    # 기기 상태 업데이트
    device.last_seen = datetime.now(timezone.utc)
    device.last_ip = http_request.client.host if http_request.client else None
    device.battery_level = status_report.battery_level
    device.storage_free_mb = status_report.storage_free_mb

    if status_report.dpc_version_code:
        device.dpc_version_code = status_report.dpc_version_code
    if status_report.dpc_version_name:
        device.dpc_version_name = status_report.dpc_version_name
    if status_report.fcm_token and status_report.fcm_token != device.fcm_token:
        device.fcm_token = status_report.fcm_token
        logger.info(f"FCM token updated for device {device_id}")
    if status_report.policy_applied is not None:
        device.policy_applied = status_report.policy_applied
        if status_report.policy_applied:
            device.policy_applied_at = datetime.now(timezone.utc)

    # 설치된 앱 목록 동기화
    if status_report.installed_apps is not None:
        # 기존 앱 목록 삭제 후 재삽입 (간단한 방식)
        from sqlalchemy import delete
        await db.execute(
            delete(DeviceApp).where(DeviceApp.device_id == device_id)
        )
        for app_info in status_report.installed_apps:
            device_app = DeviceApp(
                device_id=device_id,
                package_name=app_info.package_name,
                app_name=app_info.app_name,
                version_code=app_info.version_code,
                version_name=app_info.version_name,
                is_system=app_info.is_system,
            )
            db.add(device_app)

    await db.flush()

    # 대기 중인 명령 조회
    pending = await get_pending_commands(db, device_id)
    pending_items = [
        PendingCommandItem(
            command_id=cmd.command_id,
            type=cmd.type,
            payload=cmd.payload or {},
            created_at=cmd.created_at,
        )
        for cmd in pending
    ]

    # 전달된 명령 상태를 DELIVERED로 업데이트
    for cmd in pending:
        cmd.status = CommandStatus.DELIVERED.value
        cmd.delivered_at = datetime.now(timezone.utc)
    await db.flush()

    return DeviceStatusResponse(
        status="ok",
        pending_commands=pending_items,
        server_time=datetime.now(timezone.utc),
    )


# ── 원격 명령 전송 (관리자용) ─────────────────────────────

@router.post(
    "/{device_id}/commands",
    status_code=status.HTTP_201_CREATED,
)
async def send_command(
    device_id: UUID,
    request: CommandCreateRequest,
    http_request: Request,
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """관리자가 기기에 원격 명령을 전송합니다."""
    try:
        command = await create_and_send_command(
            db=db,
            device_id=device_id,
            request=request,
            issued_by=admin.admin_id,
        )
    except ValueError as e:
        raise HTTPException(status_code=404, detail=str(e))

    # 감사 로그
    await log_action(
        db=db,
        action="COMMAND_SENT",
        actor=admin.email,
        actor_type="admin",
        target_type="device",
        target_id=str(device_id),
        details={
            "command_id": str(command.command_id),
            "type": request.type.value,
            "payload": request.payload,
        },
        ip_address=http_request.client.host if http_request.client else None,
    )

    message = (
        "Command sent via FCM"
        if command.status == CommandStatus.SENT.value
        else "FCM delivery failed. Command queued for next device check-in."
    )

    return {
        "command_id": str(command.command_id),
        "device_id": str(device_id),
        "type": command.type,
        "status": command.status,
        "created_at": command.created_at.isoformat(),
        "message": message,
    }
```

#### `app/routers/policies.py` - 정책 라우터

```python
# app/routers/policies.py

import logging
from typing import Optional
from uuid import UUID

from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy import func, select
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.middleware.auth_middleware import get_current_admin
from app.models import Admin, Device, Policy
from app.schemas.command import CommandCreateRequest, CommandType
from app.schemas.policy import (
    PolicyAssignRequest,
    PolicyCreateRequest,
    PolicyResponse,
    PolicyUpdateRequest,
)
from app.services.audit_service import log_action
from app.services.fcm_service import send_to_multiple_devices

logger = logging.getLogger(__name__)
router = APIRouter(prefix="/api/policies", tags=["policies"])


@router.get("")
async def list_policies(
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """정책 목록을 조회합니다."""
    result = await db.execute(
        select(Policy).order_by(Policy.is_default.desc(), Policy.created_at.desc())
    )
    policies = result.scalars().all()

    items = []
    for p in policies:
        # 해당 정책이 할당된 기기 수
        count_result = await db.execute(
            select(func.count()).where(Device.policy_id == p.policy_id)
        )
        device_count = count_result.scalar() or 0

        items.append({
            "policy_id": str(p.policy_id),
            "name": p.name,
            "description": p.description,
            "is_default": p.is_default,
            "device_count": device_count,
            "created_at": p.created_at.isoformat(),
            "updated_at": p.updated_at.isoformat(),
        })

    return {"items": items, "total": len(items)}


@router.post("", status_code=status.HTTP_201_CREATED)
async def create_policy(
    request: PolicyCreateRequest,
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """새 정책을 생성합니다."""
    policy = Policy(
        name=request.name,
        description=request.description,
        config_json=request.config_json,
        is_default=request.is_default,
        created_by=admin.admin_id,
    )

    # is_default가 True이면 기존 default 정책 해제
    if request.is_default:
        existing_default = await db.execute(
            select(Policy).where(Policy.is_default.is_(True))
        )
        for p in existing_default.scalars().all():
            p.is_default = False

    db.add(policy)
    await db.flush()

    await log_action(
        db=db,
        action="POLICY_CREATED",
        actor=admin.email,
        target_type="policy",
        target_id=str(policy.policy_id),
        details={"name": request.name},
    )

    return {
        "policy_id": str(policy.policy_id),
        "name": policy.name,
        "description": policy.description,
        "config_json": policy.config_json,
        "is_default": policy.is_default,
        "created_at": policy.created_at.isoformat(),
    }


@router.get("/{policy_id}")
async def get_policy(
    policy_id: UUID,
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """정책 상세 정보를 조회합니다."""
    result = await db.execute(
        select(Policy).where(Policy.policy_id == policy_id)
    )
    policy = result.scalar_one_or_none()
    if not policy:
        raise HTTPException(status_code=404, detail="Policy not found")

    count_result = await db.execute(
        select(func.count()).where(Device.policy_id == policy_id)
    )
    device_count = count_result.scalar() or 0

    return {
        "policy_id": str(policy.policy_id),
        "name": policy.name,
        "description": policy.description,
        "config_json": policy.config_json,
        "is_default": policy.is_default,
        "device_count": device_count,
        "created_at": policy.created_at.isoformat(),
        "updated_at": policy.updated_at.isoformat(),
    }


@router.put("/{policy_id}")
async def update_policy(
    policy_id: UUID,
    request: PolicyUpdateRequest,
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """정책을 수정합니다. notify_devices=True이면 해당 기기에 SYNC_POLICY를 발송합니다."""
    result = await db.execute(
        select(Policy).where(Policy.policy_id == policy_id)
    )
    policy = result.scalar_one_or_none()
    if not policy:
        raise HTTPException(status_code=404, detail="Policy not found")

    if request.name is not None:
        policy.name = request.name
    if request.description is not None:
        policy.description = request.description
    if request.config_json is not None:
        policy.config_json = request.config_json

    await db.flush()

    # 기기에 정책 변경 알림
    notified_count = 0
    if request.notify_devices:
        devices_result = await db.execute(
            select(Device).where(
                Device.policy_id == policy_id,
                Device.fcm_token.isnot(None),
                Device.status == "active",
            )
        )
        devices = devices_result.scalars().all()
        tokens = [d.fcm_token for d in devices if d.fcm_token]

        if tokens:
            fcm_result = send_to_multiple_devices(
                fcm_tokens=tokens,
                command_type="SYNC_POLICY",
                payload={"policy_id": str(policy_id)},
            )
            notified_count = fcm_result["success_count"]

    await log_action(
        db=db,
        action="POLICY_UPDATED",
        actor=admin.email,
        target_type="policy",
        target_id=str(policy_id),
        details={
            "name": policy.name,
            "notified_devices": notified_count,
        },
    )

    return {
        "policy_id": str(policy.policy_id),
        "name": policy.name,
        "config_json": policy.config_json,
        "updated_at": policy.updated_at.isoformat(),
        "notified_devices": notified_count,
    }


@router.post("/{policy_id}/assign")
async def assign_policy(
    policy_id: UUID,
    request: PolicyAssignRequest,
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """정책을 여러 기기에 할당합니다."""
    # 정책 존재 확인
    policy = await db.execute(
        select(Policy).where(Policy.policy_id == policy_id)
    )
    if not policy.scalar_one_or_none():
        raise HTTPException(status_code=404, detail="Policy not found")

    # 기기에 정책 할당
    assigned_count = 0
    for device_id in request.device_ids:
        device_result = await db.execute(
            select(Device).where(Device.device_id == device_id)
        )
        device = device_result.scalar_one_or_none()
        if device:
            device.policy_id = policy_id
            device.policy_applied = False  # 새 정책 적용 대기
            assigned_count += 1

    await db.flush()

    # FCM 알림
    notified_count = 0
    if request.notify:
        devices_result = await db.execute(
            select(Device).where(
                Device.device_id.in_(request.device_ids),
                Device.fcm_token.isnot(None),
            )
        )
        devices = devices_result.scalars().all()
        tokens = [d.fcm_token for d in devices if d.fcm_token]

        if tokens:
            fcm_result = send_to_multiple_devices(
                fcm_tokens=tokens,
                command_type="SYNC_POLICY",
                payload={"policy_id": str(policy_id)},
            )
            notified_count = fcm_result["success_count"]

    await log_action(
        db=db,
        action="POLICY_ASSIGNED",
        actor=admin.email,
        target_type="policy",
        target_id=str(policy_id),
        details={
            "assigned_devices": assigned_count,
            "notified_devices": notified_count,
        },
    )

    return {
        "policy_id": str(policy_id),
        "assigned_devices": assigned_count,
        "notified_devices": notified_count,
    }
```

#### `app/routers/auth.py` - 인증 라우터

```python
# app/routers/auth.py

from datetime import datetime, timezone

from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models import Admin
from app.schemas.auth import (
    AdminInfo,
    LoginRequest,
    RefreshTokenRequest,
    TokenResponse,
)
from app.utils.security import (
    create_access_token,
    create_refresh_token,
    decode_token,
    verify_password,
)
from app.config import get_settings

settings = get_settings()
router = APIRouter(prefix="/api/auth", tags=["auth"])


@router.post("/login", response_model=TokenResponse)
async def login(
    request: LoginRequest,
    db: AsyncSession = Depends(get_db),
):
    """관리자 로그인. JWT 토큰을 발급합니다."""
    result = await db.execute(
        select(Admin).where(Admin.username == request.username)
    )
    admin = result.scalar_one_or_none()

    if not admin or not verify_password(request.password, admin.password_hash):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid username or password",
        )

    if not admin.is_active:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Account is disabled",
        )

    # 토큰 발급
    access_token = create_access_token(admin.admin_id, admin.role)
    refresh_token = create_refresh_token(admin.admin_id)

    # 마지막 로그인 시간 업데이트
    admin.last_login = datetime.now(timezone.utc)
    await db.flush()

    return TokenResponse(
        access_token=access_token,
        refresh_token=refresh_token,
        expires_in=settings.JWT_ACCESS_TOKEN_EXPIRE_MINUTES * 60,
        admin=AdminInfo(
            admin_id=admin.admin_id,
            username=admin.username,
            email=admin.email,
            role=admin.role,
        ),
    )


@router.post("/refresh", response_model=TokenResponse)
async def refresh_token(
    request: RefreshTokenRequest,
    db: AsyncSession = Depends(get_db),
):
    """Refresh Token으로 새 Access Token을 발급합니다."""
    payload = decode_token(request.refresh_token)

    if payload is None or payload.get("type") != "refresh":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid refresh token",
        )

    from uuid import UUID
    admin_id = UUID(payload["sub"])
    result = await db.execute(
        select(Admin).where(Admin.admin_id == admin_id)
    )
    admin = result.scalar_one_or_none()

    if not admin or not admin.is_active:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Admin not found or inactive",
        )

    access_token = create_access_token(admin.admin_id, admin.role)
    new_refresh_token = create_refresh_token(admin.admin_id)

    return TokenResponse(
        access_token=access_token,
        refresh_token=new_refresh_token,
        expires_in=settings.JWT_ACCESS_TOKEN_EXPIRE_MINUTES * 60,
        admin=AdminInfo(
            admin_id=admin.admin_id,
            username=admin.username,
            email=admin.email,
            role=admin.role,
        ),
    )
```

#### `app/routers/apps.py` - 앱 관리 라우터

```python
# app/routers/apps.py

import hashlib
import os
import logging
from uuid import UUID

from fastapi import APIRouter, Depends, File, Form, HTTPException, UploadFile, status
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.config import get_settings
from app.database import get_db
from app.middleware.auth_middleware import get_current_admin
from app.models import Admin, App
from app.services.audit_service import log_action

settings = get_settings()
logger = logging.getLogger(__name__)
router = APIRouter(prefix="/api/apps", tags=["apps"])


@router.get("")
async def list_apps(
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """등록된 앱 목록을 조회합니다."""
    result = await db.execute(
        select(App).order_by(App.created_at.desc())
    )
    apps = result.scalars().all()

    return {
        "items": [
            {
                "app_id": str(a.app_id),
                "package_name": a.package_name,
                "app_name": a.app_name,
                "version_code": a.version_code,
                "version_name": a.version_name,
                "file_size": a.file_size,
                "checksum": a.checksum,
                "is_active": a.is_active,
                "created_at": a.created_at.isoformat(),
            }
            for a in apps
        ],
        "total": len(apps),
    }


@router.post("", status_code=status.HTTP_201_CREATED)
async def upload_app(
    file: UploadFile = File(...),
    package_name: str = Form(...),
    app_name: str = Form(...),
    version_code: int = Form(...),
    version_name: str = Form(...),
    description: str = Form(""),
    min_sdk: int = Form(28),
    admin: Admin = Depends(get_current_admin),
    db: AsyncSession = Depends(get_db),
):
    """
    APK 파일을 업로드하고 앱을 등록합니다.

    - APK 파일은 서버 로컬 디스크에 저장합니다.
    - SHA-256 체크섬을 계산합니다.
    - 같은 패키지의 같은 버전은 중복 등록할 수 없습니다.
    """
    # 파일 크기 검증
    max_size = settings.MAX_APK_SIZE_MB * 1024 * 1024
    content = await file.read()
    if len(content) > max_size:
        raise HTTPException(
            status_code=status.HTTP_413_REQUEST_ENTITY_TOO_LARGE,
            detail=f"File size exceeds {settings.MAX_APK_SIZE_MB}MB limit",
        )

    # 중복 확인
    existing = await db.execute(
        select(App).where(
            App.package_name == package_name,
            App.version_code == version_code,
        )
    )
    if existing.scalar_one_or_none():
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail=f"App {package_name} v{version_code} already exists",
        )

    # SHA-256 체크섬
    checksum = hashlib.sha256(content).hexdigest()

    # 파일 저장
    os.makedirs(settings.UPLOAD_DIR, exist_ok=True)
    filename = f"{package_name}-v{version_code}.apk"
    filepath = os.path.join(settings.UPLOAD_DIR, filename)
    with open(filepath, "wb") as f:
        f.write(content)

    apk_url = f"{settings.SERVER_BASE_URL}/apks/{filename}"

    # DB 등록
    app = App(
        package_name=package_name,
        app_name=app_name,
        version_code=version_code,
        version_name=version_name,
        apk_url=apk_url,
        file_size=len(content),
        checksum=checksum,
        min_sdk=min_sdk,
        description=description,
        uploaded_by=admin.admin_id,
    )
    db.add(app)
    await db.flush()

    await log_action(
        db=db,
        action="APP_UPLOADED",
        actor=admin.email,
        target_type="app",
        target_id=str(app.app_id),
        details={
            "package_name": package_name,
            "version": f"{version_name} ({version_code})",
            "file_size": len(content),
        },
    )

    return {
        "app_id": str(app.app_id),
        "package_name": app.package_name,
        "app_name": app.app_name,
        "version_code": app.version_code,
        "version_name": app.version_name,
        "apk_url": apk_url,
        "file_size": len(content),
        "checksum": checksum,
        "created_at": app.created_at.isoformat(),
    }
```

#### `app/main.py` - FastAPI 앱 진입점

```python
# app/main.py

import logging
import os

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.staticfiles import StaticFiles

from app.config import get_settings
from app.routers import apps, auth, devices, policies

settings = get_settings()

# 로깅 설정
logging.basicConfig(
    level=logging.DEBUG if settings.DEBUG else logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)

app = FastAPI(
    title=settings.APP_NAME,
    version=settings.APP_VERSION,
    docs_url="/docs",          # Swagger UI
    redoc_url="/redoc",        # ReDoc
    openapi_url="/openapi.json",
)

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# 라우터 등록
app.include_router(auth.router)
app.include_router(devices.router)
app.include_router(policies.router)
app.include_router(apps.router)

# APK 정적 파일 서빙
os.makedirs(settings.UPLOAD_DIR, exist_ok=True)
app.mount("/apks", StaticFiles(directory=settings.UPLOAD_DIR), name="apks")


@app.get("/")
async def root():
    return {
        "name": settings.APP_NAME,
        "version": settings.APP_VERSION,
        "status": "running",
    }


@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

#### 서버 실행 방법

```bash
# 개발 모드 실행
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Swagger UI 확인
# http://localhost:8000/docs
```

---

## 6.5 기기 등록 흐름

### 6.5.1 등록 시퀀스

```
┌──────────┐          ┌──────────┐          ┌──────────┐
│  DPC 앱   │          │   서버    │          │   FCM    │
└────┬─────┘          └────┬─────┘          └────┬─────┘
     │                      │                      │
     │ 1. 프로비저닝 완료     │                      │
     │    (Device Owner 등록) │                      │
     │                      │                      │
     │ 2. FCM 토큰 요청      │                      │
     │ ─────────────────────────────────────────>  │
     │ <─────────────────────────────────────────  │
     │    FCM 토큰 반환       │                      │
     │                      │                      │
     │ 3. POST /api/devices/register               │
     │ ─────────────────────>│                      │
     │                      │ 기기 생성              │
     │                      │ API Key 발급          │
     │                      │ 기본 정책 할당         │
     │ <─────────────────────│                      │
     │    device_id, api_key,│                      │
     │    policy 반환         │                      │
     │                      │                      │
     │ 4. API Key 로컬 저장   │                      │
     │    (DataStore)        │                      │
     │                      │                      │
     │ 5. 정책 적용           │                      │
     │    (PolicyManager)    │                      │
     │                      │                      │
     │ 6. WorkManager 등록   │                      │
     │    - 상태 보고 (15분)  │                      │
     │    - 정책 동기화       │                      │
     │                      │                      │
```

### 6.5.2 앱 측 코드: DeviceRegistration.kt

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/network/DeviceRegistration.kt`

```kotlin
package com.placen.androiddevicepolicy.network

import android.content.Context
import android.os.Build
import android.util.Log
import androidx.datastore.preferences.core.edit
import androidx.datastore.preferences.core.stringPreferencesKey
import com.google.firebase.messaging.FirebaseMessaging
import com.placen.androiddevicepolicy.BuildConfig
import com.placen.androiddevicepolicy.util.DeviceIdUtil
import com.placen.androiddevicepolicy.util.dataStore
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.tasks.await
import kotlinx.coroutines.withContext
import kotlinx.serialization.Serializable
import kotlinx.serialization.json.Json
import kotlinx.serialization.json.JsonObject
import okhttp3.MediaType.Companion.toMediaType
import okhttp3.OkHttpClient
import okhttp3.Request
import okhttp3.RequestBody.Companion.toRequestBody
import java.util.concurrent.TimeUnit

/**
 * 기기 등록 관리자.
 *
 * DPC 앱이 프로비저닝 완료 후 서버에 기기를 등록하고,
 * 발급받은 API Key와 정책을 로컬에 저장합니다.
 */
class DeviceRegistration(private val context: Context) {

    companion object {
        private const val TAG = "DeviceRegistration"

        // DataStore 키
        val KEY_DEVICE_ID = stringPreferencesKey("server_device_id")
        val KEY_API_KEY = stringPreferencesKey("server_api_key")
        val KEY_REGISTERED = stringPreferencesKey("server_registered")

        // 서버 URL (BuildConfig에서 가져오거나 상수로 정의)
        private const val SERVER_BASE_URL = BuildConfig.SERVER_BASE_URL
    }

    private val json = Json {
        ignoreUnknownKeys = true
        encodeDefaults = true
    }

    private val httpClient = OkHttpClient.Builder()
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .writeTimeout(30, TimeUnit.SECONDS)
        .build()

    /**
     * 서버에 기기를 등록합니다.
     *
     * @return 등록 성공 시 true, 이미 등록되었거나 실패 시 false
     */
    suspend fun registerDevice(): Boolean = withContext(Dispatchers.IO) {
        try {
            // 1. FCM 토큰 획득
            val fcmToken = try {
                FirebaseMessaging.getInstance().token.await()
            } catch (e: Exception) {
                Log.w(TAG, "Failed to get FCM token, registering without it", e)
                null
            }

            // 2. 기기 정보 수집
            val registrationData = collectDeviceInfo(fcmToken)
            Log.d(TAG, "Registration data: $registrationData")

            // 3. 서버에 등록 요청
            val requestBody = json.encodeToString(
                DeviceRegistrationRequest.serializer(),
                registrationData
            ).toRequestBody("application/json".toMediaType())

            val request = Request.Builder()
                .url("$SERVER_BASE_URL/api/devices/register")
                .post(requestBody)
                .build()

            val response = httpClient.newCall(request).execute()
            val responseBody = response.body?.string()

            when (response.code) {
                201 -> {
                    // 등록 성공
                    val result = json.decodeFromString<DeviceRegistrationResponse>(
                        responseBody ?: throw Exception("Empty response body")
                    )

                    // API Key 및 device_id 로컬 저장
                    saveCredentials(result.deviceId, result.apiKey)

                    Log.i(
                        TAG,
                        "Device registered successfully. " +
                            "device_id=${result.deviceId}, " +
                            "policy=${result.policy != null}"
                    )
                    true
                }
                409 -> {
                    // 이미 등록됨
                    Log.w(TAG, "Device already registered: $responseBody")
                    false
                }
                else -> {
                    Log.e(
                        TAG,
                        "Registration failed: code=${response.code}, body=$responseBody"
                    )
                    false
                }
            }
        } catch (e: Exception) {
            Log.e(TAG, "Device registration error", e)
            false
        }
    }

    /**
     * 기기 정보를 수집합니다.
     */
    private fun collectDeviceInfo(fcmToken: String?): DeviceRegistrationRequest {
        return DeviceRegistrationRequest(
            deviceUid = DeviceIdUtil.getDeviceId(context),
            serial = Build.SERIAL.takeIf { it != Build.UNKNOWN },
            model = Build.MODEL,
            manufacturer = Build.MANUFACTURER,
            brand = Build.BRAND,
            hardware = Build.HARDWARE,
            osVersion = Build.VERSION.RELEASE,
            apiLevel = Build.VERSION.SDK_INT,
            securityPatch = Build.VERSION.SECURITY_PATCH,
            buildNumber = Build.DISPLAY,
            dpcVersionCode = BuildConfig.VERSION_CODE,
            dpcVersionName = BuildConfig.VERSION_NAME,
            fcmToken = fcmToken,
        )
    }

    /**
     * API Key와 device_id를 DataStore에 저장합니다.
     */
    private suspend fun saveCredentials(deviceId: String, apiKey: String) {
        context.dataStore.edit { preferences ->
            preferences[KEY_DEVICE_ID] = deviceId
            preferences[KEY_API_KEY] = apiKey
            preferences[KEY_REGISTERED] = "true"
        }
    }

    /**
     * 기기가 서버에 등록되었는지 확인합니다.
     */
    suspend fun isRegistered(): Boolean {
        var registered = false
        context.dataStore.data.collect { preferences ->
            registered = preferences[KEY_REGISTERED] == "true"
        }
        return registered
    }
}


// ── 요청/응답 데이터 클래스 ────────────────────────────────

@Serializable
data class DeviceRegistrationRequest(
    val deviceUid: String,
    val serial: String? = null,
    val imei: String? = null,
    val model: String? = null,
    val manufacturer: String? = null,
    val brand: String? = null,
    val hardware: String? = null,
    val osVersion: String? = null,
    val apiLevel: Int? = null,
    val securityPatch: String? = null,
    val buildNumber: String? = null,
    val dpcVersionCode: Int? = null,
    val dpcVersionName: String? = null,
    val fcmToken: String? = null,
)

@Serializable
data class DeviceRegistrationResponse(
    val deviceId: String,
    val apiKey: String,
    val policy: JsonObject? = null,
    val message: String = "",
)
```

### 6.5.3 프로비저닝 완료 시 등록 호출

`DPCReceiver.kt`의 `onProfileProvisioningComplete()`에서 기기 등록을 트리거합니다.

```kotlin
// DPCReceiver.kt 내부 (Phase 2에서 구현한 파일에 추가)

override fun onProfileProvisioningComplete(context: Context, intent: Intent) {
    super.onProfileProvisioningComplete(context, intent)
    Log.i(TAG, "Provisioning complete - starting device setup")

    val componentName = getComponentName(context)
    val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
        as DevicePolicyManager

    // 1. Device Owner 프로필 이름 설정
    dpm.setProfileName(componentName, "Placen MDM")

    // 2. 초기 정책 적용 (로컬)
    applyInitialPolicies(context, dpm, componentName)

    // 3. 서버 등록 (비동기)
    CoroutineScope(Dispatchers.IO).launch {
        val registration = DeviceRegistration(context)
        val success = registration.registerDevice()
        if (success) {
            Log.i(TAG, "Server registration completed")
            // WorkManager 주기적 작업 등록
            schedulePeriodicTasks(context)
        } else {
            Log.w(TAG, "Server registration failed - will retry on next boot")
            // 등록 실패 시 WorkManager로 재시도 예약
            scheduleRegistrationRetry(context)
        }
    }

    // 4. 설정 화면으로 이동
    val setupIntent = Intent(context, SetupActivity::class.java).apply {
        addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
    }
    context.startActivity(setupIntent)
}

/**
 * 주기적 작업을 등록합니다.
 */
private fun schedulePeriodicTasks(context: Context) {
    val workManager = WorkManager.getInstance(context)

    // 상태 보고: 15분마다
    val statusWork = PeriodicWorkRequestBuilder<DeviceStatusReportWorker>(
        15, TimeUnit.MINUTES
    )
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build()
        )
        .build()

    workManager.enqueueUniquePeriodicWork(
        "device_status_report",
        ExistingPeriodicWorkPolicy.KEEP,
        statusWork,
    )

    // 정책 동기화: 1시간마다
    val syncWork = PeriodicWorkRequestBuilder<PolicySyncWorker>(
        1, TimeUnit.HOURS
    )
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build()
        )
        .build()

    workManager.enqueueUniquePeriodicWork(
        "policy_sync",
        ExistingPeriodicWorkPolicy.KEEP,
        syncWork,
    )
}
```

---

## 6.6 FCM 연동

### 6.6.1 Firebase 프로젝트 설정

**사전 준비:**

1. [Firebase Console](https://console.firebase.google.com/)에서 프로젝트 생성
2. Android 앱 등록 (패키지명: `com.placen.androiddevicepolicy`)
3. `google-services.json` 다운로드 후 `app/` 디렉토리에 배치
4. **서비스 계정 키** 생성:
   - Firebase Console > 프로젝트 설정 > 서비스 계정
   - "새 비공개 키 생성" 클릭
   - 다운로드한 JSON을 서버의 `firebase-service-account.json`으로 저장

**주의:** 서비스 계정 키 JSON 파일은 절대 Git에 커밋하지 마세요. `.gitignore`에 반드시 추가합니다.

### 6.6.2 FCM 메시지 형식: Data Message vs Notification

| 구분 | Data Message | Notification Message |
|------|-------------|---------------------|
| 앱이 포그라운드 | `onMessageReceived()` 호출 | `onMessageReceived()` 호출 |
| 앱이 백그라운드 | `onMessageReceived()` 호출 | 시스템 트레이에 자동 표시 |
| MDM 용도 | **적합** (항상 코드로 처리) | 부적합 |
| 커스텀 데이터 | `data` 필드에 자유롭게 | 제한적 |

**MDM에서는 반드시 Data Message만 사용합니다.** 앱이 백그라운드에 있어도 명령 처리 로직이 실행되어야 하기 때문입니다.

### 6.6.3 서버 측: FCM 메시지 발송

서버 측 FCM 코드는 6.4.3의 `app/services/fcm_service.py`에서 이미 구현했습니다. 핵심 포인트:

```python
# FCM Data Message 구조
message = messaging.Message(
    data={
        "command_id": "uuid-string",
        "command_type": "SYNC_POLICY",     # 명령 타입
        "payload": '{"policy_id": "..."}', # JSON 문자열
        "timestamp": "1712577600",
    },
    token=fcm_token,
    android=messaging.AndroidConfig(
        priority="high",    # Doze 모드에서도 즉시 수신
        ttl=86400,          # 24시간 보관
    ),
)
```

### 6.6.4 앱 측: PolicyFCMService.kt 완전 구현

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/service/PolicyFCMService.kt`

```kotlin
package com.placen.androiddevicepolicy.service

import android.app.admin.DevicePolicyManager
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import android.os.Build
import android.os.UserManager
import android.util.Log
import com.google.firebase.messaging.FirebaseMessagingService
import com.google.firebase.messaging.RemoteMessage
import com.placen.androiddevicepolicy.network.ApiClient
import com.placen.androiddevicepolicy.network.DeviceRegistration
import com.placen.androiddevicepolicy.policy.PolicyManager
import com.placen.androiddevicepolicy.receiver.DPCReceiver
import com.placen.androiddevicepolicy.util.dataStore
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch
import kotlinx.serialization.json.Json
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.boolean
import kotlinx.serialization.json.int
import kotlinx.serialization.json.jsonArray
import kotlinx.serialization.json.jsonObject
import kotlinx.serialization.json.jsonPrimitive

/**
 * FCM 메시지 수신 서비스.
 *
 * 서버에서 전송한 Data Message를 수신하여 명령별 처리를 수행합니다.
 * Device Owner 앱이므로 백그라운드에서도 모든 작업을 수행할 수 있습니다.
 *
 * 지원하는 명령 타입:
 * - SYNC_POLICY  : 서버에서 최신 정책을 가져와 적용
 * - LOCK         : 기기 즉시 잠금
 * - WIPE         : 기기 공장 초기화
 * - REBOOT       : 기기 재부팅
 * - INSTALL_APP  : 앱 사일런트 설치
 * - UNINSTALL_APP: 앱 사일런트 제거
 * - UPDATE_DPC   : DPC 앱 자체 업데이트
 * - SET_KIOSK    : 키오스크 모드 설정/해제
 * - CLEAR_DATA   : 특정 앱 데이터 초기화
 * - SEND_MESSAGE : 기기에 메시지 표시
 * - RING         : 기기 벨 울리기
 */
class PolicyFCMService : FirebaseMessagingService() {

    companion object {
        private const val TAG = "PolicyFCMService"

        // FCM data 키
        const val KEY_COMMAND_ID = "command_id"
        const val KEY_COMMAND_TYPE = "command_type"
        const val KEY_PAYLOAD = "payload"
        const val KEY_TIMESTAMP = "timestamp"
    }

    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    private val json = Json { ignoreUnknownKeys = true }

    private val dpm: DevicePolicyManager by lazy {
        getSystemService(Context.DEVICE_POLICY_SERVICE) as DevicePolicyManager
    }

    private val componentName: ComponentName by lazy {
        ComponentName(this, DPCReceiver::class.java)
    }

    private val policyManager: PolicyManager by lazy {
        PolicyManager(this)
    }

    // ── FCM 메시지 수신 ──────────────────────────────────

    override fun onMessageReceived(remoteMessage: RemoteMessage) {
        super.onMessageReceived(remoteMessage)

        val data = remoteMessage.data
        if (data.isEmpty()) {
            Log.w(TAG, "Received empty FCM message")
            return
        }

        val commandId = data[KEY_COMMAND_ID]
        val commandType = data[KEY_COMMAND_TYPE]
        val payloadStr = data[KEY_PAYLOAD] ?: "{}"

        Log.i(TAG, "FCM received: type=$commandType, commandId=$commandId")

        if (commandType == null) {
            Log.e(TAG, "Missing command_type in FCM data")
            return
        }

        val payload = try {
            json.parseToJsonElement(payloadStr).jsonObject
        } catch (e: Exception) {
            Log.e(TAG, "Failed to parse payload: $payloadStr", e)
            JsonObject(emptyMap())
        }

        // 명령 처리 (비동기)
        serviceScope.launch {
            try {
                // 서버에 수신 확인 (DELIVERED)
                commandId?.let { reportCommandDelivered(it) }

                // 명령 실행
                val result = executeCommand(commandType, payload)

                // 서버에 실행 결과 보고
                commandId?.let {
                    reportCommandResult(
                        commandId = it,
                        success = result.success,
                        resultData = result.data,
                        errorMessage = result.errorMessage,
                    )
                }
            } catch (e: Exception) {
                Log.e(TAG, "Command execution failed: $commandType", e)
                commandId?.let {
                    reportCommandResult(
                        commandId = it,
                        success = false,
                        errorMessage = e.message ?: "Unknown error",
                    )
                }
            }
        }
    }

    // ── FCM 토큰 갱신 ──────────────────────────────────

    override fun onNewToken(token: String) {
        super.onNewToken(token)
        Log.i(TAG, "FCM token refreshed")

        // 서버에 새 토큰 전송
        serviceScope.launch {
            try {
                val apiClient = ApiClient(this@PolicyFCMService)
                apiClient.updateFcmToken(token)
                Log.i(TAG, "FCM token updated on server")
            } catch (e: Exception) {
                Log.e(TAG, "Failed to update FCM token on server", e)
                // 다음 상태 보고 시 자동으로 전송됨
            }
        }
    }

    // ── 명령 실행 ──────────────────────────────────────

    private data class CommandResult(
        val success: Boolean,
        val data: Map<String, String>? = null,
        val errorMessage: String? = null,
    )

    private suspend fun executeCommand(
        type: String,
        payload: JsonObject,
    ): CommandResult {
        return when (type) {
            "SYNC_POLICY" -> handleSyncPolicy(payload)
            "LOCK" -> handleLock(payload)
            "WIPE" -> handleWipe(payload)
            "REBOOT" -> handleReboot(payload)
            "INSTALL_APP" -> handleInstallApp(payload)
            "UNINSTALL_APP" -> handleUninstallApp(payload)
            "UPDATE_DPC" -> handleUpdateDpc(payload)
            "SET_KIOSK" -> handleSetKiosk(payload)
            "CLEAR_DATA" -> handleClearAppData(payload)
            "SEND_MESSAGE" -> handleSendMessage(payload)
            "RING" -> handleRing(payload)
            else -> {
                Log.w(TAG, "Unknown command type: $type")
                CommandResult(false, errorMessage = "Unknown command type: $type")
            }
        }
    }

    // ── SYNC_POLICY: 서버에서 최신 정책을 가져와 적용 ────

    private suspend fun handleSyncPolicy(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing SYNC_POLICY")
        return try {
            val apiClient = ApiClient(this)

            // 서버에서 정책 조회
            val policyJson = apiClient.fetchDevicePolicy()
            if (policyJson != null) {
                // 정책 적용
                policyManager.applyPolicy(policyJson)
                Log.i(TAG, "Policy synced and applied successfully")
                CommandResult(success = true, data = mapOf("policy_applied" to "true"))
            } else {
                CommandResult(success = false, errorMessage = "No policy assigned")
            }
        } catch (e: Exception) {
            Log.e(TAG, "SYNC_POLICY failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── LOCK: 기기 즉시 잠금 ────────────────────────────

    private fun handleLock(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing LOCK")
        return try {
            // 잠금 화면 메시지 설정 (선택)
            val message = payload["message"]?.jsonPrimitive?.content
            val phoneNumber = payload["phone_number"]?.jsonPrimitive?.content

            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
                // Android 11+: 파라미터 포함 잠금
                // setDeviceOwnerLockScreenInfo는 API에 따라 다르게 처리
            }

            // 기기 잠금
            dpm.lockNow()
            Log.i(TAG, "Device locked successfully")
            CommandResult(success = true)
        } catch (e: Exception) {
            Log.e(TAG, "LOCK failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── WIPE: 기기 공장 초기화 ──────────────────────────

    private fun handleWipe(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing WIPE - THIS WILL FACTORY RESET THE DEVICE")
        return try {
            val reason = payload["reason"]?.jsonPrimitive?.content ?: "Remote wipe requested"
            val wipeExternal = payload["wipe_external_storage"]
                ?.jsonPrimitive?.boolean ?: false

            var flags = 0
            if (wipeExternal) {
                flags = flags or DevicePolicyManager.WIPE_EXTERNAL_STORAGE
            }

            // Android 9+: 이유 포함 초기화
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
                dpm.wipeData(flags, reason)
            } else {
                dpm.wipeData(flags)
            }

            // wipeData() 이후에는 이 코드에 도달하지 않습니다
            CommandResult(success = true)
        } catch (e: Exception) {
            Log.e(TAG, "WIPE failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── REBOOT: 기기 재부팅 ─────────────────────────────

    private fun handleReboot(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing REBOOT")
        return try {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
                // Android 7+: Device Owner만 호출 가능
                dpm.reboot(componentName)
                CommandResult(success = true)
            } else {
                CommandResult(
                    success = false,
                    errorMessage = "Reboot requires API 24+"
                )
            }
        } catch (e: Exception) {
            Log.e(TAG, "REBOOT failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── INSTALL_APP: 앱 사일런트 설치 ───────────────────

    private suspend fun handleInstallApp(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing INSTALL_APP")
        return try {
            val apkUrl = payload["apk_url"]?.jsonPrimitive?.content
                ?: return CommandResult(false, errorMessage = "Missing apk_url")
            val packageName = payload["package_name"]?.jsonPrimitive?.content
                ?: return CommandResult(false, errorMessage = "Missing package_name")
            val checksum = payload["checksum"]?.jsonPrimitive?.content

            // AppInstallService를 통해 다운로드 및 설치
            val intent = Intent(this, AppInstallService::class.java).apply {
                putExtra("apk_url", apkUrl)
                putExtra("package_name", packageName)
                putExtra("checksum", checksum)
            }
            startForegroundService(intent)

            CommandResult(
                success = true,
                data = mapOf(
                    "package_name" to packageName,
                    "status" to "download_started"
                )
            )
        } catch (e: Exception) {
            Log.e(TAG, "INSTALL_APP failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── UNINSTALL_APP: 앱 사일런트 제거 ─────────────────

    private fun handleUninstallApp(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing UNINSTALL_APP")
        return try {
            val packageName = payload["package_name"]?.jsonPrimitive?.content
                ?: return CommandResult(false, errorMessage = "Missing package_name")

            // Device Owner는 사일런트 언인스톨 가능
            val packageInstaller = packageManager.packageInstaller
            packageInstaller.uninstall(
                packageName,
                /* statusReceiver = */ null
            )

            Log.i(TAG, "Uninstall initiated for $packageName")
            CommandResult(
                success = true,
                data = mapOf("package_name" to packageName)
            )
        } catch (e: Exception) {
            Log.e(TAG, "UNINSTALL_APP failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── UPDATE_DPC: DPC 앱 자체 업데이트 ────────────────

    private suspend fun handleUpdateDpc(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing UPDATE_DPC")
        return try {
            val apkUrl = payload["apk_url"]?.jsonPrimitive?.content
                ?: return CommandResult(false, errorMessage = "Missing apk_url")

            // 자체 업데이트는 AppInstallService를 재사용
            val intent = Intent(this, AppInstallService::class.java).apply {
                putExtra("apk_url", apkUrl)
                putExtra("package_name", packageName)
                putExtra("is_self_update", true)
            }
            startForegroundService(intent)

            CommandResult(success = true, data = mapOf("status" to "update_started"))
        } catch (e: Exception) {
            Log.e(TAG, "UPDATE_DPC failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── SET_KIOSK: 키오스크 모드 설정/해제 ──────────────

    private fun handleSetKiosk(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing SET_KIOSK")
        return try {
            val enabled = payload["enabled"]?.jsonPrimitive?.boolean ?: false
            val packages = payload["packages"]?.jsonArray?.map {
                it.jsonPrimitive.content
            } ?: emptyList()

            if (enabled) {
                // Lock Task 모드 허용 패키지 설정
                val packageArray = packages.toTypedArray()
                dpm.setLockTaskPackages(componentName, packageArray)

                // Lock Task 기능 설정
                val features = payload["lock_task_features"]?.jsonPrimitive?.int
                    ?: DevicePolicyManager.LOCK_TASK_FEATURE_NONE
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
                    dpm.setLockTaskFeatures(componentName, features)
                }

                Log.i(TAG, "Kiosk mode enabled: packages=$packages")
            } else {
                // Lock Task 모드 비활성화
                dpm.setLockTaskPackages(componentName, emptyArray())
                Log.i(TAG, "Kiosk mode disabled")
            }

            CommandResult(
                success = true,
                data = mapOf(
                    "kiosk_enabled" to enabled.toString(),
                    "packages" to packages.joinToString(",")
                )
            )
        } catch (e: Exception) {
            Log.e(TAG, "SET_KIOSK failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── CLEAR_DATA: 특정 앱 데이터 초기화 ───────────────

    private fun handleClearAppData(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing CLEAR_DATA")
        return try {
            val packageName = payload["package_name"]?.jsonPrimitive?.content
                ?: return CommandResult(false, errorMessage = "Missing package_name")

            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
                dpm.clearApplicationUserData(
                    componentName,
                    packageName,
                    { /* executor */ Runnable::run },
                    { pkg, succeeded ->
                        Log.i(TAG, "clearApplicationUserData: pkg=$pkg, success=$succeeded")
                    }
                )
                CommandResult(success = true, data = mapOf("package_name" to packageName))
            } else {
                CommandResult(false, errorMessage = "clearApplicationUserData requires API 28+")
            }
        } catch (e: Exception) {
            Log.e(TAG, "CLEAR_DATA failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── SEND_MESSAGE: 기기에 메시지 표시 ────────────────

    private fun handleSendMessage(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing SEND_MESSAGE")
        return try {
            val title = payload["title"]?.jsonPrimitive?.content ?: "관리자 메시지"
            val message = payload["message"]?.jsonPrimitive?.content
                ?: return CommandResult(false, errorMessage = "Missing message")

            // 알림으로 메시지 표시
            val notificationHelper = NotificationHelper(this)
            notificationHelper.showAdminMessage(title, message)

            CommandResult(success = true)
        } catch (e: Exception) {
            Log.e(TAG, "SEND_MESSAGE failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── RING: 기기 벨 울리기 ────────────────────────────

    private fun handleRing(payload: JsonObject): CommandResult {
        Log.i(TAG, "Executing RING")
        return try {
            // 분실 기기 찾기 - 최대 볼륨으로 소리 재생
            val audioManager = getSystemService(Context.AUDIO_SERVICE)
                as android.media.AudioManager
            val maxVolume = audioManager.getStreamMaxVolume(
                android.media.AudioManager.STREAM_ALARM
            )
            audioManager.setStreamVolume(
                android.media.AudioManager.STREAM_ALARM,
                maxVolume,
                0,
            )

            // 알람 소리 재생 (별도 구현 필요)
            val ringtone = android.media.RingtoneManager.getRingtone(
                this,
                android.media.RingtoneManager.getDefaultUri(
                    android.media.RingtoneManager.TYPE_ALARM
                )
            )
            ringtone?.play()

            CommandResult(success = true)
        } catch (e: Exception) {
            Log.e(TAG, "RING failed", e)
            CommandResult(success = false, errorMessage = e.message)
        }
    }

    // ── 서버 보고 유틸리티 ──────────────────────────────

    private suspend fun reportCommandDelivered(commandId: String) {
        try {
            val apiClient = ApiClient(this)
            apiClient.reportCommandStatus(commandId, "DELIVERED")
        } catch (e: Exception) {
            Log.w(TAG, "Failed to report DELIVERED status: $commandId", e)
        }
    }

    private suspend fun reportCommandResult(
        commandId: String,
        success: Boolean,
        resultData: Map<String, String>? = null,
        errorMessage: String? = null,
    ) {
        try {
            val apiClient = ApiClient(this)
            apiClient.reportCommandResult(
                commandId = commandId,
                status = if (success) "EXECUTED" else "FAILED",
                result = resultData,
                errorMessage = errorMessage,
            )
        } catch (e: Exception) {
            Log.w(TAG, "Failed to report command result: $commandId", e)
        }
    }
}
```

### 6.6.5 AndroidManifest.xml FCM 서비스 등록

Phase 2에서 작성한 AndroidManifest.xml에 이미 포함되어 있어야 합니다.

```xml
<!-- FCM 메시지 수신 서비스 -->
<service
    android:name=".service.PolicyFCMService"
    android:exported="false">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

---

## 6.7 원격 명령 구현

### 6.7.1 명령 처리 전체 흐름

```
관리자                서버                   FCM                 DPC 앱
  │                    │                      │                     │
  │ POST /commands     │                      │                     │
  │ ─────────────────> │                      │                     │
  │                    │ 1. DB 저장 (PENDING)  │                     │
  │                    │                      │                     │
  │                    │ 2. FCM 발송           │                     │
  │                    │ ─────────────────────>│                     │
  │                    │   status=SENT         │                     │
  │ <────────────────  │                      │                     │
  │  201 Created       │                      │ 3. 푸시 전달          │
  │  (status: SENT)    │                      │ ────────────────────>│
  │                    │                      │                     │
  │                    │                      │                     │ 4. 수신 확인
  │                    │ <───────────────────────────────────────────│
  │                    │   PUT /commands/{id}/result                │
  │                    │   status=DELIVERED    │                     │
  │                    │                      │                     │
  │                    │                      │                     │ 5. 명령 실행
  │                    │                      │                     │
  │                    │ <───────────────────────────────────────────│
  │                    │   PUT /commands/{id}/result                │
  │                    │   status=EXECUTED     │                     │
  │                    │   또는 FAILED          │                     │
  │                    │                      │                     │
```

### 6.7.2 명령 상태 추적

```
┌─────────┐     FCM 발송     ┌──────┐     기기 수신     ┌───────────┐     실행 완료     ┌──────────┐
│ PENDING │ ───────────────> │ SENT │ ───────────────> │ DELIVERED │ ───────────────> │ EXECUTED │
└─────────┘                  └──────┘                  └───────────┘                  └──────────┘
     │                            │                          │                              │
     │         만료 시간 초과       │     만료 시간 초과         │        실행 실패               │
     │ ────────────────> ┌─────────┤──────────────> ┌─────────┤──────────────> ┌────────┐   │
     │                   │ EXPIRED │                │ EXPIRED │                │ FAILED │   │
     │                   └─────────┘                └─────────┘                └────────┘   │
```

| 상태 | 설명 | 전환 조건 |
|------|------|-----------|
| `PENDING` | 명령 생성됨, FCM 미발송 | 명령 생성 시 초기 상태 |
| `SENT` | FCM 발송 완료 | FCM API 응답 성공 |
| `DELIVERED` | 기기에서 수신 확인 | DPC가 수신 보고 |
| `EXECUTED` | 명령 실행 완료 | DPC가 성공 보고 |
| `FAILED` | 명령 실행 실패 | DPC가 실패 보고 |
| `EXPIRED` | 만료 (미전달) | expires_at 초과 시 배치 처리 |

### 6.7.3 지원 명령 목록

| 명령 | 설명 | payload 예시 | DPM API |
|------|------|-------------|---------|
| `LOCK` | 기기 잠금 | `{"message": "잠금됨"}` | `lockNow()` |
| `WIPE` | 공장 초기화 | `{"reason": "분실", "wipe_external_storage": true}` | `wipeData()` |
| `REBOOT` | 재부팅 | `{}` | `reboot()` (API 24+) |
| `INSTALL_APP` | 앱 설치 | `{"apk_url": "...", "package_name": "..."}` | `PackageInstaller` |
| `UNINSTALL_APP` | 앱 제거 | `{"package_name": "com.example.app"}` | `PackageInstaller.uninstall()` |
| `SYNC_POLICY` | 정책 동기화 | `{}` | `PolicyManager.applyPolicy()` |
| `SET_KIOSK` | 키오스크 | `{"enabled": true, "packages": ["..."]}` | `setLockTaskPackages()` |
| `CLEAR_DATA` | 앱 데이터 삭제 | `{"package_name": "..."}` | `clearApplicationUserData()` |
| `SEND_MESSAGE` | 메시지 표시 | `{"title": "...", "message": "..."}` | Notification |
| `RING` | 벨 울리기 | `{"duration_seconds": 30}` | `AudioManager` |

### 6.7.4 FCM 실패 시 폴백 메커니즘

FCM은 100% 전달을 보장하지 않습니다. 기기가 오프라인이거나, 토큰이 만료되었을 수 있습니다. 이를 대비하여 **폴링 기반 폴백**을 구현합니다.

```
상태 보고 (15분마다)
DPC 앱 ──> POST /api/devices/{id}/status ──> 서버

서버 응답에 pending_commands 포함:
{
    "status": "ok",
    "pending_commands": [
        {"command_id": "...", "type": "LOCK", "payload": {...}}
    ]
}

DPC 앱은 pending_commands를 순서대로 실행
```

이 방식으로 FCM이 실패해도 최대 15분 이내에 명령이 전달됩니다.

---

## 6.8 기기 상태 보고

### 6.8.1 보고 항목

| 카테고리 | 항목 | 수집 방법 |
|----------|------|-----------|
| **배터리** | 레벨 (%), 충전 상태 | `BatteryManager` |
| **스토리지** | 전체/사용/가용 (MB) | `StatFs` |
| **네트워크** | 타입, WiFi SSID, IP | `ConnectivityManager`, `WifiManager` |
| **위치** | 위도, 경도, 정확도 | `LocationManager` (선택적) |
| **앱 목록** | 패키지명, 버전, 시스템 여부 | `PackageManager` |
| **정책 상태** | 적용 여부, 정책 ID | 로컬 DataStore |
| **DPC 버전** | 버전 코드/이름 | `BuildConfig` |
| **FCM 토큰** | 현재 토큰 | `FirebaseMessaging` |
| **업타임** | 부팅 후 경과 시간 | `SystemClock.elapsedRealtime()` |

### 6.8.2 DeviceInfoCollector.kt

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/util/DeviceInfoCollector.kt`

```kotlin
package com.placen.androiddevicepolicy.util

import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import android.content.pm.ApplicationInfo
import android.content.pm.PackageManager
import android.net.ConnectivityManager
import android.net.NetworkCapabilities
import android.net.wifi.WifiManager
import android.os.BatteryManager
import android.os.Build
import android.os.Environment
import android.os.StatFs
import android.os.SystemClock
import android.util.Log
import com.placen.androiddevicepolicy.BuildConfig
import com.placen.androiddevicepolicy.network.dto.StatusReportRequest

/**
 * 기기의 현재 상태 정보를 수집합니다.
 *
 * DeviceStatusReportWorker에서 주기적으로 호출하여
 * 서버에 보고할 데이터를 생성합니다.
 */
class DeviceInfoCollector(private val context: Context) {

    companion object {
        private const val TAG = "DeviceInfoCollector"
    }

    /**
     * 서버에 보고할 기기 상태 데이터를 수집합니다.
     */
    fun collect(): StatusReportRequest {
        return StatusReportRequest(
            batteryLevel = getBatteryLevel(),
            batteryCharging = isBatteryCharging(),
            storageTotalMb = getStorageTotal(),
            storageUsedMb = getStorageUsed(),
            storageFreeMb = getStorageFree(),
            network = getNetworkInfo(),
            location = null, // 위치는 선택적 - 별도 권한 필요
            installedApps = getInstalledApps(),
            policyApplied = null, // PolicyRepository에서 별도 조회
            policyId = null,
            dpcVersionCode = BuildConfig.VERSION_CODE,
            dpcVersionName = BuildConfig.VERSION_NAME,
            fcmToken = null, // FirebaseMessaging에서 별도 조회
            uptimeSeconds = getUptimeSeconds(),
        )
    }

    // ── 배터리 ──────────────────────────────────────────

    private fun getBatteryLevel(): Int? {
        return try {
            val batteryManager = context.getSystemService(Context.BATTERY_SERVICE)
                as BatteryManager
            batteryManager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
        } catch (e: Exception) {
            Log.w(TAG, "Failed to get battery level", e)
            null
        }
    }

    private fun isBatteryCharging(): Boolean? {
        return try {
            val intentFilter = IntentFilter(Intent.ACTION_BATTERY_CHANGED)
            val batteryStatus = context.registerReceiver(null, intentFilter)
            val status = batteryStatus?.getIntExtra(BatteryManager.EXTRA_STATUS, -1) ?: -1
            status == BatteryManager.BATTERY_STATUS_CHARGING ||
                status == BatteryManager.BATTERY_STATUS_FULL
        } catch (e: Exception) {
            Log.w(TAG, "Failed to get charging status", e)
            null
        }
    }

    // ── 스토리지 ────────────────────────────────────────

    private fun getStorageTotal(): Long? {
        return try {
            val stat = StatFs(Environment.getDataDirectory().path)
            stat.totalBytes / (1024 * 1024) // MB
        } catch (e: Exception) {
            Log.w(TAG, "Failed to get storage total", e)
            null
        }
    }

    private fun getStorageFree(): Long? {
        return try {
            val stat = StatFs(Environment.getDataDirectory().path)
            stat.availableBytes / (1024 * 1024) // MB
        } catch (e: Exception) {
            Log.w(TAG, "Failed to get storage free", e)
            null
        }
    }

    private fun getStorageUsed(): Long? {
        val total = getStorageTotal() ?: return null
        val free = getStorageFree() ?: return null
        return total - free
    }

    // ── 네트워크 ────────────────────────────────────────

    private fun getNetworkInfo(): StatusReportRequest.NetworkInfo? {
        return try {
            val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE)
                as ConnectivityManager
            val network = connectivityManager.activeNetwork ?: return null
            val capabilities = connectivityManager.getNetworkCapabilities(network) ?: return null

            val type = when {
                capabilities.hasTransport(NetworkCapabilities.TRANSPORT_WIFI) -> "WIFI"
                capabilities.hasTransport(NetworkCapabilities.TRANSPORT_CELLULAR) -> "CELLULAR"
                capabilities.hasTransport(NetworkCapabilities.TRANSPORT_ETHERNET) -> "ETHERNET"
                else -> "UNKNOWN"
            }

            var wifiSsid: String? = null
            var ipAddress: String? = null

            if (type == "WIFI") {
                val wifiManager = context.applicationContext
                    .getSystemService(Context.WIFI_SERVICE) as WifiManager
                val wifiInfo = wifiManager.connectionInfo
                wifiSsid = wifiInfo.ssid?.removeSurrounding("\"")
                    ?.takeIf { it != "<unknown ssid>" }

                // IP 주소
                val ip = wifiInfo.ipAddress
                if (ip != 0) {
                    ipAddress = String.format(
                        "%d.%d.%d.%d",
                        ip and 0xff,
                        ip shr 8 and 0xff,
                        ip shr 16 and 0xff,
                        ip shr 24 and 0xff,
                    )
                }
            }

            // LinkProperties에서 IP 주소 조회 (더 정확)
            if (ipAddress == null) {
                val linkProperties = connectivityManager.getLinkProperties(network)
                ipAddress = linkProperties?.linkAddresses
                    ?.firstOrNull { it.address.hostAddress?.contains('.') == true }
                    ?.address?.hostAddress
            }

            StatusReportRequest.NetworkInfo(
                type = type,
                wifiSsid = wifiSsid,
                ipAddress = ipAddress,
            )
        } catch (e: Exception) {
            Log.w(TAG, "Failed to get network info", e)
            null
        }
    }

    // ── 설치된 앱 목록 ──────────────────────────────────

    private fun getInstalledApps(): List<StatusReportRequest.InstalledAppInfo> {
        return try {
            val pm = context.packageManager
            val packages = pm.getInstalledPackages(0)

            packages.map { packageInfo ->
                val isSystem = (packageInfo.applicationInfo?.flags
                    ?.and(ApplicationInfo.FLAG_SYSTEM)) != 0

                StatusReportRequest.InstalledAppInfo(
                    packageName = packageInfo.packageName,
                    appName = packageInfo.applicationInfo
                        ?.loadLabel(pm)?.toString(),
                    versionCode = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
                        packageInfo.longVersionCode.toInt()
                    } else {
                        @Suppress("DEPRECATION")
                        packageInfo.versionCode
                    },
                    versionName = packageInfo.versionName,
                    isSystem = isSystem,
                )
            }.sortedBy { it.packageName }
        } catch (e: Exception) {
            Log.w(TAG, "Failed to get installed apps", e)
            emptyList()
        }
    }

    // ── 업타임 ──────────────────────────────────────────

    private fun getUptimeSeconds(): Long {
        return SystemClock.elapsedRealtime() / 1000
    }
}
```

### 6.8.3 DeviceStatusReportWorker.kt

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/worker/DeviceStatusReportWorker.kt`

```kotlin
package com.placen.androiddevicepolicy.worker

import android.content.Context
import android.util.Log
import androidx.work.CoroutineWorker
import androidx.work.WorkerParameters
import com.google.firebase.messaging.FirebaseMessaging
import com.placen.androiddevicepolicy.network.ApiClient
import com.placen.androiddevicepolicy.policy.PolicyManager
import com.placen.androiddevicepolicy.policy.PolicyRepository
import com.placen.androiddevicepolicy.util.DeviceInfoCollector
import kotlinx.coroutines.tasks.await

/**
 * 기기 상태를 서버에 주기적으로 보고하는 Worker.
 *
 * 실행 주기: 15분 (WorkManager PeriodicWork)
 * 네트워크 연결 시에만 실행됩니다.
 *
 * 보고 후 서버 응답에 포함된 pending_commands를 처리합니다.
 * 이는 FCM 실패 시 폴백 메커니즘으로 동작합니다.
 */
class DeviceStatusReportWorker(
    context: Context,
    params: WorkerParameters,
) : CoroutineWorker(context, params) {

    companion object {
        private const val TAG = "StatusReportWorker"
    }

    override suspend fun doWork(): Result {
        Log.d(TAG, "Starting device status report")

        return try {
            // 1. 기기 정보 수집
            val collector = DeviceInfoCollector(applicationContext)
            val statusReport = collector.collect()

            // 2. 정책 상태 추가
            val policyRepo = PolicyRepository(applicationContext)
            val currentPolicy = policyRepo.getCurrentPolicy()
            val enrichedReport = statusReport.copy(
                policyApplied = currentPolicy != null,
                policyId = currentPolicy?.policyId,
            )

            // 3. FCM 토큰 추가
            val fcmToken = try {
                FirebaseMessaging.getInstance().token.await()
            } catch (e: Exception) {
                null
            }
            val finalReport = enrichedReport.copy(fcmToken = fcmToken)

            // 4. 서버에 보고
            val apiClient = ApiClient(applicationContext)
            val response = apiClient.reportDeviceStatus(finalReport)

            // 5. 대기 명령 처리 (FCM 폴백)
            if (response != null && response.pendingCommands.isNotEmpty()) {
                Log.i(TAG, "Processing ${response.pendingCommands.size} pending commands")
                val commandProcessor = CommandProcessor(applicationContext)
                for (command in response.pendingCommands) {
                    commandProcessor.execute(command)
                }
            }

            Log.d(TAG, "Status report completed successfully")
            Result.success()
        } catch (e: Exception) {
            Log.e(TAG, "Status report failed", e)
            // 재시도 (최대 3회)
            if (runAttemptCount < 3) {
                Result.retry()
            } else {
                Result.failure()
            }
        }
    }
}
```

---

## 6.9 인증

### 6.9.1 인증 방식 비교

| 방식 | 대상 | 설명 | 보안 수준 |
|------|------|------|-----------|
| **API Key** | DPC 앱 (기기) | 기기 등록 시 서버가 발급한 랜덤 키 | 중간 |
| **JWT** | 관리자 (웹 콘솔) | 로그인 후 발급, Access/Refresh 토큰 | 높음 |

### 6.9.2 기기 인증 (API Key)

```
기기 등록 시:
서버 → API Key 발급 (dk_xxx...) → DPC 앱이 DataStore에 저장

이후 모든 기기 API 호출 시:
Authorization: Bearer dk_a1b2c3d4e5f6g7h8i9j0k1l2...

서버가 api_key로 devices 테이블을 조회하여 기기를 식별합니다.
```

**API Key 형식:** `dk_` + 48바이트 base64url 인코딩 = 약 68자

**보안 고려사항:**
- HTTPS를 반드시 사용하여 전송 중 노출 방지
- API Key는 기기의 DataStore (암호화된 SharedPreferences)에 저장
- 기기 분실 시 서버에서 해당 API Key를 무효화

### 6.9.3 관리자 인증 (JWT)

```
로그인:
POST /api/auth/login { username, password }
→ { access_token (1시간), refresh_token (7일) }

API 호출:
Authorization: Bearer eyJhbGciOiJIUzI1NiI...

토큰 갱신:
POST /api/auth/refresh { refresh_token }
→ { new access_token, new refresh_token }
```

**JWT Payload 구조:**
```json
{
    "sub": "admin-uuid",
    "role": "super_admin",
    "type": "access",
    "exp": 1712581200,
    "iat": 1712577600
}
```

**역할 기반 접근 제어 (RBAC):**

| 역할 | 기기 조회 | 정책 관리 | 명령 전송 | 관리자 관리 |
|------|-----------|-----------|-----------|-------------|
| `super_admin` | O | O | O | O |
| `admin` | O | O | O | X |
| `viewer` | O | X | X | X |

### 6.9.4 인증 미들웨어 사용 예시

```python
# 관리자 전용 API (JWT 필요)
@router.get("/api/devices")
async def list_devices(admin: Admin = Depends(get_current_admin)):
    ...

# 기기 전용 API (API Key 필요)
@router.post("/api/devices/{id}/status")
async def report_status(device: Device = Depends(get_current_device)):
    ...

# 특정 역할 전용
@router.delete("/api/admins/{id}", dependencies=[Depends(require_role("super_admin"))])
async def delete_admin():
    ...
```

---

## 6.10 배포

### 6.10.1 Dockerfile

```dockerfile
# Dockerfile

FROM python:3.12-slim

# 시스템 의존성
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        gcc \
        libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# 작업 디렉토리
WORKDIR /app

# Python 의존성 설치 (캐시 최적화를 위해 먼저 복사)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 소스 복사
COPY . .

# 업로드 디렉토리 생성
RUN mkdir -p /app/uploads/apks

# 비루트 사용자
RUN adduser --disabled-password --gecos "" appuser && \
    chown -R appuser:appuser /app
USER appuser

# 포트
EXPOSE 8000

# 실행
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 6.10.2 docker-compose.yml

```yaml
# docker-compose.yml

version: "3.9"

services:
  # ── 백엔드 서버 ────────────────────────────────
  server:
    build: .
    container_name: mdm-server
    restart: unless-stopped
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://mdm:mdm_password@postgres:5432/mdm_db
      - REDIS_URL=redis://redis:6379/0
      - JWT_SECRET_KEY=${JWT_SECRET_KEY:-change-this-secret-key-in-production}
      - FIREBASE_CREDENTIALS_PATH=/app/firebase-service-account.json
      - FIREBASE_PROJECT_ID=${FIREBASE_PROJECT_ID}
      - SERVER_BASE_URL=${SERVER_BASE_URL:-http://localhost:8000}
      - DEBUG=${DEBUG:-false}
      - CORS_ORIGINS=${CORS_ORIGINS:-["http://localhost:3000"]}
    volumes:
      - ./firebase-service-account.json:/app/firebase-service-account.json:ro
      - apk-uploads:/app/uploads/apks
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - mdm-network

  # ── PostgreSQL ─────────────────────────────────
  postgres:
    image: postgres:16-alpine
    container_name: mdm-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: mdm_db
      POSTGRES_USER: mdm
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-mdm_password}
      PGDATA: /var/lib/postgresql/data/pgdata
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U mdm -d mdm_db"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - mdm-network

  # ── Redis ──────────────────────────────────────
  redis:
    image: redis:7-alpine
    container_name: mdm-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    networks:
      - mdm-network

  # ── Nginx (HTTPS 리버스 프록시) ────────────────
  nginx:
    image: nginx:alpine
    container_name: mdm-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - certbot-etc:/etc/letsencrypt:ro
      - certbot-var:/var/lib/letsencrypt
    depends_on:
      - server
    networks:
      - mdm-network

  # ── Certbot (Let's Encrypt SSL) ───────────────
  certbot:
    image: certbot/certbot
    container_name: mdm-certbot
    volumes:
      - certbot-etc:/etc/letsencrypt
      - certbot-var:/var/lib/letsencrypt
      - ./nginx/html:/var/www/html
    # 인증서 갱신: docker compose run certbot renew
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do sleep 12h & wait $${!}; certbot renew; done'"

# ── 볼륨 ─────────────────────────────────────────
volumes:
  postgres-data:
  redis-data:
  apk-uploads:
  certbot-etc:
  certbot-var:

# ── 네트워크 ─────────────────────────────────────
networks:
  mdm-network:
    driver: bridge
```

### 6.10.3 환경변수 설정

```bash
# .env.example
# 이 파일을 .env로 복사하고 실제 값으로 변경하세요.

# ── 서버 설정 ─────────────────────────────────────
DEBUG=false
SERVER_BASE_URL=https://mdm.example.com
CORS_ORIGINS=["https://admin.example.com"]

# ── 데이터베이스 ──────────────────────────────────
POSTGRES_PASSWORD=strong-random-password-here

# ── JWT ───────────────────────────────────────────
JWT_SECRET_KEY=your-256-bit-secret-key-generate-with-openssl-rand-hex-32

# ── Firebase ──────────────────────────────────────
FIREBASE_PROJECT_ID=your-firebase-project-id
# firebase-service-account.json은 프로젝트 루트에 배치
```

**시크릿 키 생성:**
```bash
# JWT Secret Key 생성
openssl rand -hex 32

# PostgreSQL 비밀번호 생성
openssl rand -base64 24
```

### 6.10.4 Nginx 설정

```nginx
# nginx/conf.d/default.conf

upstream mdm_server {
    server server:8000;
}

# HTTP → HTTPS 리다이렉트
server {
    listen 80;
    server_name mdm.example.com;

    # Let's Encrypt 인증
    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS
server {
    listen 443 ssl;
    http2 on;
    server_name mdm.example.com;

    # SSL 인증서
    ssl_certificate /etc/letsencrypt/live/mdm.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mdm.example.com/privkey.pem;

    # SSL 보안 설정
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;

    # 보안 헤더
    add_header Strict-Transport-Security "max-age=63072000" always;
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options DENY;
    add_header X-XSS-Protection "1; mode=block";

    # 요청 크기 제한 (APK 업로드)
    client_max_body_size 200M;

    # API 프록시
    location /api/ {
        proxy_pass http://mdm_server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }

    # APK 다운로드
    location /apks/ {
        proxy_pass http://mdm_server;
        proxy_set_header Host $host;
        proxy_buffering on;
        proxy_cache_valid 200 1h;
    }

    # Swagger UI
    location /docs {
        proxy_pass http://mdm_server;
        proxy_set_header Host $host;
    }

    location /openapi.json {
        proxy_pass http://mdm_server;
        proxy_set_header Host $host;
    }

    # 헬스 체크
    location /health {
        proxy_pass http://mdm_server;
        access_log off;
    }
}
```

### 6.10.5 배포 절차

```bash
# 1. 서버 준비 (Ubuntu 22.04+ 가정)
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-v2

# 2. 프로젝트 클론
git clone https://github.com/your-org/mdm-server.git
cd mdm-server

# 3. 환경변수 설정
cp .env.example .env
nano .env   # 실제 값으로 변경

# 4. Firebase 서비스 계정 키 배치
# firebase-service-account.json을 프로젝트 루트에 복사

# 5. SSL 인증서 발급 (첫 배포 시)
# 먼저 nginx.conf에서 SSL 관련 설정을 주석 처리하고 HTTP로 시작
docker compose up -d nginx
docker compose run certbot certonly \
    --webroot \
    --webroot-path=/var/www/html \
    -d mdm.example.com

# 6. nginx.conf에서 SSL 설정 활성화 후 재시작

# 7. 전체 서비스 시작
docker compose up -d

# 8. DB 초기화 (첫 배포 시)
docker compose exec server alembic upgrade head

# 9. 상태 확인
docker compose ps
curl https://mdm.example.com/health

# 10. 로그 확인
docker compose logs -f server
```

### 6.10.6 인증서 자동 갱신 (Cron)

```bash
# crontab -e
# 매일 새벽 3시에 인증서 갱신 확인
0 3 * * * cd /path/to/mdm-server && docker compose run --rm certbot renew && docker compose exec nginx nginx -s reload
```

---

## 6.11 완료 체크리스트

### 서버 측

- [ ] Python 3.12+ 및 의존성 설치 (`pip install -r requirements.txt`)
- [ ] PostgreSQL 설치 및 데이터베이스 생성
- [ ] SQL 스키마 적용 (테이블, 인덱스, 트리거)
- [ ] SQLAlchemy 모델 작성 (`app/models.py`)
- [ ] Pydantic 스키마 작성 (`app/schemas/`)
- [ ] 환경 설정 (`app/config.py`, `.env`)
- [ ] 데이터베이스 연결 (`app/database.py`)
- [ ] 인증 유틸리티 (`app/utils/security.py`)
- [ ] 인증 미들웨어 (`app/middleware/auth_middleware.py`)
- [ ] 인증 라우터 (`app/routers/auth.py`) - 로그인, 토큰 갱신
- [ ] 기기 라우터 (`app/routers/devices.py`) - 등록, 목록, 상세, 상태, 명령
- [ ] 정책 라우터 (`app/routers/policies.py`) - CRUD, 할당
- [ ] 앱 라우터 (`app/routers/apps.py`) - 업로드, 목록
- [ ] FCM 서비스 (`app/services/fcm_service.py`)
- [ ] 명령 서비스 (`app/services/command_service.py`)
- [ ] 감사 로그 서비스 (`app/services/audit_service.py`)
- [ ] FastAPI 앱 진입점 (`app/main.py`)
- [ ] Swagger UI에서 모든 API 테스트 (`/docs`)
- [ ] Alembic 마이그레이션 설정

### Firebase 설정

- [ ] Firebase 프로젝트 생성
- [ ] Android 앱 등록 (패키지: `com.placen.androiddevicepolicy`)
- [ ] `google-services.json` 다운로드 후 `app/` 디렉토리에 배치
- [ ] 서비스 계정 키 생성 및 서버에 배치
- [ ] FCM 메시지 발송 테스트

### 앱 측 (DPC)

- [ ] `DeviceRegistration.kt` 구현 - 서버 등록
- [ ] `PolicyFCMService.kt` 구현 - FCM 명령 수신 및 처리
- [ ] `DeviceInfoCollector.kt` 구현 - 기기 정보 수집
- [ ] `DeviceStatusReportWorker.kt` 구현 - 주기적 상태 보고
- [ ] `ApiClient.kt` 구현 - 서버 API 호출 (Retrofit)
- [ ] `AuthInterceptor.kt` 구현 - API Key 헤더 자동 추가
- [ ] 프로비저닝 완료 시 서버 등록 호출 확인
- [ ] FCM 토큰 갱신 시 서버 업데이트 확인
- [ ] 모든 명령 타입 테스트 (LOCK, WIPE, REBOOT, INSTALL_APP, SYNC_POLICY, SET_KIOSK)

### 배포

- [ ] Dockerfile 작성 및 이미지 빌드
- [ ] docker-compose.yml 작성 (서버 + PostgreSQL + Redis + Nginx)
- [ ] `.env` 파일 설정 (운영 환경 값)
- [ ] Nginx 리버스 프록시 설정
- [ ] Let's Encrypt SSL 인증서 발급
- [ ] 인증서 자동 갱신 Cron 설정
- [ ] `docker compose up -d` 정상 기동 확인
- [ ] `curl https://mdm.example.com/health` 응답 확인
- [ ] 기기 등록 → 정책 조회 → 명령 전송 E2E 테스트
- [ ] Git 커밋: "Phase 6: 관리 서버 구축"

---

> **이전:** [Phase 5: APK 호스팅 & QR 코드](./phase-5-apk-hosting-qr.md)
> **다음:** [Phase 7: 통합 테스트 & 디버깅](./phase-7-testing.md)
