ГОК: СМЕНА v22 — Сборка в APK

В песочнице нет установленного Android SDK / Gradle, поэтому готовый бинарник .apk собрать напрямую нельзя.
В этом архиве уже лежит полный готовый Android-проект (WebView + IndexedDB + localStorage + полноэкранный режим) с игрой внутри.

Вариант 1 — Собрать APK в GitHub Actions (без ПК и без Android Studio):
1. Создай репозиторий на GitHub и залей содержимое архива.
2. Зайди во вкладку Actions -> Build Android APK -> Run workflow.
3. Скачай готовый gok-smena-v22-apk из Artifacts.

Вариант 2 — Через Capacitor / Cordova / WebIntoApk:
- Возьми index.html из корня архива (или из android/app/src/main/assets/index.html).
- В Capacitor: npx cap add android && npx cap copy && cd android && ./gradlew assembleDebug
