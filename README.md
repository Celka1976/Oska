# just desctop · Manjaro ARM 0.5.0

Тестовая консольная сборка для Android ARM64. APK содержит отдельный ARM64 QEMU, ядро и загрузчик. Пользовательская система загружается из Manjaro ARM Minimal, а изменения записываются в отдельный постоянный QCOW2.

Для первого запуска нужны APK и `Manjaro-ARM-Minimal.qcow2`. В приложении нажмите «Выбрать диск», выберите QCOW2, затем выберите 1, 1,5 или 2 ГБ ОЗУ и нажмите «Запустить». Импорт проверяет SHA‑256. После успешного импорта исходный файл загрузки можно убрать, чтобы не хранить две копии.

QEMU настроен на виртуальный Ethernet с NAT. На телефоне доступ к обычным сайтам ещё не подтверждён. Графическая среда Manjaro в эту сборку не входит.

В облачном QEMU проверены загрузка Manjaro ARM до мастера «Finish Manjaro ARM Install» и сохранение файла между двумя запусками. Интерфейс терминала и настройки ОЗУ и шарнира проверены в Chromium. Запуск Android-движка на Fold8 ещё не проверен.

Диск подготовлен из [Manjaro ARM Generic EFI Minimal 20261012](https://github.com/manjaro-arm/generic-efi-images/releases/tag/20261012). Для совместимости с QEMU Virt используется [ядро Debian ARM64 6.12](https://deb.debian.org/debian/dists/trixie/main/installer-arm64/current/images/netboot/debian-installer/arm64/) с загрузочным скриптом, который монтирует диск Manjaro. Android QEMU собран из [пакетов Termux](https://github.com/termux/termux-packages/tree/master/packages/qemu-system-aarch64-headless) версии 11.1.4.
