---
title: Ваше устройство умеет многое. Раскройте его возможности.
eyebrow: Скачать Entropy
secondary:
  label: Посмотреть исходный код
flow:
  os_label: Операционная система
  installation_label: Установка и запуск
  loading: Ищем последний релиз на GitHub…
  ready: Последний релиз · Версия {version} · {architecture} · {size}
  unavailable: В этом релизе нет подходящей сборки для {platform}. Посмотрите все файлы на GitHub.
  error: Не удалось получить данные о релизе. Откройте релизы на GitHub
  unknown: Поддерживаемая настольная ОС не определена. Выберите её выше или откройте все релизы.
  detected: "Определено: {platform}"
  selected: "Выбрано: {platform}"
  action_loading: Открыть GitHub Releases
  action_releases: Посмотреть все релизы
  release_notes: Что нового
  noscript: JavaScript недоступен, поэтому автоматическое определение системы отключено. Выберите сборку на GitHub Releases.
platforms:
  - id: linux
    name: Linux
    build_title: Entropy для Linux
    architecture: x86_64
    action_label: Скачать AppImage
    variant_label: Формат пакета
    variants:
      - id: appimage
        name: AppImage · портативный
        action_label: Скачать AppImage
        instruction: Скачайте AppImage, сделайте файл исполняемым командой ниже и запустите его. Если устройство не определяется, установите подходящие правила udev для Vial/HID-устройства и переподключите его.
        command: chmod +x entropy-*.AppImage
      - id: deb
        name: DEB · Debian / Ubuntu
        action_label: Скачать DEB
        instruction: Установите DEB через пакетный менеджер своего дистрибутива, затем запустите Entropy из меню приложений. Правила udev входят в пакет; после установки переподключите устройство.
      - id: rpm
        name: RPM · Fedora / openSUSE
        action_label: Скачать RPM
        instruction: Установите RPM через пакетный менеджер своего дистрибутива, затем запустите Entropy из меню приложений. Правила udev входят в пакет; после установки переподключите устройство.
      - id: arch
        name: Arch · pkg.tar.zst
        action_label: Скачать пакет Arch
        instruction: Установите скачанный пакет через pacman, затем запустите Entropy из меню приложений. Правила udev входят в пакет; после установки переподключите устройство.
  - id: windows
    name: Windows
    build_title: Entropy для Windows
    architecture: x86_64
    action_label: Скачать EXE
    instruction: Скачайте и запустите портативный EXE-файл. Поскольку сборка не подписана, Windows SmartScreen может запросить подтверждение.
  - id: macos
    name: macOS
    build_title: Entropy для macOS
    action_label: Скачать DMG
    variant_label: Процессор Mac
    variants:
      - id: arm64
        name: Apple Silicon · arm64
      - id: x86_64
        name: Intel · x86_64
    instruction: |-
      **Homebrew:** установите Entropy из репозитория Ergohaven. Homebrew выберет сборку для вашего Mac.

      `brew install --cask ergohaven/tap/entropy`

      **Установка из DMG вручную:**

      1. Скачайте и откройте DMG для своего Mac.
      2. Перетащите Entropy.app на значок Applications, извлеките образ и запустите Entropy из папки «Программы».
      3. Если macOS блокирует запуск, откройте **«Системные настройки → Конфиденциальность и безопасность → Всё равно открыть» (Open Anyway)** и подтвердите запуск.

      **Экспандер текста:** разрешите «Универсальный доступ» и «Мониторинг ввода», затем завершите Entropy через ⌘Q и откройте заново.

      **Обновление:** закройте Entropy через ⌘Q. При ручной установке замените приложение новой копией из DMG. Уже выданные разрешения не удаляйте. Если Entropy установлен через Homebrew, выполните:

      `brew upgrade --cask ergohaven/tap/entropy`

      Приложение подписано собственным сертификатом проекта, но не нотарифицировано Apple.
  - id: other
    name: Другая / не знаю
    build_title: Все сборки Entropy
    action_label: Посмотреть все релизы
    instruction: Откройте GitHub Releases и выберите файл для своей системы.
---

Выберите сборку, подключите Vial-совместимое устройство и начните с раскладки, которая уже хранится в его прошивке. Без аккаунта, облака и привязки к производителю.
