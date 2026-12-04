# AudioLab

Одиннадцать аудиоплагинов для Windows x64: VST3 для DAW и отдельные программы (Standalone). Учебный проект.

## Скачать версию 0.3.0

- [Все плагины VST3 одним архивом](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/AudioLab-0.3.0-VST3-win64.zip), около 510 МБ
- [Описание всех плагинов, PDF](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/AudioLab-0.3.0-guide.pdf)
- Все версии и файлы: [Releases](https://github.com/Alexashin/AudioLab/releases)

Установка VST3: распаковать архив, скопировать папку `AudioLab` в `C:\Program Files\Common Files\VST3\`, перезапустить DAW.

## Что нового в 0.3.0

- У каждого плагина своё место для записи, нейросети и сравнения «до» и «после»; общая панель убрана.
- Результат виден: огибающие и спектры, вырезанные паузы, линия высоты голоса, цифры громкости.
- Nightjar переводит напев и фортепиано в ноты и играет их сам; ноты можно перетащить в DAW.
- Cratekeeper ищет похожие звуки, в том числе по напетому образцу, и записывает ноты в MIDI.
- Loosehand разбирает ритм, настуканный ртом, на бочку, малый и хэт.

Что пока слабо: напев голосом распознаётся с ошибками; разбор ритма ртом проверен только на синтетических ударах.

## Плагины

| Плагин | Что это | Standalone |
|---|---|---|
| Obsidian 67 | FET-компрессор | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Obsidian-67-0.3.0-Standalone-win64.zip) |
| Lantern Opto | оптический компрессор | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Lantern-Opto-0.3.0-Standalone-win64.zip) |
| Contourline | эквалайзер на 8 полос | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Contourline-0.3.0-Standalone-win64.zip) |
| Gatewarden | шумовой гейт | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Gatewarden-0.3.0-Standalone-win64.zip) |
| Stonenave | реверберация | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Stonenave-0.3.0-Standalone-win64.zip) |
| Intonaut | коррекция высоты тона | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Intonaut-0.3.0-Standalone-win64.zip) |
| Nightjar | синтезатор | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Nightjar-0.3.0-Standalone-win64.zip) |
| Capstone | мастеринг-цепочка | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Capstone-0.3.0-Standalone-win64.zip) |
| Loosehand | очеловечивание MIDI | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Loosehand-0.3.0-Standalone-win64.zip) |
| Tidebend | модуляция высоты | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Tidebend-0.3.0-Standalone-win64.zip) |
| Cratekeeper | библиотека сэмплов | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.3.0/Cratekeeper-0.3.0-Standalone-win64.zip) |

Standalone: распаковать и запустить `.exe`, папка `ai` должна остаться рядом.

## Требования и состояние

- Windows 10 или 11, x64. Для нейросетей нужен Microsoft Visual C++ Redistributable x64 14.40 или новее.
- Файлы не подписаны цифровой подписью, Windows может запросить подтверждение.
- Проверено автотестами и pluginval (строгость 10). В REAPER проверялась версия 0.2.0. В Cubase и на слух ещё не проверялось.

## Лицензии

Бесплатно для ознакомления; исходный код не публикуется. Сторонние компоненты (JUCE, VST3 SDK, ONNX Runtime, YAMNet, Basic Pitch, Transkun) и
их лицензии: папка [LICENSES](LICENSES).
