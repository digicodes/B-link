<p align="center"><a href="README.md">English</a> &nbsp; · &nbsp; <a href="README.tr.md">Türkçe</a> &nbsp; · &nbsp; <strong>Русский</strong></p>

<p align="center">
  <img src="assets/cover-ru.png" alt="B-link от DigiCodes · Обход DPI в Windows · Один EXE, семь режимов Gate, три языка" width="100%">
</p>

<p align="center">
  <a href="https://github.com/digicodes/B-link/releases/latest/download/B-link-Windows-x64.zip"><img src="assets/download-ru.png" width="263" alt="Скачать B-link для Windows x64"></a>
</p>
<p align="center">
  <a href="https://github.com/digicodes/B-link/releases/latest">О выпуске</a> &nbsp; · &nbsp;
  <a href="https://github.com/digicodes/B-link/releases/latest/download/SHA256SUMS.txt">SHA-256</a> &nbsp; · &nbsp;
  <a href="https://buymeacoffee.com/digicodes">Поддержать проект</a>
</p>

<p align="center"><a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/B-link-Windows-x86.zip"><strong>Windows 32-bit</strong></a> &nbsp; · &nbsp; <a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/B-link-Linux-amd64-Beta.deb"><strong>Linux 64-bit · Бета</strong></a> &nbsp; · &nbsp; <a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/SHA256SUMS-additional.txt">SHA-256</a></p>

**B-link** помогает подобрать настройки для обхода ограничений, если провайдер фильтрует трафик с помощью глубокого анализа пакетов (DPI). Выберите режим **Gate** и нажмите **ВКЛЮЧИТЬ**. Приложение работает на вашем компьютере, не скрывает IP-адрес и не создаёт VPN-туннель.

## Бета-версия Linux

Пакет для 64-битных систем Debian/Ubuntu использует другой механизм. Номера Gate не соответствуют режимам Windows. Обрабатывается локальный TCP-веб-трафик на портах 80 и 443. UDP и голосовая связь Discord не поддерживаются. Семь режимов, локальное HTTP-соединение и очистка правил проверены в виртуальной машине. **Работа в реальных сетях и различных дистрибутивах пока не подтверждена.**

Установите скачанный файл командой `sudo apt install ./B-link-Linux-amd64-Beta.deb` и запустите B-link из меню приложений. Необходимы графический агент PolicyKit и совместимое ядро Linux. [Описание выпуска](https://github.com/digicodes/B-link/releases/tag/v1.4.5)

## Первый запуск

Вам понадобятся **32- или 64-разрядная Windows**, **.NET Framework 4.8** и права администратора. B-link бесплатен и не требует установки.

1. Распакуйте ZIP для вашей версии Windows, запустите **B-link.exe** и подтвердите запрос прав администратора.
2. Нажмите на код языка в правом верхнем углу и выберите **Русский**. Для начала выберите **Gate 1** и нажмите **ВКЛЮЧИТЬ**.
3. Когда панель станет зелёной, заново откройте нужный сайт или приложение. Чтобы сменить режим, нажмите **ВЫКЛЮЧИТЬ**, выберите другой **Gate** и снова нажмите **ВКЛЮЧИТЬ**.

<p align="center">
  <img src="assets/ru-off.png" width="44%" alt="B-link выключен, выбран Gate 1"> &nbsp;
  <img src="assets/ru-on.png" width="44%" alt="B-link включён, видны таймер и кнопка выключения">
</p>

Зелёный цвет означает, что локальный механизм запущен. Проверьте доступ к нужному сервису в браузере или приложении. B-link запоминает выбранный язык и режим Gate.

## Замедление YouTube в России и подключение к Discord

Если YouTube открывается, проверьте, запускается ли видео и не прерывается ли воспроизведение. В Discord отдельно проверьте подключение к голосовому каналу. Даже если чат работает, со звуком могут возникнуть проблемы.

По данным [отчёта OONI и RKS Global за 2024 год](https://ooni.org/post/2024-russia-report/#social-networks-and-youtube), доступность YouTube в России зависела от сети. Режимы Gate для Windows подбирались для сетей в Турции. **Работа B-link в российских сетях пока не проверена.** Результат зависит от того, как провайдер фильтрует трафик.

## Частые вопросы

<details>
<summary><strong>Чем B-link отличается от VPN?</strong></summary>

Gate — это набор локальных настроек. Выбор режима не меняет страну подключения. B-link не направляет трафик через удалённый VPN-сервер, не скрывает ваш IP-адрес и не добавляет шифрование.

</details>

<details>
<summary><strong>Почему нельзя выбрать другой Gate?</strong></summary>

Сначала нажмите **ВЫКЛЮЧИТЬ**. Затем нажмите на номер Gate под цветной панелью, чтобы открыть список. Включать и выключать B-link можно и через значок в области уведомлений Windows.

</details>

<details>
<summary><strong>Куда распаковываются файлы?</strong></summary>

В архиве находится только **B-link.exe**. При нажатии на **ВКЛЮЧИТЬ** приложение извлекает сетевые компоненты в `%LOCALAPPDATA%\B-link\Runtime`. Права администратора нужны для запуска сетевого драйвера. При остановке B-link удаляет временные файлы. Если файл занят, удаление переносится на следующую перезагрузку Windows.

</details>

## Обратная связь и поддержка

В [сообщении о проблеме](https://github.com/digicodes/B-link/issues/new) укажите версию Windows, номер Gate, название сервиса и результат. Например, «Windows 11, Gate 2. YouTube открывается, но видео не запускаются».

Если B-link вам помог, вы можете [поддержать DigiCodes на Buy Me a Coffee](https://buymeacoffee.com/digicodes) или поставить звезду репозиторию.

---

**[DigiCodes](https://github.com/digicodes) · Компоненты и лицензии**  
B-link использует [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) и [WinDivert](https://github.com/basil00/WinDivert). См. [уведомления о сторонних компонентах](THIRD-PARTY-NOTICES.txt). Чтобы сохранить исходный код панели и лицензии, щёлкните правой кнопкой мыши по значку B-link в области уведомлений и выберите **Лицензии и исходный код**.
