# Что входит в EFI v18c

[Совместимость и первый запуск](README.md) · [Конфигурация OpenCore](EFI/OC/config.plist) · [Скачать EFI](https://github.com/Rembosss/A485-Hackintosh/releases/download/v18c/A485-Hackintosh-v18c.zip)

В релизе сохранён состав каталога `EFI` с загрузочной флешки ThinkPad A485. В копии пропущен старый `config.plist.before-noaccel`, очищены серийный номер, MLB и UUID, а шесть байт ROM заполнены нулями. Остальные 164 файла побайтно совпадают с оригиналами. В архиве сохранены и скрытые файлы OpenCore.

## Загрузчик и ACPI

| Компонент | Настройка |
| --- | --- |
| [OpenCore 1.0.8 RELEASE](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) | X64, OpenCanopy, тема GoldenGate. Меню открывается на 5 секунд. Вспомогательные пункты видны сразу. Звук запуска отключён. |
| Драйверы UEFI | OpenHfsPlus, OpenCanopy, OpenRuntime, ResetNvramEntry. Файлы AudioDxe и OpenShell есть на диске, в этой конфигурации они не запускаются. |
| Аргументы загрузки | `keepsyms=1 npci=0x2000 alcid=86`. Подробный режим и запись обычного журнала OpenCore отключены. Для диагностики можно временно добавить `-v` к имеющейся строке. |
| [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla) | Включён `ProvideCurrentCpuInfo`. Во всех четырёх патчах `cpuid_cores_per_package` указаны четыре физических ядра (`04`). В `revcpuname` задано имя Ryzen 3 PRO 2300U. |
| [ACPI](EFI/OC/ACPI) | ALS0, EC, PLUG, PNLF, USB-Reset, USBX, XOSI, BATC-A485 и NVMI. Восемь патчей BATC привязаны к методам EC этого ноутбука. |
| Накопитель | NVMeFix 1.1.3 и SSDT-NVMI для контроллера за GPP2. Принудительного переключения PCIe в Gen3 в релизе нет. |
| Несколько ОС | В `BlessOverride` указаны пути systemd-boot, GRUB и Arch UKI. Сами загрузчики Linux в комплект не входят. |

### Защита системы

В [config.plist](EFI/OC/config.plist) установлены `SecureBootModel = Disabled`, `Vault = Optional`, `ScanPolicy = 0` и `csr-active-config = 030A0000` (Data). SIP частично отключена. Для Wi-Fi включён AMFIPass и заменяется системный IOSkywalkFamily в Darwin 25. Учитывайте эти настройки при выборе EFI. OpenCore Vault и шифрование диска FileVault — разные функции.

## Доработки для A485

| Модуль | Что изменено | Параметр для диагностики |
| --- | --- | --- |
| A485PSPFix 1.1.0 | При переходе Vega 6 в сон меняет команду остановки колец PSP для Raven Ridge. При ошибке создания KM-кольца после пробуждения выполняет одну повторную попытку. Версия 1.1.0 также регистрирует ошибки чтения регистров X6000Framebuffer. | `-a485fbnodiag` отключает диагностику фреймбуфера. `-a485pspoff` отключает плагин. |
| A485PowerButton 1.1.0 | Передаёт состояние кнопки питания в macOS. При закрытой крышке временно отключает тачпад через VoodooPS2, чтобы избежать пробуждений от ложных касаний. В Info.plist есть заглушка для Realtek DASH EHCI. | `-a485nolidguard` отключает обработку крышки. `-a485pboff` отключает обработку кнопки и крышки. |
| [AirPort_RTW88](https://github.com/xnoah222/Realtek-AirPort-Family) 2.0.1 | Локальная модификация под RTL8822BE. Отключён глубокий режим энергосбережения LPS, выбран MSI с индексом 1. Используются IOSkywalkFamily и IO80211FamilyLegacy. | При замене карты нужно заново проверить конфигурацию прерываний. Старый `rtw88.kext` выключен. |
| [BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM) 2.7.2 | Локальная сборка для устранения сбоев `bluetoothd` при подключении наушников. Перед повторным чтением сжатого блока APFS вытесняет изменённые страницы из кэша. | `-btlfxnoevict` отключает эту доработку. |
| [RestrictEvents](https://github.com/acidanthera/RestrictEvents) 1.1.7 | Использует аналогичную обработку страниц для системного кэша dyld. Оставлены `revpatch=sbvmm,cpuname` и отображение имени Ryzen. | `-revnoevict` отключает доработку. |

Обновление этих kext стандартными сборками может убрать местные изменения. Проверяйте обновления на запасной флешке.

### Как посмотреть состояние после пробуждения

В Терминале macOS выполните команды только для чтения.

```sh
pmset -g log | grep -E 'Entering Sleep|Wake from|DarkWake' | tail -30
ioreg -r -c A485PSPFix -l -w0 | grep -E 'a485-psp|a485-fb'
ioreg -r -c A485PowerButton -l -w0 | grep -E 'a485-pb|a485-lid'
ioreg -r -c BlueToolFixup -l -w0 | grep -E 'btlfx|A485Build'
```

При чёрном экране после длительного сна на батарее система однажды оставалась доступной по SSH. В журнале были фоновые пробуждения и ошибки чтения регистров GPU. Изображение вернулось после перезагрузки. Диагностика в v18c помогает собрать данные при повторении сбоя.

## Другие компоненты

- Графика и процессор — [NootedRed](https://github.com/ChefKissInc/NootedRed) 0.9.0, ForgedInvariant 1.5.0, [AMDRyzenCPUPowerManagement и SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor).
- Базовые расширения — [Lilu](https://github.com/acidanthera/Lilu) 1.7.3, [VirtualSMC](https://github.com/acidanthera/VirtualSMC) 1.3.9, SMCBatteryManager, SMCLightSensor, ECEnabler, AppleMCEReporterDisabler и CtlnaAHCIPort.
- Звук — [AppleALC](https://github.com/acidanthera/AppleALC) 1.9.9 и SimpleHDA 1.0.3. Для ALC257 используется layout 86.
- Ввод — [VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2) 2.3.8 с VoodooInput, PS2Keyboard, PS2Mouse и PS2Trackpad, а также BrightnessKeys и YogaSMC.
- USB, Ethernet и SD — [USBToolBox](https://github.com/USBToolBox/kext) 1.2.0 с UTBMap, RealtekRTL8111 2.4.2 и Sinetek-rtsx 9.0.0. Карты UTBDefault и UTBMapPCI не подключены.

Ранняя основа сборки — EFI ThinkPad A285 от Shipa_2. За основу объединения батарей взяты наработки ag6952563, RehabMan и armenio. Идея доработки обработки страниц APFS для Bluetooth взята из [IntelBTUnified](https://github.com/amane1234/IntelBTUnified). Названия и версии расширений приведены по файлам этого релиза.
