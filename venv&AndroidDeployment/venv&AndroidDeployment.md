# Android Deployment (PySide6)

## 1. Create Python Virtual Environment
Create a virtual environment for normal Python development.
```bash
python -m venv .venv
source .venv/bin/activate
```
<br>

## 2. Create Android Build Virtual Environment
Create and activate a separate virtual environment for Android deployment.
```bash
python -m venv ~/android-build-venv
source ~/android-build-venv/bin/activate
```
<br>

## 3. Android App Deployment
Build and deploy the PySide6 Android application.
```bash
pyside6-android-deploy \
--name test01 \
--wheel-pyside=/home/kali/pyside-setup/dist_android/pyside6-6.12.0-6.12.0-cp310-abi3-android_aarch64.whl \
--wheel-shiboken=/home/kali/pyside-setup/dist_android/shiboken6-6.12.0-6.12.0-cp310-abi3-android_aarch64.whl \
--sdk-path=/home/kali/Android/Sdk \
--ndk-path=/home/kali/Android/Sdk/ndk/28.2.13676358 \
--keep-deployment-files
```
<br>

## 4. Update Android App
Rebuild the Android application after making code changes.

```bash
buildozer android debug
```
<br>

## 5. Install / Update App Directly on Android
Run the following command on your Linux machine to install or update the APK without uninstalling the existing app.
```bash
adb install -r test01-0.1-arm64-v8a-debug.apk
```
<br>

## 6. Android Debugging & Logs

### Step 1: Check Connected Android Device
```bash
adb devices
```

### Step 2: Clear Previous Logs
```bash
adb logcat -c
```

### Step 3: Capture Android Logs
Run the following command and reproduce the error in your Android app.
```bash
adb logcat -v time > ~/Desktop/app_error.txt
```

Press `Ctrl + C` after reproducing the error to stop log capture.

### Step 4: Filter Important Errors
```bash
grep -iE "FATAL EXCEPTION|Traceback|Python|Qt|pyside|dlopen|AndroidRuntime|SIGABRT|libc" ~/Desktop/app_error.txt
```

### Step 5: View Complete Error Logs
```bash
cat ~/Desktop/app_error.txt
```

**Note:** The filtered output helps identify important Android, Python and PySide6 errors.









