# nBundle 1.0 · by ny1u

<p align="center">
  <a href="https://github.com/ny1u/nBridge"><img src="images/link-nBridge.svg" alt="nBridge" width="158" height="44"></a>
  <a href="https://github.com/ny1u/nCorpus"><img src="images/link-nCorpus.svg" alt="nCorpus" width="158" height="44"></a>
  <a href="https://github.com/ny1u/nErosion"><img src="images/link-nErosion.svg" alt="nErosion" width="158" height="44"></a>
  <a href="https://github.com/ny1u/nAmp"><img src="images/link-nAmp.svg" alt="nAmp" width="158" height="44"></a>
</p>

![nBundle 1.0](images/nBundle-1.0.png)

Четыре бесплатных VST3-плагина с открытым кодом от ny1u. Захват звука, резонаторы, шумовая модуляция и усилители в едином интерфейсном стиле.

[English](README.md) · [GitHub Release](https://github.com/ny1u/nBundle/releases/tag/v1.0.0)

[Windows EXE](https://github.com/ny1u/nBundle/releases/download/v1.0.0/nBundle-1.0-Windows-Installers.zip) · [Windows manual](https://github.com/ny1u/nBundle/releases/download/v1.0.0/nBundle-1.0-Windows-Manual.zip) · [Mac PKG](https://github.com/ny1u/nBundle/releases/download/v1.0.0/nBundle-1.0-macOS-AppleSilicon-Installers.zip) · [Mac manual](https://github.com/ny1u/nBundle/releases/download/v1.0.0/nBundle-1.0-macOS-AppleSilicon-Manual.zip)

В каждом ZIP четыре отдельных пакета. Установите только нужные. Для nBridge AU выберите PKG.

## nBridge 1.0

Захватывает звук системы или отдельного приложения прямо в DAW. Выберите устройство или приложение, запустите захват и выставьте Input Gain по индикатору. Направьте выход плагина на дорожку записи. В Media Tools можно импортировать аудио по поддерживаемой ссылке или извлечь MP3 из видео с битрейтом от 128 до 320 кбит/с.

[GitHub](https://github.com/ny1u/nBridge) · [Release 1.0](https://github.com/ny1u/nBridge/releases/tag/v1.0.0)

<img src="images/nBridge.png" width="320" alt="nBridge">


## nCorpus 1.0

Превращает короткий удар в звон, струну или гул трубы. Семь моделей — Beam, Marimba, String, Membrane, Plate, Pipe и Tube — откликаются на входящий звук. Tune задаёт высоту, Decay управляет затуханием, Dry/Wet возвращает исходную атаку. При поддержке хостом резонатор можно настраивать MIDI-нотами.

[GitHub](https://github.com/ny1u/nCorpus) · [Release 1.0](https://github.com/ny1u/nCorpus/releases/tag/v1.0.0)

<img src="images/nCorpus.png" width="480" alt="nCorpus">


## nErosion 1.0

Добавляет звуку зернистость, от лёгкого шороха до цифрового скрежета. Модуляция короткой задержки меняет фактуру исходного сигнала. На поле XY двигайтесь по горизонтали для выбора частоты и по вертикали для изменения Amount. Noise Blend плавно переводит модуляцию от синусоиды к шуму, а Stereo разводит обработку каналов.

[GitHub](https://github.com/ny1u/nErosion) · [Release 1.0](https://github.com/ny1u/nErosion/releases/tag/v1.0.0)

<img src="images/nErosion.png" width="480" alt="nErosion">


## nAmp 1.0

Семь моделей усилителей для чистого звука, насыщения и перегруза. Выберите Clean, Boost, Blues, Rock, Lead, Heavy или Bass. Настройте Gain и Volume, затем подберите баланс трёх полос эквалайзера и Presence. В режиме Dual каналы обрабатываются раздельно. Dry/Wet позволяет подмешать чистый сигнал.

[GitHub](https://github.com/ny1u/nAmp) · [Release 1.0](https://github.com/ny1u/nAmp/releases/tag/v1.0)

<img src="images/nAmp.png" width="480" alt="nAmp">


## Установка

Windows 10 2004+ или 11 x64 и 64-битный VST3-хост. На Apple Silicon нужен нативный хост и macOS 14+ для всего набора. Три эффекта работают с macOS 12. Сборок для Intel Mac нет.

1. Закройте DAW. Сохраните копии проектов и прежних плагинов вне папок сканирования.
2. Запустите EXE или PKG. Для ручной установки вместо этого распакуйте ZIP и скопируйте папку .vst3 целиком в C:\Program Files\Common Files\VST3 на Windows или ~/Library/Audio/Plug-Ins/VST3 на Mac.
3. Для Logic выберите AU в PKG. Если в архиве есть .component, его можно перенести в ~/Library/Audio/Plug-Ins/Components. Перезапустите хост и обновите список плагинов.

EXE и PKG не подписаны издателем. Подпись плагинов на Mac — ad hoc, нотарификации нет. Gatekeeper может заблокировать установку. Сверьте SHA-256 и оставьте системную защиту включённой.

Отключите мониторинг перед захватом, чтобы избежать обратной связи. В Windows 10 захват приложений экспериментальный. Сохраните копии проектов перед заменой тестовой nBridge 1.1.0.

## ny1u

[Telegram](https://t.me/ny1u2007) · [GitHub](https://github.com/ny1u) · [YouTube](https://youtube.com/@ny1u) · [SoundCloud](https://soundcloud.com/ny1u)

Авторский код каждого плагина распространяется под AGPL-3.0-only. Лицензии зависимостей приведены в отдельных репозиториях. Три эффекта вдохновлены устройствами Ableton Live. Это независимые разработки без связи с Ableton и Softube. Звучание и поведение могут отличаться.


Для Media Tools в nBridge используйте Windows 10 22H2 или новее. Автор логотипа nBridge — ny1u. Актуальные сведения для Mac приложены к PKG в nBundle-1.0-Notices.zip.
