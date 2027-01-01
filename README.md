# Solanki FF Items

Starter Android WebView project.

## App details
- App name: Solanki FF Items
- Application ID: `com.solanki.ffitems`
- Version: `1.0` (`versionCode 1`)
- Minimum Android API: 24
- Compile/target SDK: 35
- Language: Java
- Interface: HTML/CSS/JavaScript inside Android WebView

## 1. Open and build
1. Install Android Studio and Android SDK Platform 35.
2. Open this folder in Android Studio.
3. Use JDK 17.
4. Let Gradle sync.
5. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Debug APK output: `app/build/outputs/apk/debug/app-debug.apk`.

For a release APK, use Build > Generate Signed Bundle / APK and create a keystore.
Keep the keystore and passwords private. Do not commit them to GitHub.

## 2. Configure GitHub
1. Create a public repository named `SolankiFFItems`.
2. Replace `YOUR_GITHUB_USERNAME` in:
   - `app/src/main/java/com/solanki/ffitems/MainActivity.java`
   - `app/src/main/assets/app.js`
3. Push this project to the repository's `main` branch.
4. In repository Settings > Pages, choose GitHub Actions as the publishing source.
5. Add a Pages workflow or publish the contents of `site/` (see below).

## 3. GitHub Pages website
The app currently shows its bundled local page until the placeholder URL in
MainActivity.java is replaced. To use GitHub Pages, publish your website to:
`https://YOUR_GITHUB_USERNAME.github.io/SolankiFFItems/`
Then replace WEBSITE_URL and the allowed host in MainActivity.java.

The starter HTML is under `app/src/main/assets/`. You can copy your website
files into a `site/` folder and publish that folder with a Pages workflow.

## 4. GitHub Releases
The included workflow builds a debug APK and stores it as a workflow artifact.
When you push a tag such as `v1.0.0`, it also attaches the APK to a GitHub Release.

Important: the workflow currently publishes a DEBUG-signed APK for demonstration.
For public distribution, configure a protected release-signing keystore in GitHub
Actions secrets and update the workflow to build a signed release APK. Never
upload your private keystore or passwords to a public repository.

## 5. Version updates
For each update, increase `versionCode` in `app/build.gradle`.
Example:
- first build: versionCode 1, versionName '1.0'
- second build: versionCode 2, versionName '1.1'

Keep the same applicationId and signing key for seamless updates.

## 6. Security notes
- Only load trusted HTTPS pages.
- Do not add JavaScript bridges unless absolutely required and carefully reviewed.
- Never put GitHub tokens, signing passwords, or private keys in HTML/JavaScript.
- The current GitHub workflow is a starter build pipeline, not a production signing setup.

## 7. GitHub Pages automation
A second workflow, `.github/workflows/pages.yml`, automatically publishes the
`site/` directory whenever you push to `main`. In repository Settings > Pages,
set the source to **GitHub Actions**. After the first successful run, the site
will be available at `https://YOUR_GITHUB_USERNAME.github.io/SolankiFFItems/`.
Keep `site/` and the app's bundled `assets/` in sync when changing the starter UI.
