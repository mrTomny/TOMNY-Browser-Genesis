<div align="center">
  <img src="assets/tomny-logo.png" width="136" alt="TOMNY Browser logo">
  <h1>TOMNY Browser — Genesis</h1>
  <p><strong>Браузер вашего пространства.</strong></p>
  <p>Русский · <a href="README.en.md">English</a></p>
  <p>Ваши профили. Ваши соединения. Ваши правила.</p>
  <p>
    <img src="https://img.shields.io/badge/Windows-x64-70529B?style=flat-square" alt="Windows x64">
    <img src="https://img.shields.io/badge/C%2B%2B-20-70529B?style=flat-square" alt="C++20">
    <img src="https://img.shields.io/badge/Chromium-158-C38C60?style=flat-square" alt="Chromium 158">
    <img src="https://img.shields.io/badge/Release-0.5.0-C38C60?style=flat-square" alt="Release 0.5.0">
    <img src="https://img.shields.io/badge/TOMNY%20CEF-0.2.0-C38C60?style=flat-square" alt="TOMNY CEF 0.2.0">
    <img src="https://img.shields.io/badge/Status-Public%20Release-70529B?style=flat-square" alt="Public Release">
  </p>
  <p><a href="#установка">Установка</a> · <a href="#возможности">Возможности</a> · <a href="#дорожная-карта">Дорожная карта</a> · <a href="#обратная-связь">Обратная связь</a></p>
  <p>
    <a href="https://github.com/mrTomny/TOMNY-Browser-Genesis/releases/download/0.5.0/Genesis_0.5.0_Setup.exe">
      <img src="https://img.shields.io/badge/%D0%A1%D0%9A%D0%90%D0%A7%D0%90%D0%A2%D0%AC-Windows%20x64-70529B?style=for-the-badge&logo=windows&logoColor=white" alt="Скачать Genesis">
    </a>
  </p>
  <p>
    <sub>Установщик: 0.5.0 • 303,5 Мб • Windows x64</sub>
  </p>
  <p>
    <img src="https://img.shields.io/github/downloads/mrTomny/TOMNY-Browser-Genesis/total?style=flat-square&color=70529B" alt="Downloads">
    <img src="https://img.shields.io/github/stars/mrTomny/TOMNY-Browser-Genesis?style=flat-square&color=C38C60" alt="Stars">
  </p>
</div>

---

**[Genesis 0.5.0](https://github.com/mrTomny/TOMNY-Browser-Genesis/releases/tag/0.5.0)** — публичный выпуск для Windows x64 на базе TOMNY CEF 0.2.0 и Chromium 158.0.8127.108.

## О проекте

Genesis — личный проект TOMNY Labs (название проектов, а не зарегистрированная компания). Это настраиваемый браузер для Windows, написанный на C++20 с использованием Chromium Embedded Framework. TOMNY CEF — собственная модификация CEF/Chromium, а не веб-движок, созданный с нуля.

Genesis объединяет независимые профили, управляемые сетевые маршруты, защиту и персонализируемый интерфейс.

## Возможности

| Компонент | Возможности Genesis 0.5.0 |
| --- | --- |
| Prism | Вкладки, история, закладки, Dual View, восстановление сессии, настраиваемое оформление и панель «Под рукой» |
| Профили | Независимые настройки, данные сайтов, профили «Кинотеатр» и «Инкогнито» |
| Сеть | Выбор физического адаптера по профилям, Network Matrix, DNS/DoH, VPN с sing-box или Xray; маршрутизация отдельных вкладок в поддерживаемом режиме |
| TOMNY Shields 0.3.2.1 | Сетевая и косметическая фильтрация, локальное обновление оригинальных списков AdGuard, проверка и сохранение последней рабочей базы |
| Пароли | Штатный механизм Chromium для сохранения и автозаполнения с интерфейсом Genesis |
| Уведомления | Карточки сайтов в стиле Genesis и управление разрешениями |
| Prism Audio | Независимый аудиовыход профилей, громкость и управление звуком вкладок |
| Ресурсы | Диспетчер задач, мониторинг ЦП, ОЗУ и сети, Smart Discard |
| Загрузки | Выбор места сохранения, управление передачами и поддерживаемые варианты маршрутизации |
| Медиа | H.264/AAC через системные декодеры Windows в поддерживаемых конфигурациях; WebM |

VPN действует только в пределах браузера и не заменяет общесистемный VPN. Для использования требуется своя совместимая подписка. Shields не гарантирует удаление всей рекламы или защиту от всех угроз.

## Установка

1. Скачайте [Genesis_0.5.0_Setup.exe](https://github.com/mrTomny/TOMNY-Browser-Genesis/releases/download/0.5.0/Genesis_0.5.0_Setup.exe) (303,5 Мб).
2. Установите браузер и запустите Genesis через созданный ярлык. При первом запуске откроется менеджер профилей.
3. Для Shields откройте настройки, разрешите загрузку списков и включите защиту. Для VPN установите нужное ядро и добавьте собственную подписку.

Путь новой установки по умолчанию: `C:\Program Files\TOMNY Browser Genesis`. Данные профилей хранятся отдельно в `%LOCALAPPDATA%\TOMNY Labs\TOMNY Browser Genesis`. При обновлении существующий путь установки сохраняется.

SHA-256: `2588D503CA2C610554C51C8776D1BA95036A7B9C194B08C64B534AEC16C99F17`.

Установщик проверен на чистой Windows Sandbox; обновление с сохранением профиля отдельно проверено на рабочем компьютере автора. Поддержка Linux, macOS и ARM64 не заявлена. Установщик не имеет цифровой подписи издателя.

## Известные ограничения

- После первого переключения DNS в режиме PRISM после установки или обновления иногда требуется перезапуск браузера. При проблеме проверьте актуальность VPN-ядер.
- При активной системной политике прокси Genesis использует режим совместимости Chromium. В нём доступен DoH профиля; собственный DNS по IP и маршрутизация DNS отдельных вкладок недоступны.
- Для прямого обновления списков Shields необходимы системный DNS и обычный сетевой маршрут. Защищённые маршруты не обходятся; устаревшие списки сохраняются до успешного обновления.
- Совместимость с магазинами расширений и полная матрица платформ остаются в планах. Не отключайте защиту Windows ради обхода предупреждений.

## Дорожная карта

Следующие этапы: исправления первого переключения DNS, обновления Shields через выбранный маршрут, стабилизация, расширения Chromium и дальнейшее развитие Genesis. [Подробная карта проекта](ROADMAP.md) · [История изменений](CHANGELOG.md). Сроки и состав будущих выпусков могут меняться.

## Технологии и лицензии

C++20, Win32, TOMNY CEF 0.2.0 / Chromium 158, HTML/CSS/JavaScript, MSVC, CMake, Ninja, Windows Core Audio, sing-box, Xray, Node.js и PowerShell.

Genesis распространяется бесплатно с закрытыми собственными исходниками. [TOMNY CEF 0.2.0](https://github.com/mrTomny/TOMNY-CEF/releases/tag/v0.2.0) опубликован отдельно. Уведомления о лицензиях сторонних компонентов и соответствующий исходный код FFmpeg входят в установщик. Оригинальные [списки AdGuard](https://github.com/AdguardTeam/AdguardFilters) загружаются пользователем локально и не включены в установщик.

## Обратная связь

[Issues](https://github.com/mrTomny/TOMNY-Browser-Genesis/issues) · [FAQ](FAQ.md) · [SECURITY](SECURITY.md). В отчёте об ошибке указывайте версию Genesis, Windows, шаги воспроизведения и фактический результат. Не прикладывайте пароли, cookies, токены или ссылки VPN-подписок.

## Поддержать проект

[Добровольная поддержка TOMNY Labs на Boosty](https://boosty.to/tomnylabs).

## Благодарности

Особая благодарность [Common Network](https://t.me/CommonNetwork) за возможность испытать VPN-клиент в реальных условиях. Это благодарность за тестирование, а не заявление об официальном партнёрстве.

---

<div align="center"><strong>TOMNY Labs</strong><br>Ваш браузер. Ваше пространство. Ваши правила.</div>
