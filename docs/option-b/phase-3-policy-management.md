# Phase 3: 정책 관리 구현

## 목표

DevicePolicyManager API를 래핑하는 PolicyManager를 구현하고, 서버에서 받은 정책을 로컬에 캐시하며, WorkManager를 통해 주기적으로 동기화하는 전체 정책 관리 파이프라인을 구축합니다.

---

## 3.1 정책 데이터 모델

### `DevicePolicy.kt` - 메인 정책 모델

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/policy/model/DevicePolicy.kt`

```kotlin
package com.placen.androiddevicepolicy.policy.model

import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

/**
 * DevicePolicy - 서버에서 수신하는 전체 정책 데이터 모델
 *
 * 서버와 DPC 앱 간 정책 통신의 핵심 데이터 구조입니다.
 * 각 필드는 null이면 "정책 미설정(기본값 유지)"을 의미합니다.
 */
@Serializable
data class DevicePolicy(
    /** 정책 고유 ID (서버에서 발급) */
    @SerialName("policy_id")
    val policyId: String = "",

    /** 정책 버전 (변경 감지용) */
    @SerialName("version")
    val version: Int = 0,

    /** 정책 해시 (빠른 변경 감지용) */
    @SerialName("hash")
    val hash: String = "",

    /** 마지막 수정 시간 (ISO 8601) */
    @SerialName("updated_at")
    val updatedAt: String = "",

    // ════════════════════════════════════════════
    //  비밀번호 정책
    // ════════════════════════════════════════════

    @SerialName("password")
    val password: PasswordPolicy? = null,

    // ════════════════════════════════════════════
    //  기기 제한 정책
    // ════════════════════════════════════════════

    @SerialName("restrictions")
    val restrictions: RestrictionPolicy? = null,

    // ════════════════════════════════════════════
    //  키오스크 모드 정책
    // ════════════════════════════════════════════

    @SerialName("kiosk")
    val kiosk: KioskPolicy? = null,

    // ════════════════════════════════════════════
    //  네트워크 정책
    // ════════════════════════════════════════════

    @SerialName("network")
    val network: NetworkPolicy? = null,

    // ════════════════════════════════════════════
    //  앱 관리 정책
    // ════════════════════════════════════════════

    @SerialName("apps")
    val apps: AppManagementPolicy? = null,

    // ════════════════════════════════════════════
    //  시스템 업데이트 정책
    // ════════════════════════════════════════════

    @SerialName("system_update")
    val systemUpdate: SystemUpdatePolicyData? = null,

    // ════════════════════════════════════════════
    //  잠금 화면 정책
    // ════════════════════════════════════════════

    @SerialName("keyguard")
    val keyguard: KeyguardPolicy? = null,
)

// ════════════════════════════════════════════════════════
//  하위 정책 모델
// ════════════════════════════════════════════════════════

/**
 * 비밀번호 정책
 */
@Serializable
data class PasswordPolicy(
    /** 비밀번호 최소 길이 (0 = 제한 없음) */
    @SerialName("min_length")
    val minLength: Int? = null,

    /**
     * 비밀번호 복잡도 (Android 12+, API 31+)
     * - "none": PASSWORD_COMPLEXITY_NONE
     * - "low": PASSWORD_COMPLEXITY_LOW (패턴 또는 PIN)
     * - "medium": PASSWORD_COMPLEXITY_MEDIUM (PIN 4자리+ 또는 영숫자)
     * - "high": PASSWORD_COMPLEXITY_HIGH (PIN 8자리+ 또는 영숫자 6자리+)
     */
    @SerialName("complexity")
    val complexity: String? = null,

    /**
     * 비밀번호 품질 (Android 11 이하)
     * - "unspecified": PASSWORD_QUALITY_UNSPECIFIED
     * - "biometric_weak": PASSWORD_QUALITY_BIOMETRIC_WEAK
     * - "something": PASSWORD_QUALITY_SOMETHING
     * - "numeric": PASSWORD_QUALITY_NUMERIC
     * - "numeric_complex": PASSWORD_QUALITY_NUMERIC_COMPLEX
     * - "alphabetic": PASSWORD_QUALITY_ALPHABETIC
     * - "alphanumeric": PASSWORD_QUALITY_ALPHANUMERIC
     * - "complex": PASSWORD_QUALITY_COMPLEX
     */
    @SerialName("quality")
    val quality: String? = null,

    /** 비밀번호 만료 기간 (일 단위, 0 = 만료 없음) */
    @SerialName("expiration_days")
    val expirationDays: Int? = null,

    /** 비밀번호 히스토리 길이 (이전 N개 비밀번호 재사용 불가) */
    @SerialName("history_length")
    val historyLength: Int? = null,

    /** 최대 비밀번호 실패 횟수 (초과 시 기기 초기화, 0 = 제한 없음) */
    @SerialName("max_failed_attempts")
    val maxFailedAttempts: Int? = null,

    /** 비활성 시 자동 잠금 시간 (초) */
    @SerialName("max_inactivity_lock_seconds")
    val maxInactivityLockSeconds: Int? = null,

    /** 최소 대문자 수 (quality가 complex일 때) */
    @SerialName("min_uppercase")
    val minUppercase: Int? = null,

    /** 최소 소문자 수 */
    @SerialName("min_lowercase")
    val minLowercase: Int? = null,

    /** 최소 숫자 수 */
    @SerialName("min_numeric")
    val minNumeric: Int? = null,

    /** 최소 특수문자 수 */
    @SerialName("min_symbols")
    val minSymbols: Int? = null,
)

/**
 * 기기 제한 정책
 * UserManager의 제한 상수를 ON/OFF로 매핑
 */
@Serializable
data class RestrictionPolicy(
    // ── 카메라/미디어 ──
    /** 카메라 비활성화 */
    @SerialName("disable_camera")
    val disableCamera: Boolean? = null,

    /** 화면 캡처 비활성화 */
    @SerialName("disable_screen_capture")
    val disableScreenCapture: Boolean? = null,

    /** 마이크 음소거 */
    @SerialName("disable_microphone")
    val disableMicrophone: Boolean? = null,

    // ── USB/연결 ──
    /** USB 파일 전송 비활성화 */
    @SerialName("disable_usb_file_transfer")
    val disableUsbFileTransfer: Boolean? = null,

    /** USB 디버깅 비활성화 */
    @SerialName("disable_usb_debugging")
    val disableUsbDebugging: Boolean? = null,

    /** 블루투스 비활성화 */
    @SerialName("disable_bluetooth")
    val disableBluetooth: Boolean? = null,

    /** 블루투스 공유 비활성화 */
    @SerialName("disable_bluetooth_sharing")
    val disableBluetoothSharing: Boolean? = null,

    /** NFC 비활성화 */
    @SerialName("disable_nfc")
    val disableNfc: Boolean? = null,

    // ── 앱 설치/제거 ──
    /** 앱 설치 비활성화 */
    @SerialName("disable_install_apps")
    val disableInstallApps: Boolean? = null,

    /** 앱 제거 비활성화 */
    @SerialName("disable_uninstall_apps")
    val disableUninstallApps: Boolean? = null,

    /** 알 수 없는 소스에서 앱 설치 비활성화 */
    @SerialName("disable_install_unknown_sources")
    val disableInstallUnknownSources: Boolean? = null,

    // ── 기기 관리 ──
    /** 공장 초기화 비활성화 */
    @SerialName("disable_factory_reset")
    val disableFactoryReset: Boolean? = null,

    /** 안전 모드 부팅 비활성화 */
    @SerialName("disable_safe_boot")
    val disableSafeBoot: Boolean? = null,

    /** 비행기 모드 변경 비활성화 */
    @SerialName("disable_airplane_mode")
    val disableAirplaneMode: Boolean? = null,

    // ── 네트워크 ──
    /** WiFi 설정 변경 비활성화 */
    @SerialName("disable_wifi_config")
    val disableWifiConfig: Boolean? = null,

    /** 모바일 데이터 비활성화 */
    @SerialName("disable_mobile_data")
    val disableMobileData: Boolean? = null,

    /** 테더링/핫스팟 비활성화 */
    @SerialName("disable_tethering")
    val disableTethering: Boolean? = null,

    /** VPN 설정 비활성화 */
    @SerialName("disable_vpn_config")
    val disableVpnConfig: Boolean? = null,

    // ── 콘텐츠 ──
    /** SMS/MMS 비활성화 */
    @SerialName("disable_sms")
    val disableSms: Boolean? = null,

    /** 외부 전화 비활성화 */
    @SerialName("disable_outgoing_calls")
    val disableOutgoingCalls: Boolean? = null,

    /** 클립보드 공유 비활성화 */
    @SerialName("disable_cross_profile_copy_paste")
    val disableCrossProfileCopyPaste: Boolean? = null,

    // ── 설정 ──
    /** 날짜/시간 변경 비활성화 */
    @SerialName("disable_set_wallpaper")
    val disableSetWallpaper: Boolean? = null,

    /** 위치 서비스 설정 변경 비활성화 */
    @SerialName("disable_location_sharing")
    val disableLocationSharing: Boolean? = null,

    /** 계정 추가/제거 비활성화 */
    @SerialName("disable_modify_accounts")
    val disableModifyAccounts: Boolean? = null,
)

/**
 * 키오스크 모드 정책
 */
@Serializable
data class KioskPolicy(
    /** 키오스크 모드 활성화 */
    @SerialName("enabled")
    val enabled: Boolean = false,

    /** 키오스크 모드에서 실행할 앱 패키지명 목록 */
    @SerialName("allowed_packages")
    val allowedPackages: List<String> = emptyList(),

    /**
     * 키오스크 모드에서 허용할 기능 (비트 플래그)
     * - "system_info": LOCK_TASK_FEATURE_SYSTEM_INFO
     * - "notifications": LOCK_TASK_FEATURE_NOTIFICATIONS
     * - "home": LOCK_TASK_FEATURE_HOME
     * - "overview": LOCK_TASK_FEATURE_OVERVIEW
     * - "global_actions": LOCK_TASK_FEATURE_GLOBAL_ACTIONS
     * - "keyguard": LOCK_TASK_FEATURE_KEYGUARD
     */
    @SerialName("allowed_features")
    val allowedFeatures: List<String> = emptyList(),
)

/**
 * 네트워크 정책
 */
@Serializable
data class NetworkPolicy(
    /** WiFi 설정 목록 */
    @SerialName("wifi_configs")
    val wifiConfigs: List<WifiConfig>? = null,

    /** 글로벌 HTTP 프록시 설정 */
    @SerialName("global_proxy")
    val globalProxy: ProxyConfig? = null,

    /** 네트워크 로깅 활성화 */
    @SerialName("enable_network_logging")
    val enableNetworkLogging: Boolean? = null,
)

@Serializable
data class WifiConfig(
    @SerialName("ssid") val ssid: String,
    @SerialName("password") val password: String? = null,
    @SerialName("security_type") val securityType: String = "WPA2", // OPEN, WPA, WPA2, WPA3
    @SerialName("hidden") val hidden: Boolean = false,
)

@Serializable
data class ProxyConfig(
    @SerialName("host") val host: String,
    @SerialName("port") val port: Int,
    @SerialName("exclusion_list") val exclusionList: List<String> = emptyList(),
)

/**
 * 앱 관리 정책
 */
@Serializable
data class AppManagementPolicy(
    /** 숨길 앱 패키지 목록 */
    @SerialName("hidden_apps")
    val hiddenApps: List<String>? = null,

    /** 삭제 차단할 앱 패키지 목록 */
    @SerialName("uninstall_blocked_apps")
    val uninstallBlockedApps: List<String>? = null,

    /** 설치할 앱 목록 */
    @SerialName("install_apps")
    val installApps: List<AppInstallInfo>? = null,

    /** 제거할 앱 목록 */
    @SerialName("uninstall_apps")
    val uninstallApps: List<String>? = null,

    /** 허용된 앱 목록 (화이트리스트 모드, null이면 비활성) */
    @SerialName("permitted_apps")
    val permittedApps: List<String>? = null,
)

@Serializable
data class AppInstallInfo(
    @SerialName("package_name") val packageName: String,
    @SerialName("apk_url") val apkUrl: String,
    @SerialName("version_code") val versionCode: Int? = null,
    @SerialName("sha256_checksum") val sha256Checksum: String? = null,
    @SerialName("auto_update") val autoUpdate: Boolean = true,
)

/**
 * 시스템 업데이트 정책
 */
@Serializable
data class SystemUpdatePolicyData(
    /**
     * 업데이트 모드
     * - "automatic": 자동 설치
     * - "windowed": 특정 시간대에만 설치
     * - "postpone": 최대 30일 연기
     */
    @SerialName("mode")
    val mode: String = "automatic",

    /** windowed 모드: 시작 시간 (분 단위, 0-1440) */
    @SerialName("window_start")
    val windowStart: Int? = null,

    /** windowed 모드: 종료 시간 (분 단위, 0-1440) */
    @SerialName("window_end")
    val windowEnd: Int? = null,
)

/**
 * 잠금 화면 정책
 */
@Serializable
data class KeyguardPolicy(
    /**
     * 비활성화할 잠금 화면 기능 목록
     * - "trust_agents": 신뢰 에이전트
     * - "fingerprint": 지문
     * - "face": 얼굴 인식
     * - "iris": 홍채 인식
     * - "unredacted_notifications": 잠금 화면 알림 내용 표시
     * - "remote_input": 잠금 화면에서 답장
     * - "all_features": 모든 기능 비활성화
     */
    @SerialName("disabled_features")
    val disabledFeatures: List<String>? = null,
)
```

### `DeviceStatus.kt` - 기기 상태 모델

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/policy/model/DeviceStatus.kt`

```kotlin
package com.placen.androiddevicepolicy.policy.model

import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

/**
 * DeviceStatus - 서버에 보고할 기기 상태 정보
 */
@Serializable
data class DeviceStatus(
    @SerialName("device_id")
    val deviceId: String,

    @SerialName("timestamp")
    val timestamp: String, // ISO 8601

    @SerialName("device_info")
    val deviceInfo: DeviceInfo,

    @SerialName("battery")
    val battery: BatteryInfo,

    @SerialName("storage")
    val storage: StorageInfo,

    @SerialName("network")
    val network: NetworkInfo,

    @SerialName("policy_status")
    val policyStatus: PolicyStatus,

    @SerialName("installed_apps")
    val installedApps: List<InstalledApp>,
)

@Serializable
data class DeviceInfo(
    @SerialName("manufacturer") val manufacturer: String,
    @SerialName("model") val model: String,
    @SerialName("android_version") val androidVersion: String,
    @SerialName("sdk_version") val sdkVersion: Int,
    @SerialName("security_patch") val securityPatch: String,
    @SerialName("build_id") val buildId: String,
    @SerialName("serial") val serial: String = "", // Device Owner만 접근 가능
)

@Serializable
data class BatteryInfo(
    @SerialName("level") val level: Int,          // 0-100
    @SerialName("is_charging") val isCharging: Boolean,
    @SerialName("temperature") val temperature: Float, // 섭씨
)

@Serializable
data class StorageInfo(
    @SerialName("total_bytes") val totalBytes: Long,
    @SerialName("available_bytes") val availableBytes: Long,
    @SerialName("used_percent") val usedPercent: Float,
)

@Serializable
data class NetworkInfo(
    @SerialName("is_connected") val isConnected: Boolean,
    @SerialName("type") val type: String,           // "wifi", "cellular", "none"
    @SerialName("wifi_ssid") val wifiSsid: String?,
    @SerialName("ip_address") val ipAddress: String?,
)

@Serializable
data class PolicyStatus(
    @SerialName("is_device_owner") val isDeviceOwner: Boolean,
    @SerialName("applied_policy_version") val appliedPolicyVersion: Int,
    @SerialName("applied_policy_hash") val appliedPolicyHash: String,
    @SerialName("last_sync_time") val lastSyncTime: String,
    @SerialName("is_compliant") val isCompliant: Boolean,
)

@Serializable
data class InstalledApp(
    @SerialName("package_name") val packageName: String,
    @SerialName("app_name") val appName: String,
    @SerialName("version_name") val versionName: String,
    @SerialName("version_code") val versionCode: Long,
    @SerialName("is_system_app") val isSystemApp: Boolean,
)
```

---

## 3.2 `PolicyManager.kt` - DevicePolicyManager 래퍼

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/policy/PolicyManager.kt`

```kotlin
package com.placen.androiddevicepolicy.policy

import android.app.admin.DevicePolicyManager
import android.app.admin.SystemUpdatePolicy
import android.content.ComponentName
import android.content.Context
import android.content.pm.PackageManager
import android.net.ProxyInfo
import android.os.Build
import android.os.UserManager
import android.util.Log
import com.placen.androiddevicepolicy.policy.model.*
import com.placen.androiddevicepolicy.receiver.DPCReceiver

/**
 * PolicyManager - DevicePolicyManager API를 래핑하는 정책 관리자
 *
 * DevicePolicyManager의 모든 주요 API를 카테고리별로 그룹화하여
 * 사용하기 쉬운 인터페이스를 제공합니다.
 *
 * 사용법:
 *   val policyManager = PolicyManager(context)
 *   if (policyManager.isDeviceOwner) {
 *       policyManager.applyPolicy(devicePolicy)
 *   }
 */
class PolicyManager(private val context: Context) {

    companion object {
        private const val TAG = "PolicyManager"
    }

    private val dpm: DevicePolicyManager =
        context.getSystemService(Context.DEVICE_POLICY_SERVICE) as DevicePolicyManager

    private val admin: ComponentName =
        DPCReceiver.getComponentName(context)

    // ════════════════════════════════════════════════════════
    //  상태 확인
    // ════════════════════════════════════════════════════════

    /** Device Owner 여부 확인 */
    val isDeviceOwner: Boolean
        get() = dpm.isDeviceOwnerApp(context.packageName)

    /** Device Admin 활성화 여부 */
    val isAdminActive: Boolean
        get() = dpm.isAdminActive(admin)

    // ════════════════════════════════════════════════════════
    //  전체 정책 적용
    // ════════════════════════════════════════════════════════

    /**
     * DevicePolicy 객체의 모든 정책을 한번에 적용합니다.
     *
     * @param policy 적용할 정책 데이터
     * @return 적용 성공 여부
     */
    fun applyPolicy(policy: DevicePolicy): Boolean {
        if (!isDeviceOwner) {
            Log.e(TAG, "Device Owner가 아닙니다. 정책을 적용할 수 없습니다.")
            return false
        }

        var success = true

        try {
            // 비밀번호 정책
            policy.password?.let {
                applyPasswordPolicy(it)
            }

            // 기기 제한 정책
            policy.restrictions?.let {
                applyRestrictionPolicy(it)
            }

            // 키오스크 모드
            policy.kiosk?.let {
                applyKioskPolicy(it)
            }

            // 네트워크 정책
            policy.network?.let {
                applyNetworkPolicy(it)
            }

            // 앱 관리 정책
            policy.apps?.let {
                applyAppManagementPolicy(it)
            }

            // 시스템 업데이트 정책
            policy.systemUpdate?.let {
                applySystemUpdatePolicy(it)
            }

            // 잠금 화면 정책
            policy.keyguard?.let {
                applyKeyguardPolicy(it)
            }

            Log.i(TAG, "모든 정책이 성공적으로 적용되었습니다. (버전: ${policy.version})")
        } catch (e: Exception) {
            Log.e(TAG, "정책 적용 중 오류 발생", e)
            success = false
        }

        return success
    }

    // ════════════════════════════════════════════════════════
    //  비밀번호 정책
    // ════════════════════════════════════════════════════════

    /**
     * 비밀번호 정책을 적용합니다.
     *
     * Android 12(API 31)부터 setPasswordQuality()가 deprecated되었으므로,
     * API 31+에서는 setRequiredPasswordComplexity()를 사용합니다.
     */
    fun applyPasswordPolicy(policy: PasswordPolicy) {
        Log.d(TAG, "비밀번호 정책 적용 중...")

        // ── 비밀번호 복잡도 (API 31+) ──
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            policy.complexity?.let { complexity ->
                val level = when (complexity) {
                    "none" -> DevicePolicyManager.PASSWORD_COMPLEXITY_NONE
                    "low" -> DevicePolicyManager.PASSWORD_COMPLEXITY_LOW
                    "medium" -> DevicePolicyManager.PASSWORD_COMPLEXITY_MEDIUM
                    "high" -> DevicePolicyManager.PASSWORD_COMPLEXITY_HIGH
                    else -> DevicePolicyManager.PASSWORD_COMPLEXITY_NONE
                }
                dpm.setRequiredPasswordComplexity(level)
                Log.d(TAG, "비밀번호 복잡도 설정: $complexity ($level)")
            }
        } else {
            // ── 비밀번호 품질 (API 30 이하) ──
            @Suppress("DEPRECATION")
            policy.quality?.let { quality ->
                val qualityInt = when (quality) {
                    "unspecified" -> DevicePolicyManager.PASSWORD_QUALITY_UNSPECIFIED
                    "biometric_weak" -> DevicePolicyManager.PASSWORD_QUALITY_BIOMETRIC_WEAK
                    "something" -> DevicePolicyManager.PASSWORD_QUALITY_SOMETHING
                    "numeric" -> DevicePolicyManager.PASSWORD_QUALITY_NUMERIC
                    "numeric_complex" -> DevicePolicyManager.PASSWORD_QUALITY_NUMERIC_COMPLEX
                    "alphabetic" -> DevicePolicyManager.PASSWORD_QUALITY_ALPHABETIC
                    "alphanumeric" -> DevicePolicyManager.PASSWORD_QUALITY_ALPHANUMERIC
                    "complex" -> DevicePolicyManager.PASSWORD_QUALITY_COMPLEX
                    else -> DevicePolicyManager.PASSWORD_QUALITY_UNSPECIFIED
                }
                dpm.setPasswordQuality(admin, qualityInt)
                Log.d(TAG, "비밀번호 품질 설정: $quality")
            }
        }

        // ── 비밀번호 최소 길이 ──
        policy.minLength?.let { length ->
            @Suppress("DEPRECATION")
            dpm.setPasswordMinimumLength(admin, length)
            Log.d(TAG, "비밀번호 최소 길이: $length")
        }

        // ── 비밀번호 만료 ──
        policy.expirationDays?.let { days ->
            val millis = days.toLong() * 24 * 60 * 60 * 1000
            dpm.setPasswordExpirationTimeout(admin, millis)
            Log.d(TAG, "비밀번호 만료 기간: ${days}일")
        }

        // ── 비밀번호 히스토리 ──
        policy.historyLength?.let { length ->
            dpm.setPasswordHistoryLength(admin, length)
            Log.d(TAG, "비밀번호 히스토리 길이: $length")
        }

        // ── 최대 실패 횟수 (초과 시 기기 초기화) ──
        policy.maxFailedAttempts?.let { max ->
            dpm.setMaximumFailedPasswordsForWipe(admin, max)
            Log.d(TAG, "최대 비밀번호 실패 횟수: $max")
        }

        // ── 비활성 시 자동 잠금 ──
        policy.maxInactivityLockSeconds?.let { seconds ->
            val millis = seconds.toLong() * 1000
            dpm.setMaximumTimeToLock(admin, millis)
            Log.d(TAG, "비활성 자동 잠금: ${seconds}초")
        }

        // ── 복잡도 세부 설정 (legacy API, API 30 이하) ──
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.S) {
            @Suppress("DEPRECATION")
            policy.minUppercase?.let { dpm.setPasswordMinimumUpperCase(admin, it) }
            @Suppress("DEPRECATION")
            policy.minLowercase?.let { dpm.setPasswordMinimumLowerCase(admin, it) }
            @Suppress("DEPRECATION")
            policy.minNumeric?.let { dpm.setPasswordMinimumNumeric(admin, it) }
            @Suppress("DEPRECATION")
            policy.minSymbols?.let { dpm.setPasswordMinimumSymbols(admin, it) }
        }
    }

    /**
     * 현재 비밀번호가 정책을 충족하는지 확인합니다.
     */
    fun isPasswordCompliant(): Boolean {
        return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            dpm.isActivePasswordSufficient
        } else {
            @Suppress("DEPRECATION")
            dpm.isActivePasswordSufficient
        }
    }

    // ════════════════════════════════════════════════════════
    //  기기 제한 정책 (UserManager Restrictions)
    // ════════════════════════════════════════════════════════

    /**
     * 기기 제한 정책을 적용합니다.
     * true = 제한 추가, false = 제한 해제, null = 변경 없음
     */
    fun applyRestrictionPolicy(policy: RestrictionPolicy) {
        Log.d(TAG, "기기 제한 정책 적용 중...")

        // ── 카메라 ──
        policy.disableCamera?.let { disabled ->
            dpm.setCameraDisabled(admin, disabled)
            Log.d(TAG, "카메라: ${if (disabled) "비활성화" else "활성화"}")
        }

        // ── 화면 캡처 ──
        policy.disableScreenCapture?.let { disabled ->
            dpm.setScreenCaptureDisabled(admin, disabled)
            Log.d(TAG, "화면 캡처: ${if (disabled) "비활성화" else "활성화"}")
        }

        // ── UserManager 제한 매핑 ──
        val restrictionMap = mapOf(
            UserManager.DISALLOW_USB_FILE_TRANSFER to policy.disableUsbFileTransfer,
            UserManager.DISALLOW_DEBUGGING_FEATURES to policy.disableUsbDebugging,
            UserManager.DISALLOW_BLUETOOTH to policy.disableBluetooth,
            UserManager.DISALLOW_BLUETOOTH_SHARING to policy.disableBluetoothSharing,
            UserManager.DISALLOW_OUTGOING_BEAM to policy.disableNfc, // NFC 빔 비활성화
            UserManager.DISALLOW_INSTALL_APPS to policy.disableInstallApps,
            UserManager.DISALLOW_UNINSTALL_APPS to policy.disableUninstallApps,
            UserManager.DISALLOW_INSTALL_UNKNOWN_SOURCES to policy.disableInstallUnknownSources,
            UserManager.DISALLOW_FACTORY_RESET to policy.disableFactoryReset,
            UserManager.DISALLOW_SAFE_BOOT to policy.disableSafeBoot,
            UserManager.DISALLOW_AIRPLANE_MODE to policy.disableAirplaneMode,
            UserManager.DISALLOW_CONFIG_WIFI to policy.disableWifiConfig,
            UserManager.DISALLOW_CONFIG_MOBILE_NETWORKS to policy.disableMobileData,
            UserManager.DISALLOW_CONFIG_TETHERING to policy.disableTethering,
            UserManager.DISALLOW_CONFIG_VPN to policy.disableVpnConfig,
            UserManager.DISALLOW_SMS to policy.disableSms,
            UserManager.DISALLOW_OUTGOING_CALLS to policy.disableOutgoingCalls,
            UserManager.DISALLOW_SET_WALLPAPER to policy.disableSetWallpaper,
            UserManager.DISALLOW_SHARE_LOCATION to policy.disableLocationSharing,
            UserManager.DISALLOW_MODIFY_ACCOUNTS to policy.disableModifyAccounts,
        )

        // 마이크 제한은 별도 API
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            policy.disableMicrophone?.let { disabled ->
                applyUserRestriction(UserManager.DISALLOW_UNMUTE_MICROPHONE, disabled)
            }
        }

        for ((restriction, value) in restrictionMap) {
            value?.let { disabled ->
                applyUserRestriction(restriction, disabled)
            }
        }
    }

    /**
     * UserManager 제한을 추가하거나 해제합니다.
     */
    private fun applyUserRestriction(restriction: String, enabled: Boolean) {
        try {
            if (enabled) {
                dpm.addUserRestriction(admin, restriction)
                Log.d(TAG, "제한 추가: $restriction")
            } else {
                dpm.clearUserRestriction(admin, restriction)
                Log.d(TAG, "제한 해제: $restriction")
            }
        } catch (e: SecurityException) {
            Log.e(TAG, "제한 설정 실패: $restriction", e)
        }
    }

    /**
     * 현재 적용된 모든 UserManager 제한 목록을 반환합니다.
     */
    fun getActiveRestrictions(): Set<String> {
        val userManager = context.getSystemService(Context.USER_SERVICE) as UserManager
        val restrictions = userManager.userRestrictions
        return restrictions.keySet().filter { restrictions.getBoolean(it) }.toSet()
    }

    // ════════════════════════════════════════════════════════
    //  키오스크/Lock Task 모드
    // ════════════════════════════════════════════════════════

    /**
     * 키오스크 모드 정책을 적용합니다.
     *
     * Lock Task 모드는 특정 앱만 실행할 수 있도록 기기를 잠그는 기능입니다.
     * 홈 버튼, 최근 앱 버튼, 알림 바 등을 비활성화할 수 있습니다.
     */
    fun applyKioskPolicy(policy: KioskPolicy) {
        Log.d(TAG, "키오스크 정책 적용 중...")

        if (policy.enabled && policy.allowedPackages.isNotEmpty()) {
            // DPC 앱 자체를 반드시 포함
            val packages = (policy.allowedPackages + context.packageName).distinct()

            // Lock Task 허용 패키지 설정
            dpm.setLockTaskPackages(admin, packages.toTypedArray())
            Log.d(TAG, "Lock Task 허용 패키지: $packages")

            // Lock Task 기능 설정 (API 28+)
            val features = parseLockTaskFeatures(policy.allowedFeatures)
            dpm.setLockTaskFeatures(admin, features)
            Log.d(TAG, "Lock Task 허용 기능: ${policy.allowedFeatures}")
        } else {
            // 키오스크 모드 해제
            dpm.setLockTaskPackages(admin, arrayOf(context.packageName))
            Log.d(TAG, "키오스크 모드 해제")
        }
    }

    /**
     * Lock Task 기능 플래그를 파싱합니다.
     */
    private fun parseLockTaskFeatures(features: List<String>): Int {
        var flags = DevicePolicyManager.LOCK_TASK_FEATURE_NONE

        for (feature in features) {
            flags = flags or when (feature) {
                "system_info" -> DevicePolicyManager.LOCK_TASK_FEATURE_SYSTEM_INFO
                "notifications" -> DevicePolicyManager.LOCK_TASK_FEATURE_NOTIFICATIONS
                "home" -> DevicePolicyManager.LOCK_TASK_FEATURE_HOME
                "overview" -> DevicePolicyManager.LOCK_TASK_FEATURE_OVERVIEW
                "global_actions" -> DevicePolicyManager.LOCK_TASK_FEATURE_GLOBAL_ACTIONS
                "keyguard" -> DevicePolicyManager.LOCK_TASK_FEATURE_KEYGUARD
                else -> 0
            }
        }

        return flags
    }

    /**
     * 특정 패키지가 Lock Task 모드에 허용되어 있는지 확인합니다.
     */
    fun isLockTaskPermitted(packageName: String): Boolean {
        return dpm.isLockTaskPermitted(packageName)
    }

    // ════════════════════════════════════════════════════════
    //  네트워크 정책
    // ════════════════════════════════════════════════════════

    /**
     * 네트워크 정책을 적용합니다.
     */
    fun applyNetworkPolicy(policy: NetworkPolicy) {
        Log.d(TAG, "네트워크 정책 적용 중...")

        // ── 글로벌 프록시 ──
        policy.globalProxy?.let { proxy ->
            val proxyInfo = ProxyInfo.buildDirectProxy(
                proxy.host,
                proxy.port,
                proxy.exclusionList
            )
            dpm.setRecommendedGlobalProxy(admin, proxyInfo)
            Log.d(TAG, "글로벌 프록시 설정: ${proxy.host}:${proxy.port}")
        }

        // ── 네트워크 로깅 ──
        policy.enableNetworkLogging?.let { enabled ->
            dpm.setNetworkLoggingEnabled(admin, enabled)
            Log.d(TAG, "네트워크 로깅: ${if (enabled) "활성화" else "비활성화"}")
        }

        // ── WiFi 설정 ──
        // 참고: WiFi 설정 API는 Android 버전에 따라 다릅니다.
        // API 30+에서는 WifiNetworkSuggestion 사용이 권장됩니다.
        policy.wifiConfigs?.let { configs ->
            Log.d(TAG, "WiFi 설정 ${configs.size}개 적용 예정")
            // WiFi 설정은 WifiManager를 통해 별도 구현 필요
        }
    }

    // ════════════════════════════════════════════════════════
    //  앱 관리 정책
    // ════════════════════════════════════════════════════════

    /**
     * 앱 관리 정책을 적용합니다.
     */
    fun applyAppManagementPolicy(policy: AppManagementPolicy) {
        Log.d(TAG, "앱 관리 정책 적용 중...")

        // ── 앱 숨기기 ──
        policy.hiddenApps?.let { apps ->
            for (pkg in apps) {
                setAppHidden(pkg, true)
            }
        }

        // ── 삭제 차단 ──
        policy.uninstallBlockedApps?.let { apps ->
            for (pkg in apps) {
                setUninstallBlocked(pkg, true)
            }
        }

        // ── 앱 제거 ──
        policy.uninstallApps?.let { apps ->
            for (pkg in apps) {
                uninstallApp(pkg)
            }
        }

        // ── 앱 설치는 AppInstaller에서 처리 (Phase 4) ──
        // policy.installApps?.let { ... }
    }

    /**
     * 앱을 숨깁니다. (런처에서 보이지 않게)
     */
    fun setAppHidden(packageName: String, hidden: Boolean): Boolean {
        return try {
            val result = dpm.setApplicationHidden(admin, packageName, hidden)
            Log.d(TAG, "앱 ${if (hidden) "숨김" else "표시"}: $packageName (결과: $result)")
            result
        } catch (e: Exception) {
            Log.e(TAG, "앱 숨기기 실패: $packageName", e)
            false
        }
    }

    /**
     * 앱 삭제를 차단합니다.
     */
    fun setUninstallBlocked(packageName: String, blocked: Boolean) {
        try {
            dpm.setUninstallBlocked(admin, packageName, blocked)
            Log.d(TAG, "앱 삭제 ${if (blocked) "차단" else "허용"}: $packageName")
        } catch (e: Exception) {
            Log.e(TAG, "앱 삭제 차단 설정 실패: $packageName", e)
        }
    }

    /**
     * 앱을 사일런트 제거합니다. (Device Owner 권한)
     */
    private fun uninstallApp(packageName: String) {
        try {
            val intent = Intent(context, context.javaClass).apply {
                action = "com.placen.androiddevicepolicy.UNINSTALL_RESULT"
                putExtra("package_name", packageName)
            }
            val pendingIntent = PendingIntent.getBroadcast(
                context, packageName.hashCode(), intent,
                PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
            )
            val installer = context.packageManager.packageInstaller
            installer.uninstall(packageName, pendingIntent.intentSender)
            Log.d(TAG, "앱 제거 요청: $packageName")
        } catch (e: Exception) {
            Log.e(TAG, "앱 제거 실패: $packageName", e)
        }
    }

    /**
     * 앱이 숨겨져 있는지 확인합니다.
     */
    fun isAppHidden(packageName: String): Boolean {
        return dpm.isApplicationHidden(admin, packageName)
    }

    /**
     * 앱의 삭제가 차단되어 있는지 확인합니다.
     */
    fun isUninstallBlocked(packageName: String): Boolean {
        return dpm.isUninstallBlocked(admin, packageName)
    }

    // ════════════════════════════════════════════════════════
    //  시스템 업데이트 정책
    // ════════════════════════════════════════════════════════

    /**
     * 시스템 업데이트 정책을 적용합니다.
     */
    fun applySystemUpdatePolicy(policy: SystemUpdatePolicyData) {
        Log.d(TAG, "시스템 업데이트 정책 적용: ${policy.mode}")

        val updatePolicy = when (policy.mode) {
            "automatic" -> SystemUpdatePolicy.createAutomaticInstallPolicy()
            "windowed" -> {
                val start = policy.windowStart ?: 0
                val end = policy.windowEnd ?: 360 // 기본 6시간 윈도우
                SystemUpdatePolicy.createWindowedInstallPolicy(start, end)
            }
            "postpone" -> SystemUpdatePolicy.createPostponeInstallPolicy()
            else -> SystemUpdatePolicy.createAutomaticInstallPolicy()
        }

        dpm.setSystemUpdatePolicy(admin, updatePolicy)
    }

    // ════════════════════════════════════════════════════════
    //  잠금 화면 정책
    // ════════════════════════════════════════════════════════

    /**
     * 잠금 화면(키가드) 기능을 설정합니다.
     */
    fun applyKeyguardPolicy(policy: KeyguardPolicy) {
        Log.d(TAG, "잠금 화면 정책 적용 중...")

        policy.disabledFeatures?.let { features ->
            var flags = DevicePolicyManager.KEYGUARD_DISABLE_FEATURES_NONE

            for (feature in features) {
                flags = flags or when (feature) {
                    "trust_agents" -> DevicePolicyManager.KEYGUARD_DISABLE_TRUST_AGENTS
                    "fingerprint" -> DevicePolicyManager.KEYGUARD_DISABLE_FINGERPRINT
                    "face" -> DevicePolicyManager.KEYGUARD_DISABLE_FACE
                    "iris" -> DevicePolicyManager.KEYGUARD_DISABLE_IRIS
                    "unredacted_notifications" -> DevicePolicyManager.KEYGUARD_DISABLE_UNREDACTED_NOTIFICATIONS
                    "remote_input" -> DevicePolicyManager.KEYGUARD_DISABLE_REMOTE_INPUT
                    "all_features" -> DevicePolicyManager.KEYGUARD_DISABLE_FEATURES_ALL
                    else -> 0
                }
            }

            dpm.setKeyguardDisabledFeatures(admin, flags)
            Log.d(TAG, "잠금 화면 비활성화 기능: $features (flags: $flags)")
        }
    }

    // ════════════════════════════════════════════════════════
    //  기기 명령
    // ════════════════════════════════════════════════════════

    /**
     * 기기를 즉시 잠급니다.
     */
    fun lockDevice() {
        dpm.lockNow()
        Log.i(TAG, "기기 잠금 실행")
    }

    /**
     * 기기를 공장 초기화합니다.
     *
     * @param flags 초기화 옵션
     *   - 0: 기본 초기화
     *   - WIPE_EXTERNAL_STORAGE: 외부 저장소도 초기화
     *   - WIPE_RESET_PROTECTION_DATA: FRP(Factory Reset Protection) 데이터 초기화
     *   - WIPE_EUICC: eSIM 프로파일 초기화 (API 28+)
     *   - WIPE_SILENTLY: 사용자에게 알리지 않고 초기화 (API 29+)
     */
    fun wipeDevice(flags: Int = 0) {
        Log.w(TAG, "기기 공장 초기화 실행! (flags: $flags)")
        dpm.wipeData(flags)
    }

    /**
     * 기기를 재부팅합니다. (Device Owner 전용)
     */
    fun rebootDevice() {
        try {
            dpm.reboot(admin)
            Log.i(TAG, "기기 재부팅 실행")
        } catch (e: SecurityException) {
            Log.e(TAG, "재부팅 실패: Device Owner 권한 필요", e)
        }
    }

    // ════════════════════════════════════════════════════════
    //  보안 로깅
    // ════════════════════════════════════════════════════════

    /**
     * 보안 로깅을 활성화/비활성화합니다.
     */
    fun setSecurityLoggingEnabled(enabled: Boolean) {
        dpm.setSecurityLoggingEnabled(admin, enabled)
        Log.d(TAG, "보안 로깅: ${if (enabled) "활성화" else "비활성화"}")
    }

    // ════════════════════════════════════════════════════════
    //  Device Owner 해제
    // ════════════════════════════════════════════════════════

    /**
     * Device Owner를 해제합니다.
     * 이 작업은 되돌릴 수 없으며, 기기를 공장 초기화해야만 다시 설정할 수 있습니다.
     */
    fun clearDeviceOwner() {
        if (isDeviceOwner) {
            // 먼저 모든 제한 해제
            clearAllRestrictions()

            dpm.clearDeviceOwnerApp(context.packageName)
            Log.w(TAG, "Device Owner가 해제되었습니다.")
        }
    }

    /**
     * 모든 UserManager 제한을 해제합니다.
     */
    private fun clearAllRestrictions() {
        val allRestrictions = listOf(
            UserManager.DISALLOW_USB_FILE_TRANSFER,
            UserManager.DISALLOW_DEBUGGING_FEATURES,
            UserManager.DISALLOW_BLUETOOTH,
            UserManager.DISALLOW_BLUETOOTH_SHARING,
            UserManager.DISALLOW_INSTALL_APPS,
            UserManager.DISALLOW_UNINSTALL_APPS,
            UserManager.DISALLOW_INSTALL_UNKNOWN_SOURCES,
            UserManager.DISALLOW_FACTORY_RESET,
            UserManager.DISALLOW_SAFE_BOOT,
            UserManager.DISALLOW_AIRPLANE_MODE,
            UserManager.DISALLOW_CONFIG_WIFI,
            UserManager.DISALLOW_CONFIG_MOBILE_NETWORKS,
            UserManager.DISALLOW_CONFIG_TETHERING,
            UserManager.DISALLOW_CONFIG_VPN,
            UserManager.DISALLOW_SMS,
            UserManager.DISALLOW_OUTGOING_CALLS,
            UserManager.DISALLOW_SET_WALLPAPER,
            UserManager.DISALLOW_SHARE_LOCATION,
            UserManager.DISALLOW_MODIFY_ACCOUNTS,
        )

        for (restriction in allRestrictions) {
            try {
                dpm.clearUserRestriction(admin, restriction)
            } catch (e: Exception) {
                // 일부 제한은 설정되지 않았을 수 있음
            }
        }
    }

    // ════════════════════════════════════════════════════════
    //  기기 정보 수집
    // ════════════════════════════════════════════════════════

    /**
     * 설치된 앱 목록을 반환합니다.
     */
    fun getInstalledApps(): List<InstalledApp> {
        val pm = context.packageManager
        val packages = pm.getInstalledPackages(PackageManager.GET_META_DATA)

        return packages.map { info ->
            InstalledApp(
                packageName = info.packageName,
                appName = info.applicationInfo?.loadLabel(pm)?.toString() ?: info.packageName,
                versionName = info.versionName ?: "unknown",
                versionCode = info.longVersionCode,
                isSystemApp = (info.applicationInfo?.flags?.and(
                    android.content.pm.ApplicationInfo.FLAG_SYSTEM
                ) ?: 0) != 0,
            )
        }
    }
}
```

---

## 3.3 `PolicyRepository.kt` - DataStore 기반 정책 캐시

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/policy/PolicyRepository.kt`

```kotlin
package com.placen.androiddevicepolicy.policy

import android.content.Context
import android.util.Log
import androidx.datastore.core.DataStore
import androidx.datastore.preferences.core.*
import androidx.datastore.preferences.preferencesDataStore
import com.placen.androiddevicepolicy.policy.model.DevicePolicy
import com.placen.androiddevicepolicy.util.Constants
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.map
import kotlinx.serialization.encodeToString
import kotlinx.serialization.json.Json

// Context에 DataStore 확장 프로퍼티 정의
private val Context.dataStore: DataStore<Preferences> by preferencesDataStore(
    name = Constants.DATASTORE_NAME
)

/**
 * PolicyRepository - 정책 데이터 로컬 저장소
 *
 * DataStore를 사용하여 서버에서 받은 정책을 로컬에 캐시합니다.
 * 네트워크가 불안정하거나 서버에 접속할 수 없을 때 마지막 적용된 정책을 유지합니다.
 */
class PolicyRepository(private val context: Context) {

    companion object {
        private const val TAG = "PolicyRepository"

        // DataStore 키
        private val KEY_POLICY_JSON = stringPreferencesKey("policy_json")
        private val KEY_POLICY_HASH = stringPreferencesKey("policy_hash")
        private val KEY_POLICY_VERSION = intPreferencesKey("policy_version")
        private val KEY_LAST_SYNC_TIME = longPreferencesKey("last_sync_time")
        private val KEY_DEVICE_ID = stringPreferencesKey("device_id")
        private val KEY_API_KEY = stringPreferencesKey("api_key")
        private val KEY_IS_PROVISIONED = booleanPreferencesKey("is_provisioned")
        private val KEY_SERVER_REGISTERED = booleanPreferencesKey("server_registered")
        private val KEY_FCM_TOKEN = stringPreferencesKey("fcm_token")
    }

    private val json = Json {
        ignoreUnknownKeys = true
        encodeDefaults = true
        prettyPrint = false
    }

    // ════════════════════════════════════════════════════════
    //  정책 저장/조회
    // ════════════════════════════════════════════════════════

    /**
     * 정책을 DataStore에 저장합니다.
     */
    suspend fun savePolicy(policy: DevicePolicy) {
        try {
            val policyJson = json.encodeToString(policy)
            context.dataStore.edit { prefs ->
                prefs[KEY_POLICY_JSON] = policyJson
                prefs[KEY_POLICY_HASH] = policy.hash
                prefs[KEY_POLICY_VERSION] = policy.version
                prefs[KEY_LAST_SYNC_TIME] = System.currentTimeMillis()
            }
            Log.d(TAG, "정책 저장 완료. 버전: ${policy.version}, 해시: ${policy.hash}")
        } catch (e: Exception) {
            Log.e(TAG, "정책 저장 실패", e)
        }
    }

    /**
     * 저장된 정책을 Flow로 조회합니다.
     */
    fun getPolicyFlow(): Flow<DevicePolicy?> {
        return context.dataStore.data.map { prefs ->
            prefs[KEY_POLICY_JSON]?.let { policyJson ->
                try {
                    json.decodeFromString<DevicePolicy>(policyJson)
                } catch (e: Exception) {
                    Log.e(TAG, "정책 파싱 실패", e)
                    null
                }
            }
        }
    }

    /**
     * 저장된 정책을 즉시 조회합니다 (suspend).
     */
    suspend fun getPolicy(): DevicePolicy? {
        return getPolicyFlow().first()
    }

    /**
     * 마지막 정책 해시를 조회합니다.
     * 서버 정책과 비교하여 변경 여부를 빠르게 판단합니다.
     */
    suspend fun getLastPolicyHash(): String {
        return context.dataStore.data.first()[KEY_POLICY_HASH] ?: ""
    }

    /**
     * 마지막 정책 버전을 조회합니다.
     */
    suspend fun getLastPolicyVersion(): Int {
        return context.dataStore.data.first()[KEY_POLICY_VERSION] ?: 0
    }

    /**
     * 마지막 동기화 시간을 조회합니다.
     */
    suspend fun getLastSyncTime(): Long {
        return context.dataStore.data.first()[KEY_LAST_SYNC_TIME] ?: 0L
    }

    /**
     * 정책이 변경되었는지 확인합니다.
     */
    suspend fun isPolicyChanged(newHash: String): Boolean {
        val currentHash = getLastPolicyHash()
        return currentHash != newHash
    }

    // ════════════════════════════════════════════════════════
    //  기기 정보 저장/조회
    // ════════════════════════════════════════════════════════

    suspend fun saveDeviceId(deviceId: String) {
        context.dataStore.edit { prefs ->
            prefs[KEY_DEVICE_ID] = deviceId
        }
    }

    suspend fun getDeviceId(): String? {
        return context.dataStore.data.first()[KEY_DEVICE_ID]
    }

    suspend fun saveApiKey(apiKey: String) {
        context.dataStore.edit { prefs ->
            prefs[KEY_API_KEY] = apiKey
        }
    }

    suspend fun getApiKey(): String? {
        return context.dataStore.data.first()[KEY_API_KEY]
    }

    suspend fun setProvisioned(provisioned: Boolean) {
        context.dataStore.edit { prefs ->
            prefs[KEY_IS_PROVISIONED] = provisioned
        }
    }

    suspend fun isProvisioned(): Boolean {
        return context.dataStore.data.first()[KEY_IS_PROVISIONED] ?: false
    }

    suspend fun setServerRegistered(registered: Boolean) {
        context.dataStore.edit { prefs ->
            prefs[KEY_SERVER_REGISTERED] = registered
        }
    }

    suspend fun isServerRegistered(): Boolean {
        return context.dataStore.data.first()[KEY_SERVER_REGISTERED] ?: false
    }

    suspend fun saveFcmToken(token: String) {
        context.dataStore.edit { prefs ->
            prefs[KEY_FCM_TOKEN] = token
        }
    }

    suspend fun getFcmToken(): String? {
        return context.dataStore.data.first()[KEY_FCM_TOKEN]
    }

    // ════════════════════════════════════════════════════════
    //  데이터 초기화
    // ════════════════════════════════════════════════════════

    /**
     * 모든 로컬 데이터를 초기화합니다.
     */
    suspend fun clearAll() {
        context.dataStore.edit { prefs ->
            prefs.clear()
        }
        Log.i(TAG, "모든 로컬 데이터가 초기화되었습니다.")
    }
}
```

---

## 3.4 `PolicySyncWorker.kt` - 완전 구현

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/worker/PolicySyncWorker.kt`

Phase 2에서 만든 스텁을 완전히 구현합니다.

> **참고:** 이 Worker에서 사용하는 `ApiClient`와 `ApiService`는 Phase 6 (관리 서버)의 네트워크 계층 구현에 포함됩니다. 서버 없이 로컬 전용으로 운영할 경우, 서버 통신 부분을 제거하고 `PolicyRepository`에서 직접 정책을 로드하도록 변경하세요.

```kotlin
package com.placen.androiddevicepolicy.worker

import android.content.Context
import android.util.Log
import androidx.work.*
import com.placen.androiddevicepolicy.network.ApiClient
import com.placen.androiddevicepolicy.policy.PolicyManager
import com.placen.androiddevicepolicy.policy.PolicyRepository
import com.placen.androiddevicepolicy.util.Constants
import com.placen.androiddevicepolicy.util.DeviceIdUtil
import java.util.concurrent.TimeUnit

/**
 * PolicySyncWorker - 정책 동기화 Worker (완전 구현)
 *
 * 동작 흐름:
 * 1. 서버에서 최신 정책 조회
 * 2. 로컬 캐시된 정책과 해시 비교
 * 3. 변경된 경우에만 정책 적용
 * 4. 적용 결과를 로컬에 저장
 * 5. 기기 상태를 서버에 보고
 */
class PolicySyncWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    companion object {
        private const val TAG = "PolicySyncWorker"
        private const val MAX_RETRY = 3

        /**
         * 주기적 정책 동기화를 스케줄링합니다.
         */
        fun schedule(context: Context) {
            val constraints = Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build()

            val request = PeriodicWorkRequestBuilder<PolicySyncWorker>(
                Constants.POLICY_SYNC_INTERVAL_MINUTES, TimeUnit.MINUTES
            )
                .setConstraints(constraints)
                .setBackoffCriteria(
                    BackoffPolicy.EXPONENTIAL,
                    WorkRequest.MIN_BACKOFF_MILLIS,
                    TimeUnit.MILLISECONDS
                )
                .addTag(Constants.WORK_POLICY_SYNC)
                .build()

            WorkManager.getInstance(context)
                .enqueueUniquePeriodicWork(
                    Constants.WORK_POLICY_SYNC,
                    ExistingPeriodicWorkPolicy.KEEP,
                    request
                )

            Log.i(TAG, "정책 동기화 스케줄링 완료 (${Constants.POLICY_SYNC_INTERVAL_MINUTES}분 간격)")
        }

        /**
         * 즉시 동기화를 실행합니다.
         */
        fun runNow(context: Context) {
            val request = OneTimeWorkRequestBuilder<PolicySyncWorker>()
                .addTag(Constants.WORK_POLICY_SYNC + "_immediate")
                .build()

            WorkManager.getInstance(context).enqueue(request)
            Log.i(TAG, "즉시 정책 동기화 요청됨")
        }

        /**
         * 정책 동기화를 취소합니다.
         */
        fun cancel(context: Context) {
            WorkManager.getInstance(context)
                .cancelUniqueWork(Constants.WORK_POLICY_SYNC)
            Log.i(TAG, "정책 동기화 취소됨")
        }
    }

    private val policyManager = PolicyManager(applicationContext)
    private val repository = PolicyRepository(applicationContext)

    override suspend fun doWork(): Result {
        val deviceId = DeviceIdUtil.getDeviceId(applicationContext)
        Log.i(TAG, "정책 동기화 시작 (기기 ID: $deviceId, 시도: ${runAttemptCount + 1})")

        // Device Owner 확인
        if (!policyManager.isDeviceOwner) {
            Log.w(TAG, "Device Owner가 아닙니다. 동기화를 건너뜁니다.")
            return Result.success()
        }

        return try {
            // Step 1: 서버에서 최신 정책 조회
            val apiService = ApiClient.getApiService(applicationContext)
            val policyResponse = apiService.getDevicePolicy(deviceId)

            if (!policyResponse.isSuccessful || policyResponse.body() == null) {
                Log.w(TAG, "서버 응답 실패: ${policyResponse.code()}")
                return retryOrFail()
            }

            val serverPolicy = policyResponse.body()!!

            // Step 2: 정책 변경 여부 확인
            if (!repository.isPolicyChanged(serverPolicy.hash)) {
                Log.d(TAG, "정책 변경 없음. 동기화 완료.")
                return Result.success()
            }

            // Step 3: 변경된 정책 적용
            Log.i(TAG, "정책 변경 감지. 새 버전: ${serverPolicy.version}")
            val applyResult = policyManager.applyPolicy(serverPolicy)

            if (applyResult) {
                // Step 4: 적용 성공 → 로컬 캐시 업데이트
                repository.savePolicy(serverPolicy)
                Log.i(TAG, "정책 동기화 성공. 버전: ${serverPolicy.version}")
            } else {
                Log.e(TAG, "정책 적용 실패")
            }

            // Step 5: 기기 상태 보고 (실패해도 동기화는 성공으로 처리)
            try {
                reportDeviceStatus(deviceId, apiService)
            } catch (e: Exception) {
                Log.w(TAG, "기기 상태 보고 실패 (무시)", e)
            }

            Result.success()

        } catch (e: Exception) {
            Log.e(TAG, "정책 동기화 실패", e)
            retryOrFail()
        }
    }

    /**
     * 기기 상태를 서버에 보고합니다.
     */
    private suspend fun reportDeviceStatus(
        deviceId: String,
        apiService: com.placen.androiddevicepolicy.network.ApiService
    ) {
        val status = collectDeviceStatus(deviceId)
        apiService.reportDeviceStatus(deviceId, status)
        Log.d(TAG, "기기 상태 보고 완료")
    }

    /**
     * 현재 기기 상태를 수집합니다.
     */
    private suspend fun collectDeviceStatus(deviceId: String): com.placen.androiddevicepolicy.policy.model.DeviceStatus {
        val context = applicationContext

        return com.placen.androiddevicepolicy.policy.model.DeviceStatus(
            deviceId = deviceId,
            timestamp = java.time.Instant.now().toString(),
            deviceInfo = com.placen.androiddevicepolicy.policy.model.DeviceInfo(
                manufacturer = android.os.Build.MANUFACTURER,
                model = android.os.Build.MODEL,
                androidVersion = android.os.Build.VERSION.RELEASE,
                sdkVersion = android.os.Build.VERSION.SDK_INT,
                securityPatch = android.os.Build.VERSION.SECURITY_PATCH,
                buildId = android.os.Build.ID,
            ),
            battery = collectBatteryInfo(context),
            storage = collectStorageInfo(),
            network = collectNetworkInfo(context),
            policyStatus = com.placen.androiddevicepolicy.policy.model.PolicyStatus(
                isDeviceOwner = policyManager.isDeviceOwner,
                appliedPolicyVersion = repository.getLastPolicyVersion(),
                appliedPolicyHash = repository.getLastPolicyHash(),
                lastSyncTime = java.time.Instant.now().toString(),
                isCompliant = policyManager.isPasswordCompliant(),
            ),
            installedApps = policyManager.getInstalledApps(),
        )
    }

    private fun collectBatteryInfo(context: Context): com.placen.androiddevicepolicy.policy.model.BatteryInfo {
        val batteryManager = context.getSystemService(Context.BATTERY_SERVICE)
            as android.os.BatteryManager
        return com.placen.androiddevicepolicy.policy.model.BatteryInfo(
            level = batteryManager.getIntProperty(android.os.BatteryManager.BATTERY_PROPERTY_CAPACITY),
            isCharging = batteryManager.isCharging,
            temperature = 0f, // BatteryManager에서 직접 온도를 가져올 수 없음
        )
    }

    private fun collectStorageInfo(): com.placen.androiddevicepolicy.policy.model.StorageInfo {
        val stat = android.os.StatFs(android.os.Environment.getDataDirectory().path)
        val totalBytes = stat.totalBytes
        val availableBytes = stat.availableBytes
        val usedPercent = ((totalBytes - availableBytes).toFloat() / totalBytes) * 100

        return com.placen.androiddevicepolicy.policy.model.StorageInfo(
            totalBytes = totalBytes,
            availableBytes = availableBytes,
            usedPercent = usedPercent,
        )
    }

    private fun collectNetworkInfo(context: Context): com.placen.androiddevicepolicy.policy.model.NetworkInfo {
        val cm = context.getSystemService(Context.CONNECTIVITY_SERVICE)
            as android.net.ConnectivityManager
        val network = cm.activeNetwork
        val capabilities = network?.let { cm.getNetworkCapabilities(it) }

        val isConnected = capabilities != null
        val type = when {
            capabilities?.hasTransport(android.net.NetworkCapabilities.TRANSPORT_WIFI) == true -> "wifi"
            capabilities?.hasTransport(android.net.NetworkCapabilities.TRANSPORT_CELLULAR) == true -> "cellular"
            else -> "none"
        }

        return com.placen.androiddevicepolicy.policy.model.NetworkInfo(
            isConnected = isConnected,
            type = type,
            wifiSsid = null, // 위치 권한 필요
            ipAddress = null,
        )
    }

    /**
     * 재시도 또는 실패 처리
     */
    private fun retryOrFail(): Result {
        return if (runAttemptCount < MAX_RETRY) {
            Log.d(TAG, "재시도 예약 (${runAttemptCount + 1}/$MAX_RETRY)")
            Result.retry()
        } else {
            Log.e(TAG, "최대 재시도 횟수 초과. 동기화 실패.")
            Result.failure()
        }
    }
}
```

---

## 3.5 Android 12+ Deprecated API 마이그레이션 가이드

### 비밀번호 관련 API

| Deprecated API (API 30 이하) | 대체 API (API 31+) | 비고 |
|---|---|---|
| `setPasswordQuality()` | `setRequiredPasswordComplexity()` | 복잡도를 4단계로 단순화 |
| `setPasswordMinimumLength()` | `setRequiredPasswordComplexity()` | complexity가 length를 포함 |
| `setPasswordMinimumUpperCase()` | 해당 없음 | 세부 설정 불가 |
| `setPasswordMinimumLowerCase()` | 해당 없음 | 세부 설정 불가 |
| `setPasswordMinimumNumeric()` | 해당 없음 | 세부 설정 불가 |
| `setPasswordMinimumSymbols()` | 해당 없음 | 세부 설정 불가 |
| `resetPassword()` | `resetPasswordWithToken()` | API 26+에서 이미 deprecated |

### 복잡도 매핑

```
PASSWORD_COMPLEXITY_NONE   (0x0)
  → 비밀번호 없어도 됨

PASSWORD_COMPLEXITY_LOW    (0x10000)
  → 패턴 또는 PIN (4자리 이상)
  → 이전: PASSWORD_QUALITY_SOMETHING, NUMERIC, BIOMETRIC_WEAK

PASSWORD_COMPLEXITY_MEDIUM (0x30000)
  → PIN 4자리 이상 (반복/연속 불가) 또는 영숫자 4자리+
  → 이전: PASSWORD_QUALITY_NUMERIC_COMPLEX, ALPHABETIC

PASSWORD_COMPLEXITY_HIGH   (0x50000)
  → PIN 8자리 이상 또는 영숫자 6자리+
  → 이전: PASSWORD_QUALITY_ALPHANUMERIC, COMPLEX
```

### 코드에서의 분기 처리

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
    // Android 12+ : 새 API 사용
    dpm.setRequiredPasswordComplexity(DevicePolicyManager.PASSWORD_COMPLEXITY_HIGH)
} else {
    // Android 11 이하: 레거시 API 사용
    @Suppress("DEPRECATION")
    dpm.setPasswordQuality(admin, DevicePolicyManager.PASSWORD_QUALITY_ALPHANUMERIC)
    @Suppress("DEPRECATION")
    dpm.setPasswordMinimumLength(admin, 8)
}
```

---

## 완료 체크리스트

- [ ] `DevicePolicy.kt` 데이터 모델 생성 (모든 하위 모델 포함)
- [ ] `DeviceStatus.kt` 기기 상태 모델 생성
- [ ] `PolicyManager.kt` 전체 구현
  - [ ] 비밀번호 정책 (API 31+ 분기 포함)
  - [ ] 기기 제한 정책 (UserManager 매핑)
  - [ ] 키오스크/Lock Task 모드
  - [ ] 네트워크 정책
  - [ ] 앱 관리 정책
  - [ ] 시스템 업데이트 정책
  - [ ] 잠금 화면 정책
  - [ ] 기기 명령 (잠금, 초기화, 재부팅)
- [ ] `PolicyRepository.kt` DataStore 기반 캐시 구현
- [ ] `PolicySyncWorker.kt` 완전 구현
  - [ ] 서버 정책 조회
  - [ ] 해시 기반 변경 감지
  - [ ] 변경 시에만 적용
  - [ ] 기기 상태 보고
  - [ ] 재시도 로직
- [ ] `@Suppress("DEPRECATION")` 처리로 경고 해결
- [ ] 단위 테스트: `PolicyManager` 각 메서드
- [ ] 에뮬레이터에서 Device Owner 설정 후 정책 적용 테스트
- [ ] `adb shell dumpsys device_policy`로 정책 반영 확인
- [ ] Git 커밋: "Phase 3: 정책 관리 시스템 구현"

---

> **이전:** [Phase 2: DeviceAdminReceiver 구현](./phase-2-device-admin-receiver.md)
> **다음:** [Phase 4: 사일런트 앱 설치](./phase-4-app-installer.md)
