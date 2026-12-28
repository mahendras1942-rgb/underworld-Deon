UNDERWORLD: THE ASH GATE — ANDROID PROJECT

या ZIP मध्ये:
- app/src/main/assets/index.html : पूर्ण गेम
- MainActivity.java : Android WebView launcher
- Gradle Android Studio project files

APK बनवण्याची पद्धत:
1. ZIP extract करा.
2. Android Studio उघडा.
3. Open निवडा आणि UnderworldAndroidProject फोल्डर निवडा.
4. Gradle Sync पूर्ण होऊ द्या. Android SDK Platform 35 आणि JDK 17 उपलब्ध असू द्या.
5. Build > Build Bundle(s) / APK(s) > Build APK(s) निवडा.
6. APK app/build/outputs/apk/debug/app-debug.apk येथे मिळेल.

महत्त्वाचे:
- Three.js आणि post-processing modules सध्या jsDelivr CDN वरून लोड होतात.
- गेम पहिल्यांदा सुरू करताना इंटरनेट आवश्यक आहे.
- हा Android Studio source project आहे; compiled APK नाही.
- वेगवेगळ्या Android devices वर performance तपासा.


MOBILE-ONLY APK BUILD (GitHub Actions):
1. GitHub account मध्ये नवीन Public किंवा Private repository तयार करा.
2. या ZIP मधील सर्व फाइल्स repository च्या root मध्ये upload करा (ZIP स्वतः upload करू नका; आधी Extract करणे आवश्यक).
3. .github/workflows/build-apk.yml फाइलसुद्धा upload झालेली आहे याची खात्री करा.
4. Repository > Actions > Build Underworld Android APK > Run workflow.
5. Build पूर्ण झाल्यावर workflow run मधील Artifacts विभागातून Underworld-Ash-Gate-debug-apk.zip डाउनलोड करा.
6. ZIP extract करून app-debug.apk मोबाईलवर install करा.
