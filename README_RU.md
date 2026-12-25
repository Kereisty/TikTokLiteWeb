# TikTok Lite Web — проект Android

Это оболочка Android WebView для официального сайта https://www.tiktok.com/. Это не мод TikTok и не обходит ограничения региона или требования самого сервиса.

## Получение APK без установки Gradle и Android SDK на компьютер

1. Создай репозиторий на GitHub и загрузи в него содержимое этой папки.
2. Открой вкладку **Actions**.
3. Выбери **Build Android APK** и нажми **Run workflow**.
4. После завершения открой запуск сборки и скачай artifact **TikTokLiteWeb-debug-apk**. Внутри будет `app-debug.apk`.

GitHub Actions автоматически установит Java, Gradle и Android SDK на облачном runner и сохранит APK как artifact.

Ограничения: TikTok может не поддерживать вход или часть функций в WebView; доступность зависит от сети, региона и правил TikTok. Приложение не отключает серверные требования обновления.
