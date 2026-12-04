BishnuLinks Android companion (Android 10+). Source project, not a compiled APK.
GitHub: create a private repository, upload all extracted contents including .github/workflows/build.yml (use git or create that workflow file explicitly in GitHub). Open Actions > Build BishnuLinks APK > Run workflow. Download BishnuLinks-APK artifact, unzip and install app-debug.apk. Each runner may use a new debug signing key, requiring uninstall before updating.
Alternatively open this folder in Android Studio, use JDK 17 and Gradle 8.9, install Android SDK 35, then Build > Generate App Bundles or APKs > Generate APKs. If needed select local Gradle 8.9 in settings; no wrapper included.
Start existing PC BishnuLinks. On same private Wi-Fi, enter PC IPv4 address displayed by desktop, connect, enter pairing key. Files use Android picker and Downloads folder. Keep desktop running. Reserve PC IP in router for persistence. HTTP is not encrypted; use only trusted Wi-Fi. No internet needed at runtime. Build and physical device tests have not been performed here.

Compatibility: existing LocalLink protocol and desktop storage are retained. Android package ID is unchanged.
