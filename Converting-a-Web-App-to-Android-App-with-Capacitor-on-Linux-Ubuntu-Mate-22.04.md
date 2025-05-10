## 1. Install Node.js and npm
First, install Node.js and npm which are required for Capacitor.

## 2. Install Android Studio and SDK
Install Android Studio which includes the Android SDK needed for development.

## 3. Add or Modify Environment Variables in /home/user/.bashrc
```bash
export ANDROID_SDK_ROOT=/home/abczezeze/Android/Sdk
export JAVA_HOME=/lib/jvm/java-1.21.0-openjdk-amd64
export PATH=$PATH:$ANDROID_SDK_ROOT/cmdline-tools/latest/bin:$JAVA_HOME/bin

export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
export CAPACITOR_ANDROID_STUDIO_PATH="/opt/android-studio/bin/studio.sh"
```

Then logout and login again to apply these changes before proceeding.

## 4. Create a Capacitor Project
```bash
# Create a folder for your project and navigate into it
mkdir my-threejs-game && cd my-threejs-game

# Create package.json file
npm init -y

# Install Capacitor Core and CLI
npm install @capacitor/core @capacitor/cli

# Initialize Capacitor in the project
npx cap init "MyThreeJSGame" "com.yourdomain.mythreejsgame" --web-dir="dist"

# Install Capacitor Android platform
npm install @capacitor/android

# Copy your web game files to the dist folder
# Copy your web files to dist/
```

## 5. Customize Capacitor Settings
Edit the capacitor.config.json file to set app orientation to "landscape" or "portrait" as needed.

## 6. Create Android Project
```bash
# Generate Android project from your web app
npx cap add android
```

## 7. Run Project Through Android Studio
Run the project through Android Studio which will automatically handle compatibility issues:
```bash
npx cap open android
```

## 8. Configure Gradle Build Environment Variables
In Android Studio, go to: File > Settings > Build, Execution, Deployment > Build Tools > Gradle and ensure environment variables match.

## 9. Build Using Android Studio's Gradle
For testing: Build App Bundle / APK

For Google Play publishing: Build > Generate Signed Bundle / APK
(As of May 2025, Google Play requires API 34 or higher)

## 10. For Future App Updates
Modify three build.gradle files in Android Studio:
1. /android/build.gradle
2. /android/app/build.gradle
3. /android/capacitor-cordova-android-plugins/build.gradle

Update versionCode and versionName when needed.

To update API versions, look for:
minSdkVersion, compileSdkVersion, targetSdkVersion

These can be edited in:
- /android/variables.gradle
- /node_modules/@capacitor/android/capacitor/build.gradle
- /android/capacitor-cordova-android-plugins/build.gradle
- /android/capacitor-cordova-android-plugins/cordova.variables.gradle

# Creating Icons in Android Studio
1. Run `npx cap open android`
2. Right-click on the "app" folder (in the Project explorer) > New > Image Asset
3. In the Asset Studio window:
   - Select "Launcher Icons (Adaptive and Legacy)" from Icon Type
   - Click the Path button to select your image file
   - Select "Background Layer" if you want to change the background color
   - Click "Next" and then "Finish"
4. Android Studio will automatically generate icons in all required sizes and replace the existing files