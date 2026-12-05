DroneX — сборка Windows-приложения с телефона

1. Распакуйте этот ZIP на телефоне.
2. Откройте https://github.com и войдите в аккаунт.
3. Нажмите + -> New repository. Название: DroneX. Выберите Public или Private. Нажмите Create repository.
4. В репозитории нажмите Add file -> Upload files.
5. Загрузите ВСЁ содержимое папки DroneX-Windows, включая папку .github.
   Важно: файл build-windows.yml должен оказаться по пути .github/workflows/build-windows.yml.
6. Нажмите Commit changes.
7. Откройте вкладку Actions -> Build DroneX for Windows.
8. Нажмите Run workflow -> Run workflow.
9. Дождитесь зелёной галочки у запуска сборки.
10. Откройте завершённый запуск и скачайте артефакт DroneX-Windows внизу страницы.
11. Распакуйте скачанный ZIP. Внутри будет DroneX-Windows.exe. Это файл для Windows, не для Android.

Примечание: исходная игра подключает Three.js с CDN cdnjs.cloudflare.com, поэтому для загрузки библиотеки при запуске приложения понадобится интернет.
