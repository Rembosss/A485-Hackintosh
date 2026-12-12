# EFI v18c · OpenCore 1.0.8

[English](#english) · [Русский](#русский)

## English

[Compatibility and first boot](README.md#english) · [OpenCore configuration](EFI/OC/config.plist) · [Download EFI](https://github.com/Rembosss/A485-Hackintosh/releases/download/v18c/A485-Hackintosh-v18c.zip)

The release comes from the `EFI` folder on the ThinkPad A485 boot USB drive. The public copy omits the old `config.plist.before-noaccel` backup. In `config.plist`, the serial number, MLB and UUID are blank, and all six ROM bytes are zero. The remaining 164 files match the originals byte for byte, including OpenCore's hidden files.

### Bootloader and ACPI

| Component | Configuration |
| --- | --- |
| [OpenCore 1.0.8 RELEASE](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) | X64, OpenCanopy, GoldenGate theme. The picker has a five-second timeout and shows auxiliary entries by default. The startup chime is off. |
| UEFI drivers | OpenHfsPlus, OpenCanopy, OpenRuntime and ResetNvramEntry. AudioDxe and OpenShell are present on disk but inactive in this configuration. |
| Boot arguments | `keepsyms=1 npci=0x2000 alcid=86`. Verbose boot and regular OpenCore file logging are off. For troubleshooting, temporarily append `-v` to the existing arguments. |
| [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) | `ProvideCurrentCpuInfo` is enabled. All four `cpuid_cores_per_package` patches specify four physical cores (`04`). The `revcpuname` setting supplies the Ryzen 3 PRO 2300U name. |
| [ACPI](EFI/OC/ACPI) | ALS0, EC, PLUG, PNLF, USB-Reset, USBX, XOSI, BATC-A485 and NVMI. Eight BATC patches target methods in this laptop's embedded controller. |
| Storage | NVMeFix 1.1.3 and SSDT-NVMI for the controller behind GPP2. This release leaves PCIe link speed negotiation to the firmware. |
| Multiboot | `BlessOverride` lists paths for systemd-boot, GRUB and the Arch Linux unified kernel image (UKI). This archive does not include Linux bootloaders. |

#### System security

The [OpenCore configuration](EFI/OC/config.plist) sets `SecureBootModel = Disabled`, `Vault = Optional`, `ScanPolicy = 0` and `csr-active-config = 030A0000` (Data). System Integrity Protection (SIP) is partially disabled. For Wi-Fi on Darwin 25, the EFI enables AMFIPass and replaces the system copy of IOSkywalkFamily. Review these settings before using this EFI. OpenCore Vault and FileVault disk encryption are separate features.

### A485-specific changes

| Module | Changes | Troubleshooting |
| --- | --- | --- |
| A485PSPFix 1.1.0 | Changes the PSP ring shutdown command for Raven Ridge when the Vega 6 goes to sleep. If KM ring creation fails after wake, the plugin retries once. Version 1.1.0 also logs X6000Framebuffer register read failures. | `-a485fbnodiag` disables framebuffer diagnostics. `-a485pspoff` disables the plugin. |
| A485PowerButton 1.1.0 | Reports the power button state to macOS. While the lid is closed, it temporarily disables the touchpad through VoodooPS2 to prevent accidental wake events. Info.plist includes a Realtek DASH EHCI stub. | `-a485nolidguard` disables lid handling. `-a485pboff` disables both button and lid handling. |
| [AirPort_RTW88](https://github.com/xnoah222/Realtek-AirPort-Family) 2.0.1 | This custom build for the RTL8822BE disables deep LPS power saving and selects MSI interrupt index 1. It uses IOSkywalkFamily and IO80211FamilyLegacy. | Check the interrupt configuration again if you replace the card. The older `rtw88.kext` is disabled. |
| [BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM) 2.7.2 | This local build addresses `bluetoothd` crashes when connecting headphones. It evicts modified pages from the cache before reading the same compressed APFS block again. | `-btlfxnoevict` disables this change. |
| [RestrictEvents](https://github.com/acidanthera/RestrictEvents) 1.1.7 | Applies the same page handling to the dyld shared cache. The build retains `revpatch=sbvmm,cpuname` and displays the Ryzen CPU name. | `-revnoevict` disables this change. |

Replacing these kexts with upstream builds can remove the local changes. Test updates on a spare USB drive.

#### Checking the system after wake

Run these read-only commands in macOS Terminal.

```sh
pmset -g log | grep -E 'Entering Sleep|Wake from|DarkWake' | tail -30
ioreg -r -c A485PSPFix -l -w0 | grep -E 'a485-psp|a485-fb'
ioreg -r -c A485PowerButton -l -w0 | grep -E 'a485-pb|a485-lid'
ioreg -r -c BlueToolFixup -l -w0 | grep -E 'btlfx|A485Build'
```

During one extended sleep test on battery power, the screen stayed black on wake while the laptop remained reachable over SSH. The logs showed background wake events and GPU register read errors. Restarting restored the display. The extra diagnostics in v18c can help capture the issue if it recurs.

### Other components

- **Graphics and CPU** — [NootedRed](https://github.com/ChefKissInc/NootedRed) 0.9.0, ForgedInvariant 1.5.0, [AMDRyzenCPUPowerManagement and SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor).
- **Core extensions** — [Lilu](https://github.com/acidanthera/Lilu) 1.7.3, [VirtualSMC](https://github.com/acidanthera/VirtualSMC) 1.3.9, SMCBatteryManager, SMCLightSensor, ECEnabler, AppleMCEReporterDisabler and CtlnaAHCIPort.
- **Audio** — [AppleALC](https://github.com/acidanthera/AppleALC) 1.9.9 and SimpleHDA 1.0.3. The ALC257 uses layout ID 86.
- **Input** — [VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2) 2.3.8 with VoodooInput, PS2Keyboard, PS2Mouse and PS2Trackpad, plus BrightnessKeys and YogaSMC.
- **USB, Ethernet and SD** — [USBToolBox](https://github.com/USBToolBox/kext) 1.2.0 with UTBMap, RealtekRTL8111 2.4.2 and Sinetek-rtsx 9.0.0. UTBDefault and UTBMapPCI are inactive.

Early versions used Shipa_2's ThinkPad A285 EFI as a starting point. The dual-battery implementation builds on work by ag6952563, RehabMan and armenio. [IntelBTUnified](https://github.com/amane1234/IntelBTUnified) inspired the APFS page handling changes for Bluetooth. Extension names and versions come from the files in this release.

---

## Русский

[Совместимость и первый запуск](README.md#русский) · [Конфигурация OpenCore](EFI/OC/config.plist) · [Скачать EFI](https://github.com/Rembosss/A485-Hackintosh/releases/download/v18c/A485-Hackintosh-v18c.zip)

В релизе сохранён состав каталога `EFI` с загрузочной флешки ThinkPad A485. В копии пропущен старый `config.plist.before-noaccel`, очищены серийный номер, MLB и UUID, а шесть байт ROM заполнены нулями. Остальные 164 файла побайтно совпадают с оригиналами. В архиве сохранены и скрытые файлы OpenCore.

### Загрузчик и ACPI

| Компонент | Настройка |
| --- | --- |
| [OpenCore 1.0.8 RELEASE](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) | X64, OpenCanopy, тема GoldenGate. Меню открывается на 5 секунд. Вспомогательные пункты видны сразу. Звук запуска отключён. |
| Драйверы UEFI | OpenHfsPlus, OpenCanopy, OpenRuntime, ResetNvramEntry. Файлы AudioDxe и OpenShell есть на диске, в этой конфигурации они не запускаются. |
| Аргументы загрузки | `keepsyms=1 npci=0x2000 alcid=86`. Подробный режим и запись обычного журнала OpenCore отключены. Для диагностики можно временно добавить `-v` к имеющейся строке. |
| [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) | Включён `ProvideCurrentCpuInfo`. Во всех четырёх патчах `cpuid_cores_per_package` указаны четыре физических ядра (`04`). В `revcpuname` задано имя Ryzen 3 PRO 2300U. |
| [ACPI](EFI/OC/ACPI) | ALS0, EC, PLUG, PNLF, USB-Reset, USBX, XOSI, BATC-A485 и NVMI. Восемь патчей BATC привязаны к методам EC этого ноутбука. |
| Накопитель | NVMeFix 1.1.3 и SSDT-NVMI для контроллера за GPP2. Принудительного переключения PCIe в Gen3 в релизе нет. |
| Несколько ОС | В `BlessOverride` указаны пути systemd-boot, GRUB и Arch UKI. Сами загрузчики Linux в комплект не входят. |

#### Защита системы

В [config.plist](EFI/OC/config.plist) установлены `SecureBootModel = Disabled`, `Vault = Optional`, `ScanPolicy = 0` и `csr-active-config = 030A0000` (Data). SIP частично отключена. Для Wi-Fi включён AMFIPass и заменяется системный IOSkywalkFamily в Darwin 25. Учитывайте эти настройки при выборе EFI. OpenCore Vault и шифрование диска FileVault — разные функции.

### Доработки для A485

| Модуль | Что изменено | Параметр для диагностики |
| --- | --- | --- |
| A485PSPFix 1.1.0 | При переходе Vega 6 в сон меняет команду остановки колец PSP для Raven Ridge. При ошибке создания KM-кольца после пробуждения выполняет одну повторную попытку. Версия 1.1.0 также регистрирует ошибки чтения регистров X6000Framebuffer. | `-a485fbnodiag` отключает диагностику фреймбуфера. `-a485pspoff` отключает плагин. |
| A485PowerButton 1.1.0 | Передаёт состояние кнопки питания в macOS. При закрытой крышке временно отключает тачпад через VoodooPS2, чтобы избежать пробуждений от ложных касаний. В Info.plist есть заглушка для Realtek DASH EHCI. | `-a485nolidguard` отключает обработку крышки. `-a485pboff` отключает обработку кнопки и крышки. |
| [AirPort_RTW88](https://github.com/xnoah222/Realtek-AirPort-Family) 2.0.1 | Локальная модификация под RTL8822BE. Отключён глубокий режим энергосбережения LPS, выбран MSI с индексом 1. Используются IOSkywalkFamily и IO80211FamilyLegacy. | При замене карты нужно заново проверить конфигурацию прерываний. Старый `rtw88.kext` выключен. |
| [BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM) 2.7.2 | Локальная сборка для устранения сбоев `bluetoothd` при подключении наушников. Перед повторным чтением сжатого блока APFS вытесняет изменённые страницы из кэша. | `-btlfxnoevict` отключает эту доработку. |
| [RestrictEvents](https://github.com/acidanthera/RestrictEvents) 1.1.7 | Использует аналогичную обработку страниц для системного кэша dyld. Оставлены `revpatch=sbvmm,cpuname` и отображение имени Ryzen. | `-revnoevict` отключает доработку. |

Обновление этих kext стандартными сборками может убрать местные изменения. Проверяйте обновления на запасной флешке.

#### Как посмотреть состояние после пробуждения

В Терминале macOS выполните команды только для чтения.

```sh
pmset -g log | grep -E 'Entering Sleep|Wake from|DarkWake' | tail -30
ioreg -r -c A485PSPFix -l -w0 | grep -E 'a485-psp|a485-fb'
ioreg -r -c A485PowerButton -l -w0 | grep -E 'a485-pb|a485-lid'
ioreg -r -c BlueToolFixup -l -w0 | grep -E 'btlfx|A485Build'
```

При чёрном экране после длительного сна на батарее система однажды оставалась доступной по SSH. В журнале были фоновые пробуждения и ошибки чтения регистров GPU. Изображение вернулось после перезагрузки. Диагностика в v18c помогает собрать данные при повторении сбоя.

### Другие компоненты

- Графика и процессор — [NootedRed](https://github.com/ChefKissInc/NootedRed) 0.9.0, ForgedInvariant 1.5.0, [AMDRyzenCPUPowerManagement и SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor).
- Базовые расширения — [Lilu](https://github.com/acidanthera/Lilu) 1.7.3, [VirtualSMC](https://github.com/acidanthera/VirtualSMC) 1.3.9, SMCBatteryManager, SMCLightSensor, ECEnabler, AppleMCEReporterDisabler и CtlnaAHCIPort.
- Звук — [AppleALC](https://github.com/acidanthera/AppleALC) 1.9.9 и SimpleHDA 1.0.3. Для ALC257 используется layout 86.
- Ввод — [VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2) 2.3.8 с VoodooInput, PS2Keyboard, PS2Mouse и PS2Trackpad, а также BrightnessKeys и YogaSMC.
- USB, Ethernet и SD — [USBToolBox](https://github.com/USBToolBox/kext) 1.2.0 с UTBMap, RealtekRTL8111 2.4.2 и Sinetek-rtsx 9.0.0. Карты UTBDefault и UTBMapPCI не подключены.

Ранняя основа сборки — EFI ThinkPad A285 от Shipa_2. За основу объединения батарей взяты наработки ag6952563, RehabMan и armenio. Идея доработки обработки страниц APFS для Bluetooth взята из [IntelBTUnified](https://github.com/amane1234/IntelBTUnified). Названия и версии расширений приведены по файлам этого релиза.
