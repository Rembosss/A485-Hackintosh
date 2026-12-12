# Lenovo ThinkPad A485 · macOS Tahoe

[English](#english) · [Русский](#русский)

## English

**EFI v18c** for the ThinkPad A485 with an AMD Ryzen 3 PRO 2300U, Radeon Vega 6 graphics and a Realtek RTL8822BE wireless adapter. Tested on **macOS Tahoe 26.7.3 (25G342)** with **OpenCore 1.0.8 RELEASE**.

[**Download EFI v18c (ZIP)**](https://github.com/Rembosss/A485-Hackintosh/releases/download/v18c/A485-Hackintosh-v18c.zip) · [SHA-256](https://github.com/Rembosss/A485-Hackintosh/releases/download/v18c/A485-Hackintosh-v18c.zip.sha256) · [EFI components and custom patches](BUILD.md#english)

> [!IMPORTANT]
> The public configuration has the machine identifiers cleared. Fill in all four fields under `PlatformInfo → Generic` before your first boot. Test the EFI on a spare USB drive first.

### What works

These results come from the owner's tests and macOS diagnostics on one ThinkPad A485 as of December 12, 2026.

| Feature | Test results |
| --- | --- |
| Boot | The graphical OpenCore picker offers macOS Tahoe, macOS Recovery and Arch Linux. |
| CPU | All four cores, Ryzen power management and SMC sensors work. About This Mac shows the Ryzen 3 PRO 2300U. |
| Graphics | NootedRed 0.9.0 provides hardware acceleration. macOS reports Metal 3 support and 1 GB of VRAM. |
| Built-in display | 1920 × 1080 at 60 Hz with brightness control. |
| HDMI | Video and audio work on an external display. |
| NVMe | macOS recognizes the SSD as internal. TRIM is active. |
| Wi-Fi | The RTL8822BE works through the built-in Wi-Fi menu in both macOS and Recovery. |
| Ethernet | Wired networking works with the Realtek RTL8111. |
| Bluetooth | Device discovery, pairing and audio playback work with Sony WF-C700N earbuds. See the firmware issue below. |
| Audio | Speakers, microphone and 3.5 mm jack work with the Realtek ALC257 codec and layout ID 86. |
| Webcam | The built-in camera works. |
| Keyboard | Typing, Fn shortcuts and keyboard backlighting work. |
| Touchpad and TrackPoint | Touchpad gestures, the TrackPoint and its physical buttons work. |
| USB and charging | USB-A data transfer and USB-C charging work. |
| Batteries | Both Power Bridge batteries work. You can swap the removable battery while the laptop is running. macOS shows a combined charge level and an average cycle count. |
| S3 sleep | Short sleep and wake cycles work, including closing and opening the lid. Extended sleep still needs testing. |
| Power button | A short press puts the laptop to sleep. Long presses and waking the laptop with the button also work. |
| Hibernation | The laptop hibernates and restores the previous session. |
| FileVault | Works on the tested A485. |
| Apple services | Apple Account sign-in, iMessage and FaceTime work with the owner's SMBIOS identifiers. |

### Known issues

| Issue | Details |
| --- | --- |
| `RealtekBluetoothFirmware.kext` 1.0.7 fails to load | OpenCore reports `Invalid Parameter`. KextInject reproduces the error on build 25G342. Bluetooth audio still works on this A485. The release includes the same driver as the original USB drive. |
| Black screen after several hours of sleep | On an earlier build, the display stayed black after the laptop slept on battery power with the lid closed. SSH still worked. Restarting restored the display. v18c adds GPU diagnostics. A fix remains unconfirmed. |
| UI lag | On the test laptop with a single 8 GB memory module, some animations stuttered and the desktop was slow to respond after login. If you see this, try enabling **Reduce transparency** in Accessibility settings. |

In earlier builds, Wi-Fi occasionally stopped passing traffic while still showing a connection. Turning Wi-Fi off and back on restored connectivity. v18c changes the driver's interrupt and power management settings. The owner confirmed that networking works in both macOS and Recovery.

### Still unconfirmed

- **Extended sleep** on v18c, particularly on battery power with background wake events.
- **AirDrop** support appears in macOS and the `awdl0` interface is present. A successful file transfer remains unconfirmed.
- **USB-C** data transfer and external display output have no separate test results.
- **Realtek RTS522A SD card reader** support remains unverified. Sinetek-rtsx is enabled, but card reads and writes have yet to be tested.
- **Fingerprint reader** functionality in macOS remains unconfirmed.

### Test hardware

| Component | Configuration |
| --- | --- |
| Platform | Lenovo ThinkPad A485, AMD Raven Ridge |
| BIOS and EC | R0WET68W (1.36), R0WHT68W |
| CPU and GPU | Ryzen 3 PRO 2300U, 4 cores / 4 threads, Radeon RX Vega 6 (`1002:15dd`) |
| Memory | 8 GB DDR4, one module |
| Storage | Lenovo LENSE30256GMSP34MEAT3TA, 256 GB NVMe |
| Wireless | Realtek RTL8822BE (`10ec:b822`), USB Bluetooth (`0bda:b023`) |
| Batteries | Internal 01AV421 and removable 01AV427 |
| SMBIOS | `MacBookPro16,2` |

### First boot

1. Back up your current EFI and keep a working boot device handy. Download and extract the release ZIP. It contains the `EFI` folder. You will need a separate macOS installer for a fresh installation.
2. Open [EFI/OC/config.plist](EFI/OC/config.plist) in a plist editor. Keep `MacBookPro16,2` under `PlatformInfo → Generic`. If this laptop already has a working configuration, transfer your existing identifiers. For a new installation, use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and follow [Dortania’s guide](https://dortania.github.io/OpenCore-Post-Install/universal/iservices.html).

   | Field | Type | Value |
   | --- | --- | --- |
   | `SystemSerialNumber` | String | Serial number for the selected model |
   | `MLB` | String | Board serial number |
   | `SystemUUID` | String | Unique UUID, for example one generated with `uuidgen` |
   | `ROM` | Data | Six bytes, entered as 12 hexadecimal digits without separators in a hex editor |

3. Check your configuration with `ocvalidate` from [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8). Run this command from the directory containing the `EFI` folder. Use the full path to `ocvalidate` if needed.

   ```sh
   ocvalidate EFI/OC/config.plist
   ```

4. Copy the `EFI` folder to the root of a FAT32 partition on your test USB drive. Check that `EFI/BOOT/BOOTx64.efi` and `EFI/OC/config.plist` are present. Turn on the laptop, press **F12** and choose the USB drive in UEFI mode.
5. Select macOS or Recovery in the OpenCore picker. Check networking, audio, sleep and wake. If you move the EFI to the internal drive, preserve other bootloaders, including `EFI/systemd` and `EFI/Microsoft` if present.

#### BIOS and compatibility notes

On the test A485, S3 sleep required setting `Security → Internal Device Access → Internal Storage Tamper Detection → Disabled` in the BIOS (**F1**). With the setting enabled, the laptop restarted on wake even under Linux. Disabling it prevents the laptop from detecting removal of the internal drive during sleep. See the [Lenovo A485 User Guide](https://download.lenovo.com/pccbbs/mobiles_pdf/a485_ug_en.pdf#page=83) for details.

This EFI partially disables System Integrity Protection (SIP) and sets `SecureBootModel = Disabled`. The kernel patches target four physical cores. If your BIOS version, processor or network adapter differs, review the [build settings](BUILD.md#english) and ACPI tables before installation. The BATC table and eight related patches target the embedded controller on this dual-battery A485.

---

## Русский

**EFI v18c** для ThinkPad A485 с AMD Ryzen 3 PRO 2300U, Radeon Vega 6 и Realtek RTL8822BE. Сборка проверена на **macOS Tahoe 26.7.3 (25G342)** с **OpenCore 1.0.8 RELEASE**.

[**Скачать EFI v18c (ZIP)**](https://github.com/Rembosss/A485-Hackintosh/releases/download/v18c/A485-Hackintosh-v18c.zip) · [SHA-256](https://github.com/Rembosss/A485-Hackintosh/releases/download/v18c/A485-Hackintosh-v18c.zip.sha256) · [Состав и доработки EFI](BUILD.md#русский)

> [!IMPORTANT]
> Перед первым запуском заполните четыре поля в `PlatformInfo → Generic`. В публичной копии идентификаторы очищены. Сначала проверьте загрузку с отдельной флешки.

### Что работает

Результаты относятся к одному ноутбуку. Они основаны на проверках владельца и диагностике macOS по состоянию на 12 декабря 2026 года.

| Функция | Результат |
| --- | --- |
| Загрузка | macOS Tahoe, Recovery и выбор Arch Linux в графическом меню OpenCore. |
| Процессор | Все четыре ядра, управление питанием Ryzen и датчики SMC. В окне «Об этом Mac» отображается Ryzen 3 PRO 2300U. |
| Графика | Аппаратное ускорение через NootedRed 0.9.0, Metal 3, 1 ГБ видеопамяти. |
| Встроенный экран | 1920 × 1080 при 60 Гц, регулировка яркости. |
| HDMI | Изображение и звук на внешнем дисплее. |
| NVMe | Система корректно распознаёт внутренний SSD. TRIM активен. |
| Wi-Fi | RTL8822BE работает через штатное меню Wi-Fi как в установленной macOS, так и в Recovery. |
| Ethernet | Проводная сеть через Realtek RTL8111. |
| Bluetooth | Обнаружение устройств, сопряжение и воспроизведение звука. Проверены наушники Sony WF-C700N. Есть особенность загрузки прошивки, описанная ниже. |
| Встроенный звук | Динамики, микрофон и разъём 3,5 мм. Кодек Realtek ALC257, layout 86. |
| Веб-камера | Встроенная камера работает. |
| Клавиатура | Ввод, комбинации Fn и подсветка. |
| Тачпад и TrackPoint | Жесты тачпада, TrackPoint и физические кнопки. |
| USB и зарядка | Передача данных по USB-A, зарядка через USB-C. |
| Батареи | Внутренняя и съёмная батареи Power Bridge, общий уровень заряда и замена съёмной батареи без выключения. macOS показывает объединённую батарею. Число циклов усреднено. |
| Сон S3 | Короткий сон и пробуждение, в том числе при закрытии и открытии крышки. Долгий сон требует отдельной проверки. |
| Кнопка питания | Короткое нажатие переводит ноутбук в сон. Удержание и пробуждение кнопкой работают. |
| Гибернация | Переход в гибернацию и восстановление сеанса. |
| FileVault | Работает на тестовом A485. |
| Сервисы Apple | Вход в учётную запись Apple, iMessage и FaceTime с индивидуальными идентификаторами владельца. |

### Что не работает или работает нестабильно

| Проблема | Как проявляется |
| --- | --- |
| Загрузка `RealtekBluetoothFirmware.kext` 1.0.7 | OpenCore возвращает `Invalid Parameter`. Ошибка воспроизводится в KextInject на ядре 25G342. При этом Bluetooth и наушники на тестовом A485 работают. В релизе сохранён тот же драйвер, что и на флешке. |
| Чёрный экран после нескольких часов сна | На более ранней сборке после сна на батарее с закрытой крышкой экран остался чёрным. Ноутбук отвечал по SSH, изображение вернулось после перезагрузки. В v18c добавлена диагностика GPU. Устранение сбоя пока не подтверждено. |
| Плавность интерфейса | На тестовой конфигурации с одной планкой 8 ГБ наблюдались задержки после входа и при анимациях. При необходимости можно включить «Уменьшить прозрачность» в настройках универсального доступа. |

В прежних сборках Wi-Fi иногда переставал передавать данные при активном подключении. Помогало выключить и снова включить Wi-Fi. В v18c изменены настройки прерываний и энергосбережения драйвера. Владелец подтвердил работу сети в системе и Recovery.

### Что пока не подтверждено

- **Длительный сон** на v18c, особенно на батарее с фоновыми пробуждениями.
- **AirDrop**. macOS показывает поддержку и создаёт интерфейс `awdl0`. Успешная передача файла не подтверждена.
- **USB-C**. Нет отдельного результата для передачи данных и подключения монитора через USB-C.
- **Картридер SD** Realtek RTS522A. Включён Sinetek-rtsx, чтение и запись карты не проверены.
- **Сканер отпечатков пальцев**. Работу в macOS подтвердить пока не удалось.

### Тестовый ноутбук

| Компонент | Конфигурация |
| --- | --- |
| Платформа | Lenovo ThinkPad A485, AMD Raven Ridge |
| BIOS и EC | R0WET68W (1.36), R0WHT68W |
| CPU и GPU | Ryzen 3 PRO 2300U, 4 ядра / 4 потока, Radeon RX Vega 6 (`1002:15dd`) |
| Память | 8 ГБ DDR4, одна планка |
| Накопитель | Lenovo LENSE30256GMSP34MEAT3TA, NVMe 256 ГБ |
| Беспроводная связь | Realtek RTL8822BE (`10ec:b822`), Bluetooth USB (`0bda:b023`) |
| Батареи | Внутренняя 01AV421 и съёмная 01AV427 |
| SMBIOS | `MacBookPro16,2` |

### Первый запуск

1. Сохраните резервную копию своей EFI и оставьте доступным рабочий способ загрузки. Скачайте ZIP из релиза и распакуйте его. Внутри находится папка `EFI`. Установщик macOS в архив не входит.
2. Откройте [EFI/OC/config.plist](EFI/OC/config.plist) в редакторе plist. В разделе `PlatformInfo → Generic` сохраните модель `MacBookPro16,2`. Для уже настроенного ноутбука перенесите свои прежние значения. Для новой установки используйте [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) и [инструкцию Dortania](https://dortania.github.io/OpenCore-Post-Install/universal/iservices.html).

   | Поле | Тип | Значение |
   | --- | --- | --- |
   | `SystemSerialNumber` | String | Серийный номер для выбранной модели |
   | `MLB` | String | Серийный номер системной платы, Board Serial |
   | `SystemUUID` | String | Уникальный UUID, например из `uuidgen` |
   | `ROM` | Data | Шесть байт, в hex-редакторе это 12 шестнадцатеричных цифр без разделителей |

3. Проверьте конфигурацию утилитой `ocvalidate` из [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8). Запустите её из каталога, где лежит папка `EFI`, указав путь к утилите на своём компьютере.

   ```sh
   ocvalidate EFI/OC/config.plist
   ```

4. Скопируйте папку `EFI` в корень раздела FAT32 на тестовой флешке. Проверьте пути `EFI/BOOT/BOOTx64.efi` и `EFI/OC/config.plist`. Включите ноутбук, нажмите **F12** и выберите флешку в режиме UEFI.
5. В меню OpenCore выберите macOS или Recovery. Проверьте сеть, звук, сон и пробуждение. При переносе на внутренний диск сохраните загрузчики других систем, в том числе `EFI/systemd` и `EFI/Microsoft`, если они есть.

#### Особенности BIOS и совместимости

На тестовом A485 для работы S3 в BIOS (**F1**) использовалось значение `Security → Internal Device Access → Internal Storage Tamper Detection → Disabled`. При включённой настройке ноутбук перезагружался при пробуждении даже в Linux. При её отключении ноутбук перестаёт отслеживать извлечение внутреннего накопителя во время сна. Подробнее об этом параметре — в [руководстве Lenovo для A485](https://download.lenovo.com/pccbbs/mobiles_pdf/a485_ug_ru.pdf#page=94).

В этой EFI частично отключена SIP и задано `SecureBootModel = Disabled`. Патчи ядра рассчитаны на четыре физических ядра. При другой версии BIOS, процессоре или сетевой карте сверьте [параметры сборки](BUILD.md#русский) и таблицы ACPI до установки. В частности, таблица BATC и восемь связанных патчей подготовлены под контроллер двух батарей этого A485.
