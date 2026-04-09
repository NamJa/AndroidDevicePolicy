# Phase 4: 사일런트 앱 설치

## 목표

Device Owner 권한을 활용하여 사용자 확인 없이 APK를 다운로드하고 사일런트(Silent) 설치/제거하는 시스템을 구축합니다. 진행 상황 추적, 체크섬 검증, 설치 큐 관리까지 포함합니다.

---

## 4.1 `AppInstaller.kt` - 사일런트 설치 엔진

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/installer/AppInstaller.kt`

```kotlin
package com.placen.androiddevicepolicy.installer

import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import android.content.pm.PackageInstaller
import android.content.pm.PackageManager
import android.util.Log
import com.placen.androiddevicepolicy.receiver.InstallResultReceiver
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.suspendCancellableCoroutine
import kotlinx.coroutines.withContext
import java.io.File
import java.io.InputStream
import kotlin.coroutines.resume

/**
 * AppInstaller - Device Owner 권한을 활용한 사일런트 앱 설치 엔진
 *
 * Device Owner로 등록된 DPC 앱은 PackageInstaller API를 통해
 * 사용자 확인 없이(사일런트) 앱을 설치/제거할 수 있습니다.
 *
 * 사용법:
 *   val installer = AppInstaller(context)
 *   val result = installer.installFromFile(apkFile)
 *   // 또는
 *   val result = installer.installFromStream(inputStream, "com.example.app", apkSize)
 */
class AppInstaller(private val context: Context) {

    companion object {
        private const val TAG = "AppInstaller"
        private const val INSTALL_REQUEST_CODE_BASE = 2000
        private var requestCodeCounter = 0
    }

    // ════════════════════════════════════════════════════════
    //  APK 설치
    // ════════════════════════════════════════════════════════

    /**
     * 파일에서 APK를 사일런트 설치합니다.
     *
     * @param apkFile 설치할 APK 파일
     * @param packageName 패키지명 (로깅용, 선택)
     * @return 설치 성공 여부
     */
    suspend fun installFromFile(apkFile: File, packageName: String? = null): Boolean {
        Log.i(TAG, "APK 설치 시작: ${apkFile.name} (${apkFile.length()} bytes)")

        if (!apkFile.exists()) {
            Log.e(TAG, "APK 파일이 존재하지 않습니다: ${apkFile.absolutePath}")
            return false
        }

        return withContext(Dispatchers.IO) {
            try {
                apkFile.inputStream().use { stream ->
                    performInstall(stream, packageName ?: apkFile.name, apkFile.length())
                }
            } catch (e: Exception) {
                Log.e(TAG, "APK 설치 실패", e)
                false
            }
        }
    }

    /**
     * InputStream에서 APK를 사일런트 설치합니다.
     *
     * @param inputStream APK 데이터 스트림
     * @param packageName 패키지명 (로깅용)
     * @param totalBytes APK 총 크기 (-1이면 알 수 없음)
     * @return 설치 성공 여부
     */
    suspend fun installFromStream(
        inputStream: InputStream,
        packageName: String,
        totalBytes: Long = -1
    ): Boolean {
        Log.i(TAG, "스트림에서 APK 설치 시작: $packageName ($totalBytes bytes)")

        return withContext(Dispatchers.IO) {
            try {
                performInstall(inputStream, packageName, totalBytes)
            } catch (e: Exception) {
                Log.e(TAG, "APK 설치 실패: $packageName", e)
                false
            }
        }
    }

    /**
     * PackageInstaller를 사용하여 APK를 설치합니다.
     *
     * 핵심: Device Owner 앱이 PackageInstaller.Session.commit()을 호출하면
     * 시스템이 사용자 확인 없이 자동으로 설치를 진행합니다.
     *
     * @return true: 설치 세션 커밋 요청 성공 (설치 완료가 아님).
     *         실제 설치 결과는 InstallResultReceiver에서 비동기로 수신됩니다.
     */
    private fun performInstall(
        inputStream: InputStream,
        packageName: String,
        totalBytes: Long
    ): Boolean {
        val installer = context.packageManager.packageInstaller

        // 1. 설치 세션 파라미터 생성
        val params = PackageInstaller.SessionParams(
            PackageInstaller.SessionParams.MODE_FULL_INSTALL
        ).apply {
            if (totalBytes > 0) {
                setSize(totalBytes)
            }
            // Android 12+에서 패키지 소스 설정
            setInstallReason(PackageManager.INSTALL_REASON_POLICY)
        }

        // 2. 설치 세션 생성
        val sessionId = installer.createSession(params)
        Log.d(TAG, "설치 세션 생성: sessionId=$sessionId")

        // 3. 세션 열기 및 APK 데이터 쓰기
        val session = installer.openSession(sessionId)
        try {
            session.openWrite("apk_file", 0, totalBytes).use { output ->
                val buffer = ByteArray(8192)
                var bytesRead: Int
                var totalRead = 0L

                while (inputStream.read(buffer).also { bytesRead = it } != -1) {
                    output.write(buffer, 0, bytesRead)
                    totalRead += bytesRead
                }

                session.fsync(output)
                Log.d(TAG, "APK 데이터 쓰기 완료: $totalRead bytes")
            }

            // 4. 설치 결과 수신을 위한 PendingIntent 생성
            val intent = Intent(context, InstallResultReceiver::class.java).apply {
                action = InstallResultReceiver.ACTION_INSTALL_RESULT
                putExtra(InstallResultReceiver.EXTRA_PACKAGE_NAME, packageName)
                putExtra(InstallResultReceiver.EXTRA_SESSION_ID, sessionId)
            }

            val requestCode = INSTALL_REQUEST_CODE_BASE + (requestCodeCounter++ % 1000)
            val pendingIntent = PendingIntent.getBroadcast(
                context,
                requestCode,
                intent,
                PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE
            )

            // 5. 설치 커밋 (Device Owner는 사일런트 설치)
            session.commit(pendingIntent.intentSender)
            Log.i(TAG, "설치 커밋 완료: $packageName (sessionId=$sessionId)")

            return true
        } catch (e: Exception) {
            session.abandon()
            Log.e(TAG, "설치 세션 실패", e)
            return false
        }
    }

    // ════════════════════════════════════════════════════════
    //  APK 제거
    // ════════════════════════════════════════════════════════

    /**
     * 앱을 사일런트 제거합니다.
     *
     * @param packageName 제거할 패키지명
     * @return 제거 요청 성공 여부
     */
    fun uninstallApp(packageName: String): Boolean {
        Log.i(TAG, "앱 제거 시작: $packageName")

        return try {
            val installer = context.packageManager.packageInstaller

            val intent = Intent(context, InstallResultReceiver::class.java).apply {
                action = InstallResultReceiver.ACTION_UNINSTALL_RESULT
                putExtra(InstallResultReceiver.EXTRA_PACKAGE_NAME, packageName)
            }

            val requestCode = INSTALL_REQUEST_CODE_BASE + (requestCodeCounter++ % 1000)
            val pendingIntent = PendingIntent.getBroadcast(
                context,
                requestCode,
                intent,
                PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE
            )

            installer.uninstall(packageName, pendingIntent.intentSender)
            Log.i(TAG, "앱 제거 요청 완료: $packageName")
            true
        } catch (e: Exception) {
            Log.e(TAG, "앱 제거 실패: $packageName", e)
            false
        }
    }

    // ════════════════════════════════════════════════════════
    //  앱 업데이트 확인
    // ════════════════════════════════════════════════════════

    /**
     * 앱이 설치되어 있는지 확인합니다.
     */
    fun isAppInstalled(packageName: String): Boolean {
        return try {
            context.packageManager.getPackageInfo(packageName, 0)
            true
        } catch (e: PackageManager.NameNotFoundException) {
            false
        }
    }

    /**
     * 설치된 앱의 버전 코드를 반환합니다.
     *
     * @return 버전 코드 (미설치 시 -1)
     */
    fun getInstalledVersionCode(packageName: String): Long {
        return try {
            val info = context.packageManager.getPackageInfo(packageName, 0)
            info.longVersionCode
        } catch (e: PackageManager.NameNotFoundException) {
            -1L
        }
    }

    /**
     * 앱 업데이트가 필요한지 확인합니다.
     */
    fun needsUpdate(packageName: String, targetVersionCode: Long): Boolean {
        val currentVersion = getInstalledVersionCode(packageName)
        return currentVersion < targetVersionCode
    }
}
```

---

## 4.2 `InstallResultReceiver.kt` - 설치 결과 수신

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/receiver/InstallResultReceiver.kt`

```kotlin
package com.placen.androiddevicepolicy.receiver

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.pm.PackageInstaller
import android.util.Log

/**
 * InstallResultReceiver - APK 설치/제거 결과를 수신하는 BroadcastReceiver
 *
 * PackageInstaller.Session.commit() 또는 PackageInstaller.uninstall() 후
 * 시스템이 이 리시버에 결과를 전달합니다.
 */
class InstallResultReceiver : BroadcastReceiver() {

    companion object {
        private const val TAG = "InstallResultReceiver"

        const val ACTION_INSTALL_RESULT = "com.placen.androiddevicepolicy.INSTALL_RESULT"
        const val ACTION_UNINSTALL_RESULT = "com.placen.androiddevicepolicy.UNINSTALL_RESULT"
        const val EXTRA_PACKAGE_NAME = "extra_package_name"
        const val EXTRA_SESSION_ID = "extra_session_id"

        // 콜백 리스너 (선택적)
        private val listeners = mutableListOf<InstallResultListener>()

        fun addListener(listener: InstallResultListener) {
            listeners.add(listener)
        }

        fun removeListener(listener: InstallResultListener) {
            listeners.remove(listener)
        }
    }

    override fun onReceive(context: Context, intent: Intent) {
        val status = intent.getIntExtra(
            PackageInstaller.EXTRA_STATUS,
            PackageInstaller.STATUS_FAILURE
        )
        val message = intent.getStringExtra(PackageInstaller.EXTRA_STATUS_MESSAGE) ?: ""
        val packageName = intent.getStringExtra(EXTRA_PACKAGE_NAME) ?: "unknown"
        val sessionId = intent.getIntExtra(EXTRA_SESSION_ID, -1)

        when (intent.action) {
            ACTION_INSTALL_RESULT -> handleInstallResult(status, message, packageName, sessionId)
            ACTION_UNINSTALL_RESULT -> handleUninstallResult(status, message, packageName)
        }
    }

    private fun handleInstallResult(
        status: Int,
        message: String,
        packageName: String,
        sessionId: Int
    ) {
        when (status) {
            PackageInstaller.STATUS_SUCCESS -> {
                Log.i(TAG, "설치 성공: $packageName (sessionId=$sessionId)")
                notifyListeners(packageName, true, "설치 성공")
            }
            PackageInstaller.STATUS_PENDING_USER_ACTION -> {
                // Device Owner가 아닌 경우 사용자 확인 필요
                Log.w(TAG, "사용자 확인 필요: $packageName - Device Owner 권한을 확인하세요.")
                notifyListeners(packageName, false, "사용자 확인 필요 (Device Owner 아님)")
            }
            PackageInstaller.STATUS_FAILURE -> {
                Log.e(TAG, "설치 실패 (일반): $packageName - $message")
                notifyListeners(packageName, false, "설치 실패: $message")
            }
            PackageInstaller.STATUS_FAILURE_BLOCKED -> {
                Log.e(TAG, "설치 차단됨: $packageName - $message")
                notifyListeners(packageName, false, "설치 차단됨: $message")
            }
            PackageInstaller.STATUS_FAILURE_ABORTED -> {
                Log.e(TAG, "설치 중단됨: $packageName - $message")
                notifyListeners(packageName, false, "설치 중단됨: $message")
            }
            PackageInstaller.STATUS_FAILURE_INVALID -> {
                Log.e(TAG, "잘못된 APK: $packageName - $message")
                notifyListeners(packageName, false, "잘못된 APK: $message")
            }
            PackageInstaller.STATUS_FAILURE_CONFLICT -> {
                Log.e(TAG, "패키지 충돌: $packageName - $message")
                notifyListeners(packageName, false, "패키지 충돌: $message")
            }
            PackageInstaller.STATUS_FAILURE_STORAGE -> {
                Log.e(TAG, "저장 공간 부족: $packageName - $message")
                notifyListeners(packageName, false, "저장 공간 부족")
            }
            PackageInstaller.STATUS_FAILURE_INCOMPATIBLE -> {
                Log.e(TAG, "호환 불가: $packageName - $message")
                notifyListeners(packageName, false, "기기와 호환되지 않음")
            }
            else -> {
                Log.e(TAG, "알 수 없는 상태($status): $packageName - $message")
                notifyListeners(packageName, false, "알 수 없는 오류: $status")
            }
        }
    }

    private fun handleUninstallResult(status: Int, message: String, packageName: String) {
        when (status) {
            PackageInstaller.STATUS_SUCCESS -> {
                Log.i(TAG, "제거 성공: $packageName")
                notifyListeners(packageName, true, "제거 성공")
            }
            else -> {
                Log.e(TAG, "제거 실패($status): $packageName - $message")
                notifyListeners(packageName, false, "제거 실패: $message")
            }
        }
    }

    private fun notifyListeners(packageName: String, success: Boolean, message: String) {
        listeners.forEach { it.onInstallResult(packageName, success, message) }
    }
}

/**
 * 설치 결과 리스너 인터페이스
 */
interface InstallResultListener {
    fun onInstallResult(packageName: String, success: Boolean, message: String)
}
```

---

## 4.3 `ApkDownloader.kt` - APK 다운로드

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/installer/ApkDownloader.kt`

```kotlin
package com.placen.androiddevicepolicy.installer

import android.content.Context
import android.util.Log
import com.placen.androiddevicepolicy.util.ChecksumUtil
import com.placen.androiddevicepolicy.util.Constants
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import okhttp3.OkHttpClient
import okhttp3.Request
import java.io.File
import java.io.FileOutputStream
import java.io.IOException
import java.util.concurrent.TimeUnit

/**
 * ApkDownloader - OkHttp 기반 APK 다운로드 엔진
 *
 * 기능:
 * - 진행률 콜백
 * - 체크섬(SHA-256) 검증
 * - 자동 재시도
 * - 타임아웃 설정
 * - 다운로드 취소
 */
class ApkDownloader(context: Context) {

    companion object {
        private const val TAG = "ApkDownloader"
    }

    // 다운로드된 APK를 저장할 디렉토리
    private val downloadDir = File(context.cacheDir, "apk_downloads").apply {
        if (!exists()) mkdirs()
    }

    // OkHttp 클라이언트
    private val client = OkHttpClient.Builder()
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(Constants.APK_DOWNLOAD_TIMEOUT_SECONDS, TimeUnit.SECONDS)
        .writeTimeout(30, TimeUnit.SECONDS)
        .followRedirects(true)
        .followSslRedirects(true)
        .build()

    /**
     * APK를 다운로드합니다.
     *
     * @param url 다운로드 URL
     * @param fileName 저장할 파일명 (기본: URL에서 추출)
     * @param expectedChecksum 예상 SHA-256 체크섬 (null이면 검증 생략)
     * @param onProgress 진행률 콜백 (0.0 ~ 1.0)
     * @return 다운로드된 APK 파일 (실패 시 null)
     */
    suspend fun download(
        url: String,
        fileName: String? = null,
        expectedChecksum: String? = null,
        retryCount: Int = Constants.MAX_DOWNLOAD_RETRY_COUNT,
        onProgress: ((Float) -> Unit)? = null
    ): File? = withContext(Dispatchers.IO) {
        val actualFileName = fileName ?: url.substringAfterLast("/").ifEmpty { "app.apk" }
        val outputFile = File(downloadDir, actualFileName)

        var lastException: Exception? = null

        for (attempt in 1..retryCount) {
            try {
                Log.i(TAG, "다운로드 시작 (시도 $attempt/$retryCount): $url")

                val result = performDownload(url, outputFile, onProgress)

                if (result) {
                    // 체크섬 검증
                    if (expectedChecksum != null) {
                        val actualChecksum = ChecksumUtil.sha256(outputFile)
                        if (!actualChecksum.equals(expectedChecksum, ignoreCase = true)) {
                            Log.e(TAG, "체크섬 불일치! 예상: $expectedChecksum, 실제: $actualChecksum")
                            outputFile.delete()
                            continue
                        }
                        Log.d(TAG, "체크섬 검증 통과: $actualChecksum")
                    }

                    Log.i(TAG, "다운로드 완료: ${outputFile.absolutePath} (${outputFile.length()} bytes)")
                    return@withContext outputFile
                }
            } catch (e: Exception) {
                lastException = e
                Log.w(TAG, "다운로드 실패 (시도 $attempt/$retryCount): ${e.message}")

                // 부분 다운로드 파일 삭제
                if (outputFile.exists()) outputFile.delete()
            }
        }

        Log.e(TAG, "다운로드 최종 실패 ($retryCount회 시도): $url", lastException)
        return@withContext null
    }

    /**
     * 실제 다운로드를 수행합니다.
     */
    private fun performDownload(
        url: String,
        outputFile: File,
        onProgress: ((Float) -> Unit)?
    ): Boolean {
        val request = Request.Builder()
            .url(url)
            .build()

        val response = client.newCall(request).execute()

        if (!response.isSuccessful) {
            throw IOException("HTTP ${response.code}: ${response.message}")
        }

        val body = response.body ?: throw IOException("응답 바디가 비어있습니다")
        val totalBytes = body.contentLength()

        FileOutputStream(outputFile).use { fos ->
            body.byteStream().use { inputStream ->
                val buffer = ByteArray(Constants.DOWNLOAD_BUFFER_SIZE)
                var bytesRead: Int
                var downloadedBytes = 0L

                while (inputStream.read(buffer).also { bytesRead = it } != -1) {
                    fos.write(buffer, 0, bytesRead)
                    downloadedBytes += bytesRead

                    // 진행률 콜백
                    if (totalBytes > 0 && onProgress != null) {
                        val progress = downloadedBytes.toFloat() / totalBytes
                        onProgress(progress)
                    }
                }

                fos.flush()
            }
        }

        return outputFile.exists() && outputFile.length() > 0
    }

    /**
     * 다운로드 캐시를 정리합니다.
     */
    fun clearCache() {
        downloadDir.listFiles()?.forEach { it.delete() }
        Log.d(TAG, "다운로드 캐시 정리 완료")
    }

    /**
     * 특정 파일의 다운로드 캐시를 삭제합니다.
     */
    fun deleteCachedFile(fileName: String) {
        val file = File(downloadDir, fileName)
        if (file.exists()) {
            file.delete()
            Log.d(TAG, "캐시 파일 삭제: $fileName")
        }
    }
}
```

---

## 4.4 `ChecksumUtil.kt` - 체크섬 검증

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/util/ChecksumUtil.kt`

```kotlin
package com.placen.androiddevicepolicy.util

import java.io.File
import java.io.InputStream
import java.security.MessageDigest

/**
 * ChecksumUtil - SHA-256 체크섬 생성 및 검증 유틸리티
 */
object ChecksumUtil {

    /**
     * 파일의 SHA-256 체크섬을 계산합니다.
     *
     * @return 16진수(hex) 문자열로 된 SHA-256 해시
     */
    fun sha256(file: File): String {
        val digest = MessageDigest.getInstance("SHA-256")

        file.inputStream().use { stream ->
            val buffer = ByteArray(8192)
            var bytesRead: Int
            while (stream.read(buffer).also { bytesRead = it } != -1) {
                digest.update(buffer, 0, bytesRead)
            }
        }

        return digest.digest().joinToString("") { "%02x".format(it) }
    }

    /**
     * InputStream의 SHA-256 체크섬을 계산합니다.
     * 주의: 스트림이 소비됩니다.
     */
    fun sha256(inputStream: InputStream): String {
        val digest = MessageDigest.getInstance("SHA-256")

        val buffer = ByteArray(8192)
        var bytesRead: Int
        while (inputStream.read(buffer).also { bytesRead = it } != -1) {
            digest.update(buffer, 0, bytesRead)
        }

        return digest.digest().joinToString("") { "%02x".format(it) }
    }

    /**
     * 문자열의 SHA-256 체크섬을 계산합니다.
     */
    fun sha256(text: String): String {
        val digest = MessageDigest.getInstance("SHA-256")
        val hash = digest.digest(text.toByteArray(Charsets.UTF_8))
        return hash.joinToString("") { "%02x".format(it) }
    }

    /**
     * 체크섬을 비교합니다. (대소문자 무시)
     */
    fun verify(expected: String, actual: String): Boolean {
        return expected.equals(actual, ignoreCase = true)
    }
}
```

---

## 4.5 `InstallQueue.kt` - 설치 큐 관리

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/installer/InstallQueue.kt`

```kotlin
package com.placen.androiddevicepolicy.installer

import android.content.Context
import android.util.Log
import com.placen.androiddevicepolicy.policy.model.AppInstallInfo
import com.placen.androiddevicepolicy.receiver.InstallResultListener
import com.placen.androiddevicepolicy.receiver.InstallResultReceiver
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import java.util.LinkedList

/**
 * InstallQueue - 다중 APK 순차 설치 큐 관리자
 *
 * 여러 APK를 동시에 설치하면 충돌이 발생할 수 있으므로,
 * 큐에 넣고 하나씩 순차적으로 설치합니다.
 *
 * 사용법:
 *   val queue = InstallQueue(context)
 *   queue.enqueueAll(appInstallInfoList)
 *   queue.processQueue()
 */
class InstallQueue(private val context: Context) : InstallResultListener {

    companion object {
        private const val TAG = "InstallQueue"
    }

    private val downloader = ApkDownloader(context)
    private val installer = AppInstaller(context)
    private val queue = LinkedList<AppInstallInfo>()
    private val mutex = Mutex()
    private val scope = CoroutineScope(Dispatchers.IO + SupervisorJob())

    // 설치 상태
    private val _state = MutableStateFlow<QueueState>(QueueState.Idle)
    val state: StateFlow<QueueState> = _state

    // 설치 결과 기록
    private val results = mutableListOf<InstallResult>()

    init {
        InstallResultReceiver.addListener(this)
    }

    /**
     * 설치할 앱을 큐에 추가합니다.
     */
    suspend fun enqueue(appInfo: AppInstallInfo) {
        mutex.withLock {
            // 이미 최신 버전이 설치되어 있으면 건너뜀
            if (appInfo.versionCode != null && !installer.needsUpdate(appInfo.packageName, appInfo.versionCode.toLong())) {
                Log.d(TAG, "이미 최신 버전: ${appInfo.packageName}")
                return
            }

            queue.add(appInfo)
            Log.d(TAG, "큐에 추가: ${appInfo.packageName} (큐 크기: ${queue.size})")
        }
    }

    /**
     * 여러 앱을 한번에 큐에 추가합니다.
     */
    suspend fun enqueueAll(apps: List<AppInstallInfo>) {
        apps.forEach { enqueue(it) }
    }

    /**
     * 큐에 있는 앱들을 순차적으로 설치합니다.
     */
    suspend fun processQueue() {
        if (queue.isEmpty()) {
            Log.d(TAG, "설치할 앱이 없습니다.")
            return
        }

        _state.value = QueueState.Processing(0, queue.size)
        var processed = 0

        while (queue.isNotEmpty()) {
            val appInfo = mutex.withLock { queue.poll() } ?: break
            processed++

            _state.value = QueueState.Processing(processed, processed + queue.size)

            try {
                val success = downloadAndInstall(appInfo)
                results.add(InstallResult(appInfo.packageName, success))
            } catch (e: Exception) {
                Log.e(TAG, "설치 실패: ${appInfo.packageName}", e)
                results.add(InstallResult(appInfo.packageName, false, e.message))
            }
        }

        _state.value = QueueState.Complete(results.toList())
        Log.i(TAG, "설치 큐 처리 완료. 성공: ${results.count { it.success }}, 실패: ${results.count { !it.success }}")
    }

    /**
     * APK 다운로드 + 설치를 수행합니다.
     */
    private suspend fun downloadAndInstall(appInfo: AppInstallInfo): Boolean {
        Log.i(TAG, "다운로드 시작: ${appInfo.packageName} (${appInfo.apkUrl})")

        // 1. APK 다운로드
        val apkFile = downloader.download(
            url = appInfo.apkUrl,
            fileName = "${appInfo.packageName}.apk",
            expectedChecksum = appInfo.sha256Checksum,
            onProgress = { progress ->
                Log.d(TAG, "다운로드 진행: ${appInfo.packageName} ${(progress * 100).toInt()}%")
            }
        )

        if (apkFile == null) {
            Log.e(TAG, "APK 다운로드 실패: ${appInfo.packageName}")
            return false
        }

        // 2. APK 사일런트 설치
        val installResult = installer.installFromFile(apkFile, appInfo.packageName)

        // 3. 임시 파일 정리
        apkFile.delete()

        return installResult
    }

    /**
     * InstallResultReceiver로부터 설치 결과를 수신합니다.
     */
    override fun onInstallResult(packageName: String, success: Boolean, message: String) {
        Log.d(TAG, "설치 결과 수신: $packageName - ${if (success) "성공" else "실패: $message"}")
    }

    /**
     * 리소스를 해제합니다.
     */
    fun destroy() {
        InstallResultReceiver.removeListener(this)
        scope.cancel()
    }
}

/**
 * 설치 큐 상태
 */
sealed class QueueState {
    data object Idle : QueueState()
    data class Processing(val current: Int, val total: Int) : QueueState()
    data class Complete(val results: List<InstallResult>) : QueueState()
}

/**
 * 개별 앱 설치 결과
 */
data class InstallResult(
    val packageName: String,
    val success: Boolean,
    val errorMessage: String? = null,
)
```

---

## 4.6 `AppInstallService.kt` - 포그라운드 서비스

**경로:** `app/src/main/java/com/placen/androiddevicepolicy/service/AppInstallService.kt`

```kotlin
package com.placen.androiddevicepolicy.service

import android.app.Notification
import android.app.NotificationManager
import android.app.Service
import android.content.Context
import android.content.Intent
import android.os.IBinder
import android.util.Log
import androidx.core.app.NotificationCompat
import com.placen.androiddevicepolicy.DPCApplication
import com.placen.androiddevicepolicy.R
import com.placen.androiddevicepolicy.installer.ApkDownloader
import com.placen.androiddevicepolicy.installer.AppInstaller
import com.placen.androiddevicepolicy.util.Constants
import kotlinx.coroutines.*

/**
 * AppInstallService - APK 다운로드를 위한 포그라운드 서비스
 *
 * Android 8+에서 백그라운드 제한을 우회하기 위해
 * 대용량 APK 다운로드 시 포그라운드 서비스를 사용합니다.
 *
 * 사용법:
 *   val intent = Intent(context, AppInstallService::class.java).apply {
 *       putExtra(EXTRA_APK_URL, "https://...")
 *       putExtra(EXTRA_PACKAGE_NAME, "com.example.app")
 *   }
 *   context.startForegroundService(intent)
 */
class AppInstallService : Service() {

    companion object {
        private const val TAG = "AppInstallService"

        const val EXTRA_APK_URL = "extra_apk_url"
        const val EXTRA_PACKAGE_NAME = "extra_package_name"
        const val EXTRA_CHECKSUM = "extra_checksum"

        /**
         * 다운로드 + 설치 서비스를 시작합니다.
         */
        fun start(context: Context, apkUrl: String, packageName: String, checksum: String? = null) {
            val intent = Intent(context, AppInstallService::class.java).apply {
                putExtra(EXTRA_APK_URL, apkUrl)
                putExtra(EXTRA_PACKAGE_NAME, packageName)
                checksum?.let { putExtra(EXTRA_CHECKSUM, it) }
            }
            context.startForegroundService(intent)
        }
    }

    private val scope = CoroutineScope(Dispatchers.IO + SupervisorJob())
    private lateinit var downloader: ApkDownloader
    private lateinit var installer: AppInstaller

    override fun onCreate() {
        super.onCreate()
        downloader = ApkDownloader(this)
        installer = AppInstaller(this)
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val apkUrl = intent?.getStringExtra(EXTRA_APK_URL)
        val packageName = intent?.getStringExtra(EXTRA_PACKAGE_NAME)
        val checksum = intent?.getStringExtra(EXTRA_CHECKSUM)

        if (apkUrl == null || packageName == null) {
            Log.e(TAG, "필수 파라미터 누락")
            stopSelf()
            return START_NOT_STICKY
        }

        // 포그라운드 서비스 시작
        startForeground(Constants.INSTALL_NOTIFICATION_ID, createNotification(packageName, 0f))

        // 다운로드 + 설치 실행
        scope.launch {
            try {
                // 1. 다운로드
                val apkFile = downloader.download(
                    url = apkUrl,
                    fileName = "$packageName.apk",
                    expectedChecksum = checksum,
                    onProgress = { progress ->
                        updateNotification(packageName, progress)
                    }
                )

                if (apkFile != null) {
                    // 2. 설치
                    updateNotification(packageName, -1f) // 설치 중 표시
                    installer.installFromFile(apkFile, packageName)
                    apkFile.delete()
                    Log.i(TAG, "다운로드 + 설치 완료: $packageName")
                } else {
                    Log.e(TAG, "다운로드 실패: $packageName")
                }
            } catch (e: Exception) {
                Log.e(TAG, "서비스 오류", e)
            } finally {
                stopForeground(STOP_FOREGROUND_REMOVE)
                stopSelf()
            }
        }

        return START_NOT_STICKY
    }

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onDestroy() {
        super.onDestroy()
        scope.cancel()
    }

    /**
     * 알림을 생성합니다.
     */
    private fun createNotification(packageName: String, progress: Float): Notification {
        val builder = NotificationCompat.Builder(this, DPCApplication.CHANNEL_APP_INSTALL)
            .setSmallIcon(android.R.drawable.stat_sys_download)
            .setContentTitle("앱 설치")
            .setOngoing(true)
            .setPriority(NotificationCompat.PRIORITY_LOW)

        when {
            progress < 0 -> {
                builder.setContentText("$packageName 설치 중...")
                builder.setProgress(0, 0, true) // 불확정 진행률
            }
            progress < 1.0f -> {
                val percent = (progress * 100).toInt()
                builder.setContentText("$packageName 다운로드 중... $percent%")
                builder.setProgress(100, percent, false)
            }
            else -> {
                builder.setContentText("$packageName 설치 완료")
                builder.setProgress(0, 0, false)
            }
        }

        return builder.build()
    }

    /**
     * 진행률 알림을 업데이트합니다.
     */
    private fun updateNotification(packageName: String, progress: Float) {
        val manager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
        manager.notify(Constants.INSTALL_NOTIFICATION_ID, createNotification(packageName, progress))
    }
}
```

---

## 4.7 전체 설치 흐름

```
서버 또는 로컬 정책에서 설치할 앱 목록 수신
            │
            ▼
┌────────────────────────┐
│  InstallQueue.enqueue  │  앱 정보를 큐에 추가
│  (버전 확인 → 업데이트  │  이미 최신이면 건너뜀
│   필요 시에만 추가)     │
└────────────┬───────────┘
             │
             ▼
┌────────────────────────┐
│ InstallQueue.process   │  큐에서 하나씩 처리
│ Queue()                │
└────────────┬───────────┘
             │
             ▼
┌────────────────────────┐
│ ApkDownloader.download │  OkHttp로 APK 다운로드
│                        │  - 진행률 콜백
│ - 자동 재시도 (3회)     │  - SHA-256 체크섬 검증
│ - 타임아웃 300초        │
└────────────┬───────────┘
             │ 다운로드 성공
             ▼
┌────────────────────────┐
│ AppInstaller           │  PackageInstaller API로
│ .installFromFile()     │  사일런트 설치
│                        │
│ 1. SessionParams 생성  │  Device Owner 권한으로
│ 2. Session 생성        │  사용자 확인 불필요
│ 3. APK 데이터 쓰기     │
│ 4. commit()            │
└────────────┬───────────┘
             │
             ▼
┌────────────────────────┐
│ InstallResultReceiver  │  시스템이 설치 결과를
│ .onReceive()           │  BroadcastReceiver로 전달
│                        │
│ - STATUS_SUCCESS       │  성공/실패 로깅
│ - STATUS_FAILURE_*     │  서버에 결과 보고
└────────────────────────┘
```

---

## 4.8 에러 처리 및 복구 전략

### 다운로드 실패

| 상황 | 처리 |
|------|------|
| 네트워크 연결 없음 | WorkManager 제약 조건으로 자동 대기 |
| HTTP 4xx 에러 | 재시도 없이 실패 (잘못된 URL) |
| HTTP 5xx 에러 | 최대 3회 재시도 (서버 일시 장애) |
| 타임아웃 | 최대 3회 재시도 |
| 체크섬 불일치 | 파일 삭제 후 재다운로드 |
| 저장 공간 부족 | 캐시 정리 후 재시도 |

### 설치 실패

| STATUS 코드 | 의미 | 처리 |
|-------------|------|------|
| `STATUS_SUCCESS` | 설치 성공 | 캐시 파일 삭제, 서버에 성공 보고 |
| `STATUS_PENDING_USER_ACTION` | 사용자 확인 필요 | Device Owner 권한 확인 |
| `STATUS_FAILURE_BLOCKED` | 정책에 의해 차단 | 설치 차단 정책 확인 |
| `STATUS_FAILURE_INVALID` | APK 파일 손상 | 재다운로드 |
| `STATUS_FAILURE_CONFLICT` | 서명 불일치 | 기존 앱 제거 후 재설치 |
| `STATUS_FAILURE_STORAGE` | 저장 공간 부족 | 캐시 정리, 사용자에게 알림 |
| `STATUS_FAILURE_INCOMPATIBLE` | 기기 호환 불가 | 서버에 비호환 보고 |

---

## 완료 체크리스트

- [ ] `AppInstaller.kt` 구현 (installFromFile, installFromStream, uninstallApp)
- [ ] `InstallResultReceiver.kt` 구현 (모든 STATUS 코드 처리)
- [ ] `ApkDownloader.kt` 구현 (OkHttp, 진행률, 재시도, 체크섬)
- [ ] `ChecksumUtil.kt` 구현 (SHA-256)
- [ ] `InstallQueue.kt` 구현 (순차 설치, 상태 관리)
- [ ] `AppInstallService.kt` 구현 (포그라운드 서비스)
- [ ] AndroidManifest.xml에 InstallResultReceiver, AppInstallService 등록 확인
- [ ] 알림 채널(CHANNEL_APP_INSTALL) 생성 확인
- [ ] 에뮬레이터에서 사일런트 설치 테스트 (Device Owner 설정 후)
- [ ] 테스트 APK 다운로드 + 설치 + 결과 확인
- [ ] 앱 제거 테스트
- [ ] 설치 큐 테스트 (3개 이상 앱 순차 설치)
- [ ] 네트워크 끊김 시 재시도 동작 확인
- [ ] 체크섬 불일치 시 거부 동작 확인
- [ ] Git 커밋: "Phase 4: 사일런트 앱 설치 시스템 구현"

---

> **이전:** [Phase 3: 정책 관리 구현](./phase-3-policy-management.md)
> **다음:** [Phase 5: APK 호스팅 & QR 코드](./phase-5-apk-hosting-qr.md)
