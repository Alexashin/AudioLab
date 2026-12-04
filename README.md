# AudioLab

Одиннадцать аудиоплагинов для Windows x64: VST3 для DAW и отдельные программы (Standalone). Учебный проект.

## Скачать версию 0.2.0

- [Все плагины VST3 одним архивом](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/AudioLab-0.2.0-VST3-win64.zip), около 510 МБ
- [Описание всех плагинов, PDF](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/AudioLab-0.2.0-guide.pdf)
- Все версии и файлы: [Releases](https://github.com/Alexashin/AudioLab/releases)

Установка VST3: распаковать архив, скопировать папку `AudioLab` в `C:\Program Files\Common Files\VST3\`, перезапустить DAW.

## Плагины

| Плагин | Что это | Standalone |
|---|---|---|
| Obsidian 67 | FET-компрессор | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Obsidian-67-0.2.0-Standalone-win64.zip) |
| Lantern Opto | оптический компрессор | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Lantern-Opto-0.2.0-Standalone-win64.zip) |
| Contourline | эквалайзер на 8 полос | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Contourline-0.2.0-Standalone-win64.zip) |
| Gatewarden | шумовой гейт | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Gatewarden-0.2.0-Standalone-win64.zip) |
| Stonenave | реверберация | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Stonenave-0.2.0-Standalone-win64.zip) |
| Intonaut | коррекция высоты тона | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Intonaut-0.2.0-Standalone-win64.zip) |
| Nightjar | синтезатор | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Nightjar-0.2.0-Standalone-win64.zip) |
| Capstone | мастеринг-цепочка | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Capstone-0.2.0-Standalone-win64.zip) |
| Loosehand | очеловечивание MIDI | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Loosehand-0.2.0-Standalone-win64.zip) |
| Tidebend | модуляция высоты | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Tidebend-0.2.0-Standalone-win64.zip) |
| Cratekeeper | библиотека сэмплов | [скачать](https://github.com/Alexashin/AudioLab/releases/download/v0.2.0/Cratekeeper-0.2.0-Standalone-win64.zip) |

Standalone: распаковать и запустить `.exe`, папка `ai` должна остаться рядом.

## Требования и состояние

- Windows 10 или 11, x64. Для ИИ-помощника нужен Microsoft Visual C++ Redistributable x64 14.40 или новее.
- Файлы не подписаны цифровой подписью, Windows может запросить подтверждение.
- Проверено автотестами, pluginval (строгость 10) и REAPER. В Cubase и на слух ещё не проверялось.

## Лицензии

Бесплатно для ознакомления; исходный код не публикуется. Сторонние компоненты (JUCE, VST3 SDK, ONNX Runtime, YAMNet) и
их лицензии: папка [LICENSES](LICENSES).
