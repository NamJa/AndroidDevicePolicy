# Phase 2: DeviceAdminReceiver 구현

## 목표

DeviceAdminReceiver를 구현하여 기기의 Device Owner로 등록되고, 프로비저닝 완료 후 초기 정책을 적용하는 기반을 마련합니다.

---

## 2.1 `device_admin.xml` 리소스 파일

**경로:** `app/src/main/res/xml/device_admin.xml`

이 파일은 DPC 앱이 요청하는 Device Admin 정책들을 선언합니다. Device Owner로 등록되면 이 선언과 관계없이 모든 DevicePolicyManager API를 사용할 수 있지만, 시스템이 이 파일을 참조하므로 반드시 필요합니다.

```xml
<?xml version="1.0" encoding="utf-8"?>
<!--
    Device Admin 정책 선언 파일
    
    이 파일은 DeviceAdminReceiver가 사용할 수 있는 정책들을 선언합니다.
    Device Owner 모드에서는 이 선언과 관계없이 모든 DPM API를 사용할 수 있지만,
    시스템이 이 파일의 존재를 요구합니다.
    
    각 정책의 의미:
    - limit-password       : 비밀번호 규칙 설정 (최소 길이, 복잡도 등)
    - watch-login          : 로그인 시도 모니터링 (실패 횟수 추적)
    - reset-password       : 비밀번호 강제 재설정 (API 26+ deprecated, resetPasswordWithToken 사용)
    - force-lock           : 기기 강제 잠금 (lockNow())
    - wipe-data            : 기기 공장 초기화 (wipeData())
    - expire-password      : 비밀번호 만료 기간 설정
    - encrypted-storage    : 저장소 암호화 요구 (API 31+ deprecated, 기본 암호화)
    - disable-camera       : 카메라 비활성화
    - disable-keyguard-features : 잠금화면 기능 비활성화 (지문, 패턴 등)
-->
<device-admin xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-policies>
        <limit-password />
        <watch-login />
        <reset-password />
        <force-lock />
        <wipe-data />
        <expire-password />
        <encrypted-storage />
        <disable-camera />
        <disable-keyguard-features />
    </uses-policies>
</device-admin>
```

---

## 2.2 `AndroidManifest.xml` 전체

**경로:** `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <!-- ════════════════════════════════════════════════ -->
    <!--                    권한 선언                      -->
    <!-- ════════════════════════════════════════════════ -->

    <!-- 네트워크 통신 (서버 API, APK 다운로드) -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />

    <!-- APK 설치 (Device Owner 모드에서는 사일런트 설치 가능) -->
    <uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
    <uses-permission android:name="android.permission.REQUEST_DELETE_PACKAGES" />

    <!-- 포그라운드 서비스 (APK 다운로드) -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />

    <!-- 부팅 완료 수신 (정책 동기화 재시작) -->
    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

    <!-- 기기 상태 조회 -->
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />

    <!-- 저장소 (APK 임시 저장) -->
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
        android:maxSdkVersion="29" />

    <!-- 알림 (Android 13+) -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <!-- 정확한 알람 (정책 스케줄링) -->
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />

    <!-- ════════════════════════════════════════════════ -->
    <!--                  Application                     -->
    <!-- ════════════════════════════════════════════════ -->

    <application
        android:name=".DPCApplication"
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.AndroidDevicePolicy"
        android:testOnly="false"
        tools:targetApi="36">

        <!-- ════════════════════════════════════════════ -->
        <!--           DeviceAdminReceiver                -->
        <!-- ════════════════════════════════════════════ -->

        <!--
            핵심 컴포넌트: DeviceAdminReceiver
            - BIND_DEVICE_ADMIN 권한으로 시스템만 바인딩 가능
            - device_admin.xml에서 사용할 정책 선언
            - DEVICE_ADMIN_ENABLED: Device Admin 활성화 시 호출
            - PROFILE_PROVISIONING_COMPLETE: QR 프로비저닝 완료 시 호출
        -->
        <receiver
            android:name=".receiver.DPCReceiver"
            android:permission="android.permission.BIND_DEVICE_ADMIN"
            android:exported="true">
            <meta-data
                android:name="android.app.device_admin"
                android:resource="@xml/device_admin" />
            <intent-filter>
                <action android:name="android.app.action.DEVICE_ADMIN_ENABLED" />
                <action android:name="android.app.action.DEVICE_ADMIN_DISABLED" />
                <action android:name="android.app.action.PROFILE_PROVISIONING_COMPLETE" />
                <action android:name="android.app.action.ACTION_MANAGED_PROFILE_PROVISIONED" />
            </intent-filter>
        </receiver>

        <!-- ════════════════════════════════════════════ -->
        <!--              부팅 완료 수신기                  -->
        <!-- ════════════════════════════════════════════ -->

        <!--
            부팅 완료 시 WorkManager 작업을 재등록합니다.
            Device Owner 앱은 직접 부팅 모드(Direct Boot)에서도
            동작할 수 있도록 LOCKED_BOOT_COMPLETED도 수신합니다.
        -->
        <receiver
            android:name=".receiver.BootReceiver"
            android:exported="true"
            android:directBootAware="true">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED" />
                <action android:name="android.intent.action.LOCKED_BOOT_COMPLETED" />
            </intent-filter>
        </receiver>

        <!-- ════════════════════════════════════════════ -->
        <!--           APK 설치 결과 수신기                 -->
        <!-- ════════════════════════════════════════════ -->

        <receiver
            android:name=".receiver.InstallResultReceiver"
            android:exported="false" />

        <!-- ════════════════════════════════════════════ -->
        <!--                 액티비티                      -->
        <!-- ════════════════════════════════════════════ -->

        <!-- 메인 액티비티 (런처) -->
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:theme="@style/Theme.AndroidDevicePolicy">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!--
            프로비저닝 완료 후 설정 액티비티
            onProfileProvisioningComplete에서 이 액티비티를 시작합니다.
            사용자에게 초기 설정 화면을 보여줍니다.
        -->
        <activity
            android:name=".ui.screen.SetupActivity"
            android:exported="false"
            android:theme="@style/Theme.AndroidDevicePolicy"
            android:launchMode="singleTask" />

        <!-- ════════════════════════════════════════════ -->
        <!--                  서비스                       -->
        <!-- ════════════════════════════════════════════ -->

        <!--
            FCM 메시지 수신 서비스
            서버에서 보낸 정책 변경, 원격 명령을 실시간으로 수신합니다.
            Firebase를 사용하지 않을 경우 이 서비스를 제거합니다.
        -->
        <!--
        <service
            android:name=".service.PolicyFCMService"
            android:exported="false">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT" />
            </intent-filter>
        </service>
        -->

        <!--
            APK 다운로드 포그라운드 서비스
            대용량 APK 다운로드 시 백그라운드 제한을 우회합니다.
        -->
        <service
            android:name=".service.AppInstallService"
            android:exported="false"
            android:foregroundServiceType="dataSync" />

    </application>

</manifest>
```

---

## 2.3 `DPCReceiver.kt` 전체 구현

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/receiver/DPCReceiver.kt`

```kotlin
package com.placen.androiddevicepolicy.receiver

import android.app.admin.DeviceAdminReceiver
import android.app.admin.DevicePolicyManager
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import android.os.UserHandle
import android.os.UserManager
import android.util.Log
import android.widget.Toast
import com.placen.androiddevicepolicy.ui.screen.SetupActivity
import com.placen.androiddevicepolicy.worker.PolicySyncWorker

/**
 * DPCReceiver - Device Policy Controller의 핵심 컴포넌트
 *
 * DeviceAdminReceiver를 상속하여 Device Owner 이벤트를 처리합니다.
 *
 * 주요 콜백:
 * - onEnabled: Device Admin이 활성화될 때
 * - onDisabled: Device Admin이 비활성화될 때
 * - onProfileProvisioningComplete: QR 프로비저닝 완료 시 (가장 중요)
 * - onPasswordChanged: 비밀번호 변경 시
 * - onPasswordFailed: 비밀번호 입력 실패 시
 * - onPasswordSucceeded: 비밀번호 입력 성공 시
 * - onPasswordExpiring: 비밀번호 만료 임박 시
 * - onLockTaskModeEntering: 키오스크 모드 진입 시
 * - onLockTaskModeExiting: 키오스크 모드 종료 시
 * - onNetworkLogsAvailable: 네트워크 로그 사용 가능 시 (API 26+)
 * - onSecurityLogsAvailable: 보안 로그 사용 가능 시 (API 24+)
 * - onTransferOwnershipComplete: 소유권 이전 완료 시 (API 28+)
 */
class DPCReceiver : DeviceAdminReceiver() {

    companion object {
        private const val TAG = "DPCReceiver"

        /**
         * 이 리시버의 ComponentName을 반환합니다.
         * DevicePolicyManager API 호출 시 admin 파라미터로 사용합니다.
         */
        fun getComponentName(context: Context): ComponentName {
            return ComponentName(context.applicationContext, DPCReceiver::class.java)
        }
    }

    // ════════════════════════════════════════════════════════
    //  Device Admin 활성화/비활성화
    // ════════════════════════════════════════════════════════

    /**
     * Device Admin이 활성화될 때 호출됩니다.
     * - adb shell dpm set-device-owner 실행 시
     * - QR 프로비저닝으로 Device Owner 등록 시
     * - 사용자가 Settings에서 Device Admin을 활성화할 때
     */
    override fun onEnabled(context: Context, intent: Intent) {
        super.onEnabled(context, intent)
        Log.i(TAG, "Device Admin이 활성화되었습니다.")

        val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
            as DevicePolicyManager

        if (dpm.isDeviceOwnerApp(context.packageName)) {
            Log.i(TAG, "Device Owner로 등록되었습니다.")
        } else {
            Log.i(TAG, "Device Admin으로만 등록되었습니다. (Device Owner 아님)")
        }
    }

    /**
     * Device Admin이 비활성화될 때 호출됩니다.
     * Device Owner는 일반적으로 비활성화할 수 없으며,
     * clearDeviceOwnerApp() 또는 공장초기화 시에만 호출됩니다.
     */
    override fun onDisabled(context: Context, intent: Intent) {
        super.onDisabled(context, intent)
        Log.w(TAG, "Device Admin이 비활성화되었습니다.")

        // 정책 동기화 작업 취소
        PolicySyncWorker.cancel(context)
    }

    // ════════════════════════════════════════════════════════
    //  프로비저닝 완료 (가장 중요한 콜백)
    // ════════════════════════════════════════════════════════

    /**
     * QR 코드 프로비저닝이 완료되면 호출됩니다.
     *
     * 이 시점에서:
     * 1. 앱이 Device Owner로 등록됨
     * 2. 기기가 완전 관리(Fully Managed) 모드
     * 3. DevicePolicyManager의 모든 API 사용 가능
     *
     * 수행할 작업:
     * 1. 초기 정책 적용 (카메라 비활성화, 제한 설정 등)
     * 2. WorkManager로 정책 동기화 스케줄링
     * 3. 설정 화면 시작 (선택)
     * 4. 서버에 기기 등록 (선택)
     */
    override fun onProfileProvisioningComplete(context: Context, intent: Intent) {
        super.onProfileProvisioningComplete(context, intent)
        Log.i(TAG, "프로비저닝이 완료되었습니다. Device Owner 모드 활성화.")

        val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
            as DevicePolicyManager
        val admin = getComponentName(context)

        // 1. 초기 정책 적용
        applyInitialPolicies(context, dpm, admin)

        // 2. 정책 동기화 스케줄링
        PolicySyncWorker.schedule(context)

        // 3. 설정 화면 시작
        launchSetupActivity(context)
    }

    /**
     * 프로비저닝 직후 적용할 초기 정책
     *
     * 서버에서 정책을 받기 전에 기본적으로 적용할 보안 정책입니다.
     * 서버 통신이 실패하더라도 최소한의 보안이 보장됩니다.
     */
    private fun applyInitialPolicies(
        context: Context,
        dpm: DevicePolicyManager,
        admin: ComponentName
    ) {
        try {
            // ── 시스템 앱 활성화 ──
            // 프로비저닝 시 일부 시스템 앱이 비활성화될 수 있으므로 필요한 앱을 활성화
            enableEssentialSystemApps(context, dpm, admin)

            // ── 기본 제한 설정 ──
            // 공장 초기화 방지 (관리자만 초기화 가능)
            dpm.addUserRestriction(admin, UserManager.DISALLOW_FACTORY_RESET)

            // USB 디버깅 비활성화 (보안)
            dpm.addUserRestriction(admin, UserManager.DISALLOW_DEBUGGING_FEATURES)

            // 안전 모드 부팅 방지
            dpm.addUserRestriction(admin, UserManager.DISALLOW_SAFE_BOOT)

            // ── 잠금 화면 설정 ──
            dpm.setKeyguardDisabledFeatures(
                admin,
                DevicePolicyManager.KEYGUARD_DISABLE_TRUST_AGENTS or
                    DevicePolicyManager.KEYGUARD_DISABLE_UNREDACTED_NOTIFICATIONS
            )

            // ── 시스템 업데이트 정책 ──
            // 자동 업데이트 (관리자 개입 없이 설치)
            dpm.setSystemUpdatePolicy(
                admin,
                android.app.admin.SystemUpdatePolicy.createAutomaticInstallPolicy()
            )

            // ── DPC 앱 삭제 방지 ──
            dpm.setUninstallBlocked(admin, context.packageName, true)

            Log.i(TAG, "초기 정책이 성공적으로 적용되었습니다.")
        } catch (e: Exception) {
            Log.e(TAG, "초기 정책 적용 실패", e)
        }
    }

    /**
     * 프로비저닝 시 비활성화된 필수 시스템 앱을 다시 활성화합니다.
     *
     * QR 프로비저닝 시 PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED를 true로 설정하면
     * 이 작업이 필요하지 않지만, 안전을 위해 명시적으로 활성화합니다.
     */
    private fun enableEssentialSystemApps(
        context: Context,
        dpm: DevicePolicyManager,
        admin: ComponentName
    ) {
        val essentialPackages = listOf(
            "com.android.settings",           // 설정
            "com.android.vending",            // Play Store (필요 시)
            "com.android.contacts",           // 연락처
            "com.android.dialer",             // 전화
            "com.android.mms",               // 메시지
            "com.android.chrome",            // 브라우저
            "com.android.documentsui",       // 파일 관리자
            "com.android.providers.downloads", // 다운로드 관리자
        )

        for (pkg in essentialPackages) {
            try {
                dpm.enableSystemApp(admin, pkg)
                Log.d(TAG, "시스템 앱 활성화: $pkg")
            } catch (e: IllegalArgumentException) {
                // 해당 앱이 시스템에 없는 경우 (제조사별 차이)
                Log.d(TAG, "시스템 앱 없음 (무시): $pkg")
            }
        }
    }

    /**
     * 프로비저닝 완료 후 설정 화면을 시작합니다.
     */
    private fun launchSetupActivity(context: Context) {
        val intent = Intent(context, SetupActivity::class.java).apply {
            addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK)
        }
        context.startActivity(intent)
    }

    // ════════════════════════════════════════════════════════
    //  비밀번호 관련 콜백
    // ════════════════════════════════════════════════════════

    /**
     * 사용자가 비밀번호를 변경했을 때 호출됩니다.
     * 비밀번호 변경 이력을 서버에 보고할 수 있습니다.
     */
    override fun onPasswordChanged(context: Context, intent: Intent, user: UserHandle) {
        super.onPasswordChanged(context, intent, user)
        Log.i(TAG, "비밀번호가 변경되었습니다. User: $user")

        // 서버에 비밀번호 변경 이벤트 보고 (선택)
        // EventReporter.report(context, EventType.PASSWORD_CHANGED)
    }

    /**
     * 비밀번호 입력에 실패했을 때 호출됩니다.
     * 실패 횟수를 추적하여 일정 횟수 초과 시 기기를 초기화할 수 있습니다.
     */
    override fun onPasswordFailed(context: Context, intent: Intent, user: UserHandle) {
        super.onPasswordFailed(context, intent, user)

        val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
            as DevicePolicyManager
        val failedAttempts = dpm.currentFailedPasswordAttempts

        Log.w(TAG, "비밀번호 입력 실패. 현재 실패 횟수: $failedAttempts")

        // 예: 10회 실패 시 기기 초기화
        val maxFailures = dpm.getMaximumFailedPasswordsForWipe(getComponentName(context))
        if (maxFailures > 0 && failedAttempts >= maxFailures) {
            Log.e(TAG, "최대 실패 횟수($maxFailures)에 도달. 기기를 초기화합니다.")
            // wipeData는 DevicePolicyManager에 의해 자동 실행됨
        }

        // 서버에 보안 이벤트 보고 (선택)
        // EventReporter.report(context, EventType.PASSWORD_FAILED, failedAttempts)
    }

    /**
     * 비밀번호 입력에 성공했을 때 호출됩니다.
     */
    override fun onPasswordSucceeded(context: Context, intent: Intent, user: UserHandle) {
        super.onPasswordSucceeded(context, intent, user)
        Log.d(TAG, "비밀번호 입력 성공. User: $user")
    }

    /**
     * 비밀번호 만료가 임박했을 때 호출됩니다.
     * setPasswordExpirationTimeout()으로 만료 기간을 설정한 경우에만 호출됩니다.
     */
    override fun onPasswordExpiring(context: Context, intent: Intent, user: UserHandle) {
        super.onPasswordExpiring(context, intent, user)
        Log.w(TAG, "비밀번호가 곧 만료됩니다. User: $user")

        // 사용자에게 비밀번호 변경 알림 표시
        // NotificationHelper.showPasswordExpiringNotification(context)
    }

    // ════════════════════════════════════════════════════════
    //  키오스크(Lock Task) 모드 콜백
    // ════════════════════════════════════════════════════════

    /**
     * Lock Task(키오스크) 모드에 진입할 때 호출됩니다.
     */
    override fun onLockTaskModeEntering(context: Context, intent: Intent, pkg: String) {
        super.onLockTaskModeEntering(context, intent, pkg)
        Log.i(TAG, "키오스크 모드 진입. 패키지: $pkg")
    }

    /**
     * Lock Task(키오스크) 모드에서 빠져나올 때 호출됩니다.
     */
    override fun onLockTaskModeExiting(context: Context, intent: Intent) {
        super.onLockTaskModeExiting(context, intent)
        Log.i(TAG, "키오스크 모드 종료.")
    }

    // ════════════════════════════════════════════════════════
    //  로그 관련 콜백 (API 26+)
    // ════════════════════════════════════════════════════════

    /**
     * 네트워크 로그가 사용 가능할 때 호출됩니다. (API 26+)
     * setNetworkLoggingEnabled(admin, true)를 호출한 후에만 수신됩니다.
     */
    override fun onNetworkLogsAvailable(
        context: Context,
        intent: Intent,
        batchToken: Long,
        networkLogsCount: Int
    ) {
        super.onNetworkLogsAvailable(context, intent, batchToken, networkLogsCount)
        Log.d(TAG, "네트워크 로그 사용 가능. 배치: $batchToken, 개수: $networkLogsCount")

        // 네트워크 로그 수집
        // val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
        //     as DevicePolicyManager
        // val logs = dpm.retrieveNetworkLogs(getComponentName(context), batchToken)
    }

    /**
     * 보안 로그가 사용 가능할 때 호출됩니다. (API 24+)
     * setSecurityLoggingEnabled(admin, true)를 호출한 후에만 수신됩니다.
     */
    override fun onSecurityLogsAvailable(context: Context, intent: Intent) {
        super.onSecurityLogsAvailable(context, intent)
        Log.d(TAG, "보안 로그 사용 가능.")

        // 보안 로그 수집
        // val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
        //     as DevicePolicyManager
        // val logs = dpm.retrieveSecurityLogs(getComponentName(context))
    }

    // ════════════════════════════════════════════════════════
    //  소유권 이전 콜백 (API 28+)
    // ════════════════════════════════════════════════════════

    /**
     * Device Owner 소유권이 다른 DPC 앱으로 이전 완료되었을 때 호출됩니다. (API 28+)
     * transferOwnership()을 호출한 경우에만 수신됩니다.
     */
    override fun onTransferOwnershipComplete(context: Context, bundle: android.os.PersistableBundle?) {
        super.onTransferOwnershipComplete(context, bundle)
        Log.i(TAG, "Device Owner 소유권 이전이 완료되었습니다.")

        // 이전 DPC에서 전달한 데이터 처리
        bundle?.let {
            val previousVersion = it.getString("previous_version", "unknown")
            Log.i(TAG, "이전 DPC 버전: $previousVersion")
        }

        // 새 DPC로서 초기 설정 수행
        val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
            as DevicePolicyManager
        val admin = getComponentName(context)
        applyInitialPolicies(context, dpm, admin)
        PolicySyncWorker.schedule(context)
    }

    // ════════════════════════════════════════════════════════
    //  컴플라이언스 확인 콜백 (API 31+)
    // ════════════════════════════════════════════════════════

    /**
     * 시스템이 컴플라이언스(규정 준수) 상태를 확인할 때 호출됩니다. (API 31+)
     */
    @RequiresApi(Build.VERSION_CODES.S)
    override fun onComplianceAcknowledgementRequired(context: Context, intent: Intent) {
        super.onComplianceAcknowledgementRequired(context, intent)
        Log.i(TAG, "컴플라이언스 확인이 필요합니다.")

        // 컴플라이언스 확인 응답
        val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
            as DevicePolicyManager
        dpm.setDeviceOwnerLockScreenInfo(
            DPCReceiver.getComponentName(context),
            "기기 관리 중 - 관리자에게 문의하세요"
        )
        // 실제 컴플라이언스 로직은 서버와 동기화하여 처리
        Log.i(TAG, "컴플라이언스 확인 처리 완료")
    }
}
```

---

## 2.4 `BootReceiver.kt`

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/receiver/BootReceiver.kt`

```kotlin
package com.placen.androiddevicepolicy.receiver

import android.app.admin.DevicePolicyManager
import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.util.Log
import com.placen.androiddevicepolicy.worker.PolicySyncWorker

/**
 * BootReceiver - 기기 부팅 완료 시 동작
 *
 * 기기가 재부팅된 후 정책 동기화 작업을 다시 스케줄링합니다.
 * WorkManager는 자체적으로 재스케줄링하지만, 안전을 위해
 * 부팅 시 명시적으로 재등록합니다.
 *
 * directBootAware=true로 설정되어 있어
 * LOCKED_BOOT_COMPLETED도 수신할 수 있습니다.
 */
class BootReceiver : BroadcastReceiver() {

    companion object {
        private const val TAG = "BootReceiver"
    }

    override fun onReceive(context: Context, intent: Intent) {
        when (intent.action) {
            Intent.ACTION_BOOT_COMPLETED -> {
                Log.i(TAG, "부팅 완료. 정책 동기화를 재시작합니다.")
                onBootCompleted(context)
            }
            Intent.ACTION_LOCKED_BOOT_COMPLETED -> {
                Log.i(TAG, "잠금 상태 부팅 완료.")
                // Direct Boot 모드에서 필요한 최소 작업만 수행
                // 전체 저장소 접근은 아직 불가능
            }
        }
    }

    private fun onBootCompleted(context: Context) {
        // Device Owner인지 확인
        val dpm = context.getSystemService(Context.DEVICE_POLICY_SERVICE)
            as DevicePolicyManager

        if (!dpm.isDeviceOwnerApp(context.packageName)) {
            Log.w(TAG, "Device Owner가 아닙니다. 정책 동기화를 건너뜁니다.")
            return
        }

        // 정책 동기화 WorkManager 재등록
        PolicySyncWorker.schedule(context)
        Log.i(TAG, "정책 동기화가 스케줄링되었습니다.")
    }
}
```

---

## 2.5 `SetupActivity.kt` (프로비저닝 후 설정 화면)

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/ui/screen/SetupActivity.kt`

```kotlin
package com.placen.androiddevicepolicy.ui.screen

import android.app.admin.DevicePolicyManager
import android.content.Context
import android.content.Intent
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.CheckCircle
import androidx.compose.material.icons.filled.Security
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import com.placen.androiddevicepolicy.MainActivity
import com.placen.androiddevicepolicy.receiver.DPCReceiver
import com.placen.androiddevicepolicy.ui.theme.AndroidDevicePolicyTheme
import com.placen.androiddevicepolicy.util.DeviceIdUtil
import kotlinx.coroutines.delay

/**
 * SetupActivity - 프로비저닝 완료 후 설정 화면
 *
 * DPCReceiver.onProfileProvisioningComplete()에서 시작됩니다.
 * 사용자에게 프로비저닝 완료를 알리고, 필요한 추가 설정을 수행합니다.
 */
class SetupActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            AndroidDevicePolicyTheme {
                SetupScreen(
                    deviceId = DeviceIdUtil.getDeviceId(this),
                    isDeviceOwner = isDeviceOwner(),
                    onSetupComplete = {
                        // 설정 완료 → 메인 화면으로 이동
                        markSetupComplete()
                        navigateToMain()
                    }
                )
            }
        }
    }

    private fun isDeviceOwner(): Boolean {
        val dpm = getSystemService(Context.DEVICE_POLICY_SERVICE) as DevicePolicyManager
        return dpm.isDeviceOwnerApp(packageName)
    }

    private fun markSetupComplete() {
        val prefs = getSharedPreferences("dpc_prefs", Context.MODE_PRIVATE)
        prefs.edit().putBoolean("setup_complete", true).apply()
    }

    private fun navigateToMain() {
        val intent = Intent(this, MainActivity::class.java).apply {
            addFlags(Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK)
        }
        startActivity(intent)
        finish()
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SetupScreen(
    deviceId: String,
    isDeviceOwner: Boolean,
    onSetupComplete: () -> Unit
) {
    var currentStep by remember { mutableIntStateOf(0) }
    var isLoading by remember { mutableStateOf(true) }

    // 초기 설정 시뮬레이션 (서버 등록 등)
    LaunchedEffect(Unit) {
        delay(2000) // 서버 등록 등 비동기 작업
        isLoading = false
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("기기 설정") }
            )
        }
    ) { padding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(padding)
                .padding(24.dp),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            if (isLoading) {
                // 로딩 상태
                CircularProgressIndicator(
                    modifier = Modifier.size(64.dp)
                )
                Spacer(modifier = Modifier.height(24.dp))
                Text(
                    text = "기기를 설정하고 있습니다...",
                    style = MaterialTheme.typography.titleMedium
                )
                Spacer(modifier = Modifier.height(8.dp))
                Text(
                    text = "정책을 적용하고 서버에 등록합니다.",
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            } else {
                // 설정 완료 상태
                Icon(
                    imageVector = if (isDeviceOwner) Icons.Filled.CheckCircle else Icons.Filled.Security,
                    contentDescription = null,
                    modifier = Modifier.size(80.dp),
                    tint = if (isDeviceOwner) {
                        MaterialTheme.colorScheme.primary
                    } else {
                        MaterialTheme.colorScheme.error
                    }
                )

                Spacer(modifier = Modifier.height(24.dp))

                Text(
                    text = if (isDeviceOwner) "기기 설정 완료" else "설정 오류",
                    style = MaterialTheme.typography.headlineMedium,
                    fontWeight = FontWeight.Bold
                )

                Spacer(modifier = Modifier.height(16.dp))

                if (isDeviceOwner) {
                    Text(
                        text = "이 기기는 조직에 의해 관리됩니다.\n" +
                            "보안 정책이 적용되었습니다.",
                        style = MaterialTheme.typography.bodyLarge,
                        textAlign = TextAlign.Center,
                        color = MaterialTheme.colorScheme.onSurfaceVariant
                    )
                } else {
                    Text(
                        text = "Device Owner로 등록되지 않았습니다.\n" +
                            "프로비저닝을 다시 시도해 주세요.",
                        style = MaterialTheme.typography.bodyLarge,
                        textAlign = TextAlign.Center,
                        color = MaterialTheme.colorScheme.error
                    )
                }

                Spacer(modifier = Modifier.height(12.dp))

                // 기기 정보 카드
                Card(
                    modifier = Modifier.fillMaxWidth(),
                    colors = CardDefaults.cardColors(
                        containerColor = MaterialTheme.colorScheme.surfaceVariant
                    )
                ) {
                    Column(
                        modifier = Modifier.padding(16.dp)
                    ) {
                        Text(
                            text = "기기 정보",
                            style = MaterialTheme.typography.titleSmall,
                            fontWeight = FontWeight.Bold
                        )
                        Spacer(modifier = Modifier.height(8.dp))
                        Text(text = "기기 ID: $deviceId", style = MaterialTheme.typography.bodySmall)
                        Text(text = "Device Owner: ${if (isDeviceOwner) "활성" else "비활성"}",
                            style = MaterialTheme.typography.bodySmall)
                        Text(text = "Android: ${android.os.Build.VERSION.RELEASE} (API ${android.os.Build.VERSION.SDK_INT})",
                            style = MaterialTheme.typography.bodySmall)
                        Text(text = "모델: ${android.os.Build.MANUFACTURER} ${android.os.Build.MODEL}",
                            style = MaterialTheme.typography.bodySmall)
                    }
                }

                Spacer(modifier = Modifier.height(32.dp))

                Button(
                    onClick = onSetupComplete,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text("설정 완료")
                }
            }
        }
    }
}
```

---

## 2.6 `PolicySyncWorker.kt` (기본 스텁)

Phase 3에서 완전히 구현하지만, Phase 2에서 참조하므로 기본 스텁을 생성합니다.

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/worker/PolicySyncWorker.kt`

```kotlin
package com.placen.androiddevicepolicy.worker

import android.content.Context
import android.util.Log
import androidx.work.*
import com.placen.androiddevicepolicy.util.Constants
import java.util.concurrent.TimeUnit

/**
 * PolicySyncWorker - 정책 동기화 Worker
 *
 * WorkManager를 사용하여 주기적으로 서버에서 정책을 가져와 적용합니다.
 * Phase 3에서 완전히 구현합니다.
 */
class PolicySyncWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    companion object {
        private const val TAG = "PolicySyncWorker"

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

            Log.i(TAG, "정책 동기화가 ${Constants.POLICY_SYNC_INTERVAL_MINUTES}분 간격으로 스케줄링되었습니다.")
        }

        /**
         * 즉시 동기화를 실행합니다. (FCM 수신 시 등)
         */
        fun runNow(context: Context) {
            val request = OneTimeWorkRequestBuilder<PolicySyncWorker>()
                .addTag(Constants.WORK_POLICY_SYNC + "_immediate")
                .build()

            WorkManager.getInstance(context)
                .enqueue(request)

            Log.i(TAG, "즉시 정책 동기화가 요청되었습니다.")
        }

        /**
         * 정책 동기화를 취소합니다.
         */
        fun cancel(context: Context) {
            WorkManager.getInstance(context)
                .cancelUniqueWork(Constants.WORK_POLICY_SYNC)

            Log.i(TAG, "정책 동기화가 취소되었습니다.")
        }
    }

    override suspend fun doWork(): Result {
        Log.i(TAG, "정책 동기화를 시작합니다...")

        return try {
            // TODO: Phase 3에서 구현
            // 1. 서버에서 최신 정책 조회
            // 2. 로컬 정책과 비교
            // 3. 변경된 정책만 적용
            // 4. 기기 상태 보고

            Log.i(TAG, "정책 동기화가 완료되었습니다.")
            Result.success()
        } catch (e: Exception) {
            Log.e(TAG, "정책 동기화 실패", e)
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

## 2.7 adb를 이용한 테스트

### Device Owner 설정 (에뮬레이터/테스트 기기)

QR 프로비저닝 없이 adb로 Device Owner를 설정할 수 있습니다.

```bash
# ── 사전 조건 ──
# 1. 기기에 Google 계정이 등록되어 있으면 안 됩니다.
# 2. 다른 Device Admin이 활성화되어 있으면 안 됩니다.

# ── Step 1: APK 설치 ──
adb install -r app/build/outputs/apk/debug/app-debug.apk

# ── Step 2: 계정 존재 여부 확인 ──
adb shell pm list accounts
# 계정이 있으면 설정 > 계정에서 모두 제거

# ── Step 3: Device Owner 설정 ──
adb shell dpm set-device-owner \
    com.placen.androiddevicepolicy/.receiver.DPCReceiver

# 성공 시 출력:
# Success: Device owner set to package com.placen.androiddevicepolicy
# Active admin set to component {com.placen.androiddevicepolicy/com.placen.androiddevicepolicy.receiver.DPCReceiver}

# ── Step 4: Device Owner 상태 확인 ──
adb shell dumpsys device_policy | head -50
# "Device Owner" 섹션에서 패키지명 확인

# ── Step 5: Device Owner 목록 확인 ──
adb shell dpm list-owners
# Device Owner: com.placen.androiddevicepolicy
```

### Device Owner 제거 (테스트 후 정리)

```bash
# 방법 1: 앱 내에서 프로그래밍 방식 제거 (권장)
# PolicyManager.clearDeviceOwner() 호출

# 방법 2: adb로 제거 (테스트용)
# 먼저 Device Admin을 비활성화해야 함
adb shell dpm remove-active-admin \
    com.placen.androiddevicepolicy/.receiver.DPCReceiver

# 방법 3: 앱 삭제로 제거 (Android 9+에서는 불가능할 수 있음)
# Device Owner 앱은 일반적으로 삭제할 수 없음

# 방법 4: 공장 초기화
adb shell am broadcast -a android.intent.action.FACTORY_RESET
# 또는 설정 > 시스템 > 재설정
```

### Device Admin 상태 확인

```bash
# ── 전체 Device Policy 덤프 ──
adb shell dumpsys device_policy

# ── Device Owner 확인 ──
adb shell dumpsys device_policy | grep -A 5 "Device Owner"

# ── 활성 Admin 목록 ──
adb shell dumpsys device_policy | grep "Active Admin"

# ── 사용자 제한 확인 ──
adb shell dumpsys device_policy | grep "User Restrictions"

# ── 패키지 정보 확인 ──
adb shell pm dump com.placen.androiddevicepolicy | grep -A 3 "flags"

# ── DPC 로그 확인 ──
adb logcat -s DPCReceiver BootReceiver PolicySyncWorker

# ── 전체 관련 로그 ──
adb logcat | grep -E "(DPCReceiver|PolicyManager|AppInstaller|PolicySync)"
```

### 프로비저닝 시뮬레이션

```bash
# onProfileProvisioningComplete를 수동으로 트리거
# (실제로는 시스템이 호출하지만, 테스트용으로 브로드캐스트 전송)
adb shell am broadcast \
    -a android.app.action.PROFILE_PROVISIONING_COMPLETE \
    -n com.placen.androiddevicepolicy/.receiver.DPCReceiver

# 부팅 완료 시뮬레이션
adb shell am broadcast \
    -a android.intent.action.BOOT_COMPLETED \
    -n com.placen.androiddevicepolicy/.receiver.BootReceiver
```

---

## 2.8 흔한 에러 및 해결

### `IllegalStateException: Not allowed to set the device owner`

| 원인 | 해결 |
|------|------|
| Google 계정이 등록되어 있음 | 설정 > 계정에서 모든 계정 제거 |
| 다른 Device Admin이 활성화됨 | 설정 > 보안 > 기기 관리자에서 모두 비활성화 |
| 이미 다른 Device Owner가 설정됨 | 공장 초기화 필요 |
| 사용자가 여러 명 설정됨 | 게스트/보조 사용자 모두 제거 |

### `SecurityException: No active admin`

| 원인 | 해결 |
|------|------|
| ComponentName이 잘못됨 | 패키지명과 클래스 경로 확인 (`/.receiver.DPCReceiver`) |
| AndroidManifest.xml 등록 누락 | `<receiver>` 태그 확인 |
| `BIND_DEVICE_ADMIN` 권한 누락 | receiver에 `android:permission` 확인 |
| `device_admin.xml` 미연결 | `<meta-data>` 태그 확인 |

### `java.lang.ClassNotFoundException: DPCReceiver`

| 원인 | 해결 |
|------|------|
| ProGuard/R8에 의한 난독화 | `proguard-rules.pro`에 `-keep` 규칙 추가 |
| 패키지 경로 불일치 | ComponentName의 경로와 실제 클래스 위치 일치 확인 |
| 빌드 오류 | `./gradlew clean :app:assembleDebug` 후 재설치 |

### `IllegalStateException: Provisioning not allowed`

| 원인 | 해결 |
|------|------|
| `android:testOnly="true"` 설정됨 | `testOnly="false"` 또는 속성 제거 |
| 디버그 빌드에서 testOnly 자동 설정 | `adb install -t app-debug.apk` 사용 또는 릴리스 빌드 사용 |
| API 레벨 미충족 | minSdk 28 이상 확인 |

### 에뮬레이터에서의 주의사항

```
- QR 프로비저닝은 에뮬레이터에서 불가능 (카메라 없음)
- adb shell dpm set-device-owner로 대체
- Google API가 포함된 시스템 이미지 사용 시 Google 계정 제거 필수
- 에뮬레이터 "Cold Boot Now"로 깨끗한 상태에서 시작 권장
- Pixel 에뮬레이터 권장 (제조사별 차이 최소화)
```

---

## 2.9 `testOnly` 플래그 주의사항

디버그 빌드에서는 AGP가 자동으로 `testOnly=true`를 설정합니다. 이 상태에서는 QR 프로비저닝이 실패합니다.

### 해결 방법 1: gradle.properties에서 비활성화

```properties
# gradle.properties
android.injected.testOnly=false
```

### 해결 방법 2: 릴리스 빌드 사용

```bash
./gradlew :app:assembleRelease
```

### 해결 방법 3: adb 설치 시 -t 플래그

```bash
# testOnly 앱도 설치 가능
adb install -t app-debug.apk

# testOnly 앱을 Device Owner로 설정
adb shell dpm set-device-owner \
    com.placen.androiddevicepolicy/.receiver.DPCReceiver
```

> **중요:** 프로덕션 QR 코드 프로비저닝에는 반드시 `testOnly=false`인 릴리스 빌드를 사용해야 합니다.

---

## 완료 체크리스트

- [ ] `app/src/main/res/xml/device_admin.xml` 생성
- [ ] `AndroidManifest.xml`에 모든 권한, 리시버, 액티비티, 서비스 등록
- [ ] `DPCReceiver.kt` 구현 (모든 콜백 메서드)
- [ ] `BootReceiver.kt` 구현
- [ ] `SetupActivity.kt` 구현 (프로비저닝 후 설정 화면)
- [ ] `PolicySyncWorker.kt` 기본 스텁 생성
- [ ] `DPCApplication.kt`이 AndroidManifest.xml에 `android:name`으로 등록되었는지 확인
- [ ] `testOnly=false` 설정 확인 (`gradle.properties` 또는 릴리스 빌드)
- [ ] 에뮬레이터에서 `adb shell dpm set-device-owner` 성공 확인
- [ ] `adb shell dumpsys device_policy`에서 Device Owner 등록 확인
- [ ] `adb logcat -s DPCReceiver`로 초기 정책 적용 로그 확인
- [ ] 부팅 완료 후 `BootReceiver` 동작 확인
- [ ] Device Owner 제거 후 정상 복구 확인
- [ ] Git 커밋: "Phase 2: DeviceAdminReceiver 및 프로비저닝 구현"

---

> **이전:** [Phase 1: 프로젝트 구조 설계](./phase-1-project-setup.md)
> **다음:** [Phase 3: 정책 관리 구현](./phase-3-policy-management.md)
