# 옵션 A: Android Management API (AMAPI) 구현 계획

## 개요

Google이 제공하는 Android Management API를 사용하여 기기를 프로비저닝하고 관리하는 방식.
DPC 앱을 직접 개발하지 않고, Google의 Android Device Policy 앱을 활용한다.

```
[EMM 서버(백엔드)] ──AMAPI──> [Google 서버] ──정책──> [Android Device Policy 앱(기기)]
```

## 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────┐
│                    EMM 관리 콘솔 (웹)                      │
│  - QR 코드 생성/관리                                      │
│  - 정책 편집                                              │
│  - 기기 목록/상태 조회                                     │
│  - 원격 명령 (잠금, 초기화)                                │
└────────────────────┬────────────────────────────────────┘
                     │ REST API
┌────────────────────▼────────────────────────────────────┐
│                 EMM 백엔드 서버                            │
│  - AMAPI 호출 (Google API Client)                        │
│  - Enrollment Token 관리                                  │
│  - Pub/Sub 구독 (기기 이벤트 수신)                         │
│  - DB: 기기/정책/토큰 메타데이터                            │
└────────────────────┬────────────────────────────────────┘
                     │ AMAPI (REST/gRPC)
┌────────────────────▼────────────────────────────────────┐
│               Google AMAPI 서버                           │
│  - Enterprise/Policy/Device 관리                          │
│  - Managed Google Play 연동                               │
└────────────────────┬────────────────────────────────────┘
                     │ FCM Push
┌────────────────────▼────────────────────────────────────┐
│            Android 기기                                   │
│  ┌──────────────────────────────────┐                    │
│  │  Android Device Policy (Google DPC)│                   │
│  │  - 정책 수신 및 적용               │                    │
│  │  - 앱 설치/제거                    │                    │
│  │  - 기기 상태 보고                  │                    │
│  └──────────────────────────────────┘                    │
│  ┌──────────────────────────────────┐                    │
│  │  사내 앱 (FORCE_INSTALLED)        │                    │
│  └──────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────┘
```

## 전체 흐름

```
1. Google Cloud 프로젝트 설정           → Phase 1
2. EMM 백엔드 서버 구축 (AMAPI 호출)    → Phase 2
3. 추가 앱 배포 설정                     → Phase 3
4. 기기 프로비저닝 (QR 스캔)             → Phase 4
5. 기기 관리 기능 구현                   → Phase 5
```

## Phase 별 문서

| Phase | 제목 | 문서 |
|---|---|---|
| 1 | Google Cloud 프로젝트 설정 | [phase-1-gcp-setup.md](./phase-1-gcp-setup.md) |
| 2 | EMM 백엔드 서버 구축 | [phase-2-emm-backend.md](./phase-2-emm-backend.md) |
| 3 | 추가 앱 배포 (APK 설치) | [phase-3-app-deployment.md](./phase-3-app-deployment.md) |
| 4 | 기기 프로비저닝 | [phase-4-provisioning.md](./phase-4-provisioning.md) |
| 5 | 기기 관리 기능 구현 | [phase-5-device-management.md](./phase-5-device-management.md) |

## 구현 일정 (예상)

| 단계 | 내용 | 기간 |
|---|---|---|
| Phase 1 | GCP 설정, API 활성화, 서비스 계정 | 1일 |
| Phase 2 | EMM 백엔드 서버 (CRUD + QR 생성) | 1~2주 |
| Phase 3 | 앱 배포 설정 (Managed Google Play) | 2~3일 |
| Phase 4 | 기기 프로비저닝 테스트 | 2~3일 |
| Phase 5 | 관리 기능 (모니터링, 원격 명령) | 1~2주 |

## 장점과 한계

### 장점
- DPC 앱 개발 불필요 (Google이 관리)
- 정책 변경이 서버에서 즉시 반영
- OTA 업데이트, 보안 패치 등 Google이 DPC 유지보수
- Zero-touch Enrollment과 연동 가능
- Pub/Sub으로 실시간 이벤트 수신

### 한계
- Permissible Usage 정책 제한 (내부 전용 사용 불허)
- 기본 쿼터 500대 (증가 심사 필요)
- 외부 URL에서 직접 APK 설치 불가 → Managed Google Play 경유 필요
- Google 서버 의존 (오프라인 환경 제한)
- EMM 백엔드 서버를 별도로 구축해야 함

## 참고 자료

- [Android Management API 공식 문서](https://developers.google.com/android/management)
- [Google Codelab - 기기 관리 체험](https://developer.android.com/codelabs/android-management-api)
- [AMAPI Quickstart Notebook](https://github.com/google/android-management-api-samples)
- [Permissible Usage 정책](https://developers.google.com/android/management/permissible-usage)
- [Enroll and Provision a Device](https://developers.google.com/android/management/provision-device)
