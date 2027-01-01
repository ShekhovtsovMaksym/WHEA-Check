# WHEA Check 2.0.1

Portable Windows Hardware Error Architecture (WHEA) monitor for the system tray.  
Version **2.0.1** · Author: **Maksym Shekhovtsov** · © 2026–2027 Maksym Shekhovtsov. All rights reserved.

[English](#english) · [Français](#français) · [Русский](#русский)

---

## English

[Back to top](#whea-check-201)

WHEA Check is a lightweight portable utility for Windows 10 and Windows 11 that monitors hardware errors reported by Windows Hardware Error Architecture (WHEA), keeps a searchable error history, decodes CPER/WhLg records and produces safe diagnostic reports. It runs in the system tray and requires no installation, administrator rights, external DLLs or network access.

### What's new in 2.0.1

- **Hierarchical history grouping** of identical events (presentation-only; source records are never modified or deleted), including large groups loaded in chunks of 100.
- **Service events hidden by default** — Kernel-WHEA/Operational events are still read but hidden from the table, grouping, counters, filters, search and export unless **Show service events (Operational)** is enabled; the setting is saved as `ShowOperationalEvents` in `settings.ini`.
- **More reliable diagnostics** — PCIe AER Header Log is classified by applicability and reliability and included in the grouping key when valid; WHEA-Logger Level=4 without hardware evidence and WhLg Type=0 are treated as informational without inventing a correction state.
- **Device identity, DPI and layout** — unified DeviceIdentity names, DPI-aware adaptive layouts for 100–250%, adaptable minimum History window size, notification size setting (`NotificationScale`) and a fix for table rows disappearing on mouse hover.

### Features

- **Windows WHEA monitoring** — event-driven subscription to `Microsoft-Windows-WHEA-Logger`, pop-up notifications without stealing focus, duplicate grouping and overflow handling.
- **Hardware error history** — on-demand view of System/WHEA-Logger, Microsoft-Windows-Kernel-WHEA/Errors and Operational events with filters, search, separated statistics, hierarchical grouping, device identification and a safe summary. Service Operational events are hidden by default and can be shown with a checkbox; viewing history does not change the checkpoint or application logs.
- **CPER and WhLg decoding** — binary decoding of Common Platform Error Records and supported WhLg records, including header, section descriptors, timestamps and flags.
- **Extended PCI Express and AER diagnostics** — Express Capability, Device/Link/Root/Bridge registers, AER status, masks, severity, Header Log, Downstream Port Containment (DPC) and Link Capabilities 2.
- **PCIe link speed and width information** — negotiated link speed, lane width and supported capabilities reported for the event (state at event time, not a live link monitor; a lower negotiated speed or width is not treated as a fault).
- **Processor error decoding** — supported Intel and AMD machine-check errors (MCA/SMCA, status, bank/APIC, model-specific codes where documented) and ARM Processor Error sections.
- **Memory and ECC diagnostics** — supported WHEA memory error records (73/80/96-byte layouts, error status, channel/rank/bank information where present).
- **Cross-log correlation** — correlates WHEA-Logger events with Kernel-WHEA/Errors CPER records using BDF, VID/DID, AER registers, APIC/bank, section type and time; ambiguous cases are shown as groups without guessing.
- **XML, HEX and CPER import** — local decoding of Windows event XML, RawData HEX, binary CPER and supported WhLg data. Imported records are isolated from live statistics, logs and the checkpoint.
- **Safe and full JSON export** — Safe export is the default and uses a strict allowlist of typed fields (no device names, free-form descriptions, FRU, serial numbers, paths, RawXml/RawData or platform identifiers). Full export preserves complete technical data and is clearly labelled.
- **Notifications and text logs** — monthly hardware event logs and a diagnostic log stored next to the EXE.
- **Three languages** — English, Français and Русский, selected automatically from Windows or changed instantly in settings.
- **Light and dark themes** — DPI scaling and Windows high contrast support.
- **Portable single EXE** — one `WHEACheck.exe` for Windows Forms / .NET Framework 4.8, AnyCPU, no installation and no external dependencies.
- **No telemetry** — no analytics, no cloud services and no internet connections.

### Download

- [Latest WHEACheck.exe](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases/latest/download/WHEACheck.exe)
- [All releases](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases)
- [Report an issue](https://github.com/ShekhovtsovMaksym/WHEA-Check/issues)

**WHEA Check 2.0.1:** `WHEACheck.exe` — 1,318,912 bytes (1,288 KiB)  
**SHA-256:** `B875C7C5BF4C23997A087CB8B490FEF762472F8635C66F20EDEC16534C7BF410`

### Requirements and launch

- Windows 10 or Windows 11.
- .NET Framework 4.8.
- A writable folder for `WHEACheck.exe` and its data files. Administrator rights are not required.

Place `WHEACheck.exe` in a separate writable folder and run it. The application starts in the system tray and creates `Logs\`, `state.ini` and, when settings are saved, `settings.ini` beside the EXE. Double-click the tray icon to open the last event or the current service notice. Existing `settings.ini` and `state.ini` from versions 1.1.0 and 2.0.0 are read and preserved. Optional: **Settings → System → Start with Windows** creates a Startup shortcut for the current user.

### Privacy and limitations

Safe export is the default. Full JSON export contains technical identifiers, FRU text, serial numbers, platform GUIDs, raw data/XML and free-form diagnostic strings — review it before sharing. WHEA Check records and explains Windows WHEA events and does not claim to identify the exact cause of a hardware failure or to provide complete support for every processor model, every WhLg payload or native Windows ARM64. Full export remains available in the local application for diagnostics.

### Author

**Maksym Shekhovtsov** — author and developer.  
© 2026–2027 Maksym Shekhovtsov. All rights reserved.

---

## Français

[Retour en haut](#whea-check-201)

WHEA Check est un utilitaire portable léger pour Windows 10 et Windows 11 qui surveille les erreurs matérielles signalées par Windows Hardware Error Architecture (WHEA), conserve un historique consultable, décode les enregistrements CPER/WhLg et produit des rapports de diagnostic sécurisés. Il s'exécute dans la zone de notification, sans installation, sans droits d'administrateur, sans DLL externes et sans accès réseau.

### Nouveautés de la version 2.0.1

- **Regroupement hiérarchique de l'historique** des événements identiques (couche de présentation uniquement ; les enregistrements sources ne sont ni modifiés ni supprimés), y compris les grands groupes chargés par lots de 100.
- **Événements de service masqués par défaut** — les événements Kernel-WHEA/Operational sont toujours lus mais masqués dans le tableau, le regroupement, les compteurs, les filtres, la recherche et l'export tant que **Afficher les événements de service (Operational)** n'est pas activé ; le paramètre est enregistré sous `ShowOperationalEvents` dans `settings.ini`.
- **Diagnostic plus fiable** — le Header Log AER PCIe est classé selon son applicabilité et sa fiabilité et intégré à la clé de regroupement lorsqu'il est valide ; WHEA-Logger Level=4 sans preuve matérielle et WhLg Type=0 sont traités comme informationnels sans inventer d'état de correction.
- **Identité matérielle, DPI et mise en page** — noms DeviceIdentity unifiés, mises en page adaptatives DPI de 100 à 250 %, taille minimale adaptable de la fenêtre Historique, réglage de la taille des notifications (`NotificationScale`) et correction des lignes qui disparaissaient au survol de la souris.

### Fonctionnalités

- **Surveillance WHEA de Windows** — abonnement événementiel à `Microsoft-Windows-WHEA-Logger`, notifications sans vol de focus, regroupement des doublons et gestion des débordements.
- **Historique des erreurs matérielles** — consultation à la demande des événements System/WHEA-Logger, Microsoft-Windows-Kernel-WHEA/Errors et Operational avec filtres, recherche, statistiques séparées, regroupement hiérarchique, identification des appareils et résumé sécurisé. Les événements de service Operational sont masqués par défaut et peuvent être affichés par une case à cocher ; la consultation ne modifie ni le point de contrôle ni les journaux.
- **Décodage CPER et WhLg** — décodage binaire des Common Platform Error Records et des enregistrements WhLg pris en charge : en-tête, descripteurs de sections, horodatages et drapeaux.
- **Diagnostic PCI Express et AER étendu** — Express Capability, registres Device/Link/Root/Bridge, statuts, masques et sévérité AER, Header Log, Downstream Port Containment (DPC) et Link Capabilities 2.
- **Vitesse et largeur de liaison PCIe** — vitesse négociée, largeur de voies et capacités prises en charge indiquées pour l'événement (état au moment de l'événement, pas une surveillance en direct ; une vitesse ou une largeur inférieure n'est pas considérée comme une panne).
- **Décodage des erreurs processeur** — erreurs machine-check Intel et AMD prises en charge (MCA/SMCA, statut, banque/APIC, codes spécifiques documentés) et sections ARM Processor Error.
- **Diagnostic mémoire et ECC** — enregistrements d'erreurs mémoire WHEA pris en charge (formats 73/80/96 octets, statut, canal/rang/banque lorsqu'ils sont présents).
- **Corrélation entre journaux** — rapproche les événements WHEA-Logger et les enregistrements CPER Kernel-WHEA/Errors à partir du BDF, VID/DID, registres AER, APIC/banque, type de section et heure ; les cas ambigus sont présentés par groupes sans choix arbitraire.
- **Import XML, HEX et CPER** — décodage local du XML d'événement Windows, du RawData HEX, des CPER binaires et des données WhLg prises en charge. Les données importées restent isolées des statistiques, journaux et point de contrôle actifs.
- **Export JSON sécurisé et complet** — l'export sécurisé est le mode par défaut et applique une liste blanche stricte de champs typés (sans noms d'appareils, descriptions libres, FRU, numéros de série, chemins, RawXml/RawData ni identifiants de plateforme). L'export complet conserve toutes les données techniques et est clairement signalé.
- **Notifications et journaux texte** — journaux mensuels d'événements matériels et journal de diagnostic enregistrés à côté de l'EXE.
- **Trois langues** — English, Français et Русский, choisies automatiquement selon Windows ou modifiables immédiatement dans les paramètres.
- **Thèmes clair et sombre** — mise à l'échelle DPI et contraste élevé de Windows.
- **EXE portable unique** — un seul `WHEACheck.exe` pour Windows Forms / .NET Framework 4.8, AnyCPU, sans installation ni dépendances externes.
- **Aucune télémétrie** — pas d'analytique, pas de services cloud, pas de connexions Internet.

### Téléchargement

- [Dernier WHEACheck.exe](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases/latest/download/WHEACheck.exe)
- [Toutes les versions](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases)
- [Signaler un problème](https://github.com/ShekhovtsovMaksym/WHEA-Check/issues)

**WHEA Check 2.0.1 :** `WHEACheck.exe` — 1 318 912 octets (1 288 Kio)  
**SHA-256 :** `B875C7C5BF4C23997A087CB8B490FEF762472F8635C66F20EDEC16534C7BF410`

### Configuration requise et lancement

- Windows 10 ou Windows 11.
- .NET Framework 4.8.
- Un dossier accessible en écriture pour `WHEACheck.exe` et ses fichiers de données. Les droits d'administrateur ne sont pas nécessaires.

Placez `WHEACheck.exe` dans un dossier accessible en écriture distinct et lancez-le. L'application démarre dans la zone de notification et crée `Logs\`, `state.ini` et, à l'enregistrement des paramètres, `settings.ini` à côté de l'EXE. Double-cliquez sur l'icône pour ouvrir le dernier événement ou le message de service en cours. Les fichiers `settings.ini` et `state.ini` des versions 1.1.0 et 2.0.0 sont lus et conservés. En option : **Paramètres → Système → Démarrer avec Windows** crée un raccourci de démarrage pour l'utilisateur actuel.

### Confidentialité et limites

L'export sécurisé est le mode par défaut. L'export JSON complet contient des identifiants techniques, du texte FRU, des numéros de série, des GUID de plateforme, des données/XML bruts et des chaînes de diagnostic libres — vérifiez-le avant de le partager. WHEA Check enregistre et explique les événements WHEA de Windows et ne prétend pas identifier avec certitude la cause exacte d'une panne matérielle ni prendre en charge tous les modèles de processeurs, toutes les charges utiles WhLg ou Windows ARM64 natif. L'export complet reste disponible localement dans l'application pour le diagnostic.

### Auteur

**Maksym Shekhovtsov** — auteur et développeur.  
© 2026–2027 Maksym Shekhovtsov. Tous droits réservés.

---

## Русский

[Наверх](#whea-check-201)

WHEA Check — лёгкая портативная программа для Windows 10 и Windows 11, которая отслеживает аппаратные ошибки Windows Hardware Error Architecture (WHEA), ведёт историю ошибок, декодирует записи CPER/WhLg и формирует безопасные диагностические отчёты. Работает в системном трее и не требует установки, прав администратора, внешних DLL и доступа в Интернет.

### Что нового в 2.0.1

- **Иерархическая группировка истории** одинаковых событий (только слой представления; исходные записи не изменяются и не удаляются), включая большие группы с порционной загрузкой по 100 записей.
- **Служебные события скрыты по умолчанию** — события Kernel-WHEA/Operational по-прежнему читаются, но скрыты в таблице, группировке, счётчиках, фильтрах, поиске и экспорте, пока не включён флажок **«Показывать служебные события (Operational)»**; настройка сохраняется как `ShowOperationalEvents` в `settings.ini`.
- **Более достоверная диагностика** — PCIe AER Header Log классифицируется по применимости и достоверности и включается в ключ группировки, когда валиден; WHEA-Logger Level=4 без аппаратных признаков и WhLg Type=0 считаются информационными без искусственного состояния исправления.
- **Идентификация устройств, DPI и компоновка** — единые имена DeviceIdentity, адаптивные DPI-раскладки 100–250%, адаптируемый минимальный размер окна истории, настройка размера уведомлений (`NotificationScale`) и исправление исчезновения строк таблицы при наведении мыши.

### Возможности

- **Мониторинг WHEA в Windows** — событийная подписка на `Microsoft-Windows-WHEA-Logger`, всплывающие уведомления без перехвата фокуса, группировка дубликатов и обработка переполнения.
- **История аппаратных ошибок** — просмотр по запросу событий System/WHEA-Logger, Microsoft-Windows-Kernel-WHEA/Errors и Operational с фильтрами, поиском, раздельной статистикой, иерархической группировкой, идентификацией устройств и безопасной сводкой. Служебные события Operational по умолчанию скрыты и включаются флажком; просмотр истории не изменяет checkpoint и журналы приложения.
- **Декодирование CPER и WhLg** — разбор бинарных записей Common Platform Error Record и поддерживаемых записей WhLg: заголовок, дескрипторы секций, метки времени и флаги.
- **Расширенная диагностика PCI Express и AER** — Express Capability, регистры Device/Link/Root/Bridge, статусы, маски и важность AER, Header Log, Downstream Port Containment (DPC) и Link Capabilities 2.
- **Информация о скорости и ширине PCIe-соединения** — согласованные скорость и ширина линии, а также поддерживаемые возможности на момент события (состояние в событии, а не постоянный мониторинг линии; меньшая скорость или ширина не считается неисправностью).
- **Расшифровка ошибок процессора** — поддерживаемые ошибки Intel и AMD (MCA/SMCA, статус, банк/APIC, документированные модельные коды) и секции ARM Processor Error.
- **Диагностика памяти и ECC** — поддерживаемые записи ошибок памяти WHEA (форматы 73/80/96 байт, статус, канал/ранг/банк при наличии).
- **Сопоставление данных нескольких журналов** — связывает события WHEA-Logger и записи CPER Kernel-WHEA/Errors по BDF, VID/DID, регистрам AER, APIC/банку, типу секции и времени; неоднозначные случаи показываются группами без угадывания.
- **Импорт XML, HEX и CPER** — локальное декодирование XML события Windows, RawData HEX, бинарных CPER и поддерживаемых WhLg. Импортированные данные изолированы от живой статистики, журналов и checkpoint.
- **Безопасный и полный экспорт JSON** — безопасный экспорт используется по умолчанию и применяет строгий разрешённый перечень типизированных полей (без имён устройств, свободных описаний, FRU, серийных номеров, путей, RawXml/RawData и идентификаторов платформы). Полный экспорт сохраняет всю техническую диагностику и явно обозначается.
- **Уведомления и текстовые журналы** — ежемесячные журналы аппаратных событий и диагностический журнал рядом с EXE.
- **Три языка** — English, Français и Русский; выбираются автоматически по языку Windows или переключаются сразу в настройках.
- **Светлая и тёмная темы** — масштабирование DPI и высокая контрастность Windows.
- **Портативный одиночный EXE** — один `WHEACheck.exe` для Windows Forms / .NET Framework 4.8, AnyCPU, без установки и внешних зависимостей.
- **Без телеметрии** — нет аналитики, облачных сервисов и сетевых обращений.

### Скачивание

- [Последний WHEACheck.exe](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases/latest/download/WHEACheck.exe)
- [Все выпуски](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases)
- [Сообщить о проблеме](https://github.com/ShekhovtsovMaksym/WHEA-Check/issues)

**WHEA Check 2.0.1:** `WHEACheck.exe` — 1 318 912 байта (1 288 КиБ)  
**SHA-256:** `B875C7C5BF4C23997A087CB8B490FEF762472F8635C66F20EDEC16534C7BF410`

### Системные требования и запуск

- Windows 10 или Windows 11.
- .NET Framework 4.8.
- Папка, доступная для записи, для `WHEACheck.exe` и файлов данных. Права администратора не требуются.

Скопируйте `WHEACheck.exe` в отдельную доступную для записи папку и запустите. Приложение запускается в системном трее и создаёт рядом с EXE папку `Logs\`, файл `state.ini` и, при сохранении настроек, `settings.ini`. Двойной щелчок по значку открывает последнее событие или текущее служебное сообщение. Существующие `settings.ini` и `state.ini` версий 1.1.0 и 2.0.0 читаются и сохраняются без потери значений. Дополнительно: **Настройки → Система → Запускать с Windows** создаёт ярлык автозапуска для текущего пользователя.

### Конфиденциальность и ограничения

Безопасный экспорт используется по умолчанию. Полный экспорт JSON содержит технические идентификаторы, текст FRU, серийные номера, GUID платформы, необработанные данные/XML и свободные диагностические строки — проверяйте его перед публикацией. WHEA Check регистрирует и поясняет события WHEA Windows и не претендует на точное определение причины аппаратной неисправности, а также на полную поддержку всех моделей процессоров, всех WhLg payload и нативной работы Windows ARM64. Полный экспорт остаётся доступным локально в приложении для диагностики.

### Автор

**Maksym Shekhovtsov** — автор и разработчик.  
© 2026–2027 Maksym Shekhovtsov. Все права защищены.
