# WHEA Check

Portable Windows Hardware Error Architecture (WHEA) monitor for the system tray.  
Version **1.1.0** · Author: **Maksym Shekhovtsov** · © 2026 Maksym Shekhovtsov. All rights reserved.

[English](#english) · [Français](#français) · [Русский](#русский)

---

## English

[↑ Back to top](#whea-check)

WHEA Check is a lightweight portable utility that runs in the Windows system tray and monitors hardware errors reported by Windows Hardware Error Architecture (WHEA).

### Features

- Monitors `Microsoft-Windows-WHEA-Logger` events through an event-log subscription; no periodic hardware polling.
- Identifies related hardware from structured event data (PCI/PCIe, Root Port, connected devices, NVMe drives) without hard-coding a PC model.
- Decodes PCI Express Advanced Error Reporting (AER) registers for the confirmed WHEA-Logger Event ID 17 version 1 schema.
- Shows focus-stealing-free pop-up notifications with duplicate grouping and overflow handling.
- Writes plain-text monthly event logs and a diagnostic log next to the EXE.
- Supports light and dark themes, DPI scaling and Windows high contrast.
- Embeds three complete interface languages — English, Français, Русский — with automatic Windows-language selection and instant switching in Settings without restarting monitoring. No language DLLs or external translation files are used.
- Portable: one `WHEACheck.exe`, no installation, no administrator rights, no registry changes, no telemetry, no internet connection.

### Requirements

- Windows 10 or Windows 11.
- .NET Framework 4.8.
- A writable folder for `WHEACheck.exe` and its data files. Administrator rights are not required.

### Launch and download

Download `WHEACheck.exe` directly from [latest release](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases/latest/download/WHEACheck.exe), or browse [all releases](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases). To report a problem, use [Issues](https://github.com/ShekhovtsovMaksym/WHEA-Check/issues).

Place `WHEACheck.exe` in a separate writable folder and run it. The application goes straight to the system tray and creates `Logs\`, `state.ini` and, when settings are saved, `settings.ini` beside the EXE. Double-click the tray icon to open the last error or the current service notice.

Optional autostart: **Settings → System → Start with Windows** creates a shortcut for the current user in the Startup folder (no registry changes). The **Display language** list offers Automatically (Windows), English, Français and Русский.

WHEA Check records Windows WHEA events and does not claim to identify the exact cause of a hardware failure or to match every internal counter of diagnostic tools such as HWiNFO.

### System tray states

- **Green, check mark** — monitoring active, no errors recorded this session.
- **Amber, exclamation mark** — confirmed corrected hardware errors.
- **Red, cross** — confirmed uncorrected (severe) hardware errors.
- **Blue, question mark** — events with an undetermined correction state.
- **Gray, dash** — monitoring unavailable; subscription recovery is in progress.

### Logs

- `Logs\WHEA-YYYY-MM.log` — hardware events, one block per event, UTF-8, one file per calendar month. Contains event details, hardware/topology, PCI Express parameters, AER decode, the original Windows message and additional data. Records are written in the selected interface language; existing blocks are not rewritten after a language change.
- `Logs\Diagnostic.log` — internal diagnostic messages, rotated at 1 MB.
- On a file error the event is not confirmed and the checkpoint is not advanced; writes are retried with limits and the state is reported to the user.

### Author

**Maksym Shekhovtsov** — author and developer.  
© 2026 Maksym Shekhovtsov. All rights reserved.

---

## Français

[↑ Retour en haut](#whea-check)

WHEA Check est un utilitaire portable léger qui fonctionne dans la zone de notification de Windows et surveille les erreurs matérielles signalées par Windows Hardware Error Architecture (WHEA).

### Fonctionnalités

- Surveille les événements `Microsoft-Windows-WHEA-Logger` via un abonnement au journal d’événements, sans interrogation périodique du matériel.
- Identifie le matériel associé à partir des données structurées de l’événement (PCI/PCIe, Root Port, périphériques connectés, disques NVMe) sans dépendre d’un modèle de PC.
- Décode les registres PCI Express Advanced Error Reporting (AER) pour le schéma confirmé WHEA-Logger Event ID 17 version 1.
- Affiche des notifications surgissantes sans voler le focus, avec regroupement des doublons et gestion du débordement.
- Enregistre des journaux texte mensuels des événements et un journal de diagnostic à côté de l’EXE.
- Prend en charge les thèmes clair et sombre, la mise à l’échelle DPI et le contraste élevé de Windows.
- Intègre trois langues complètes — Français, English, Русский — avec choix automatique selon la langue de Windows et changement immédiat dans les paramètres sans redémarrer la surveillance. Aucune DLL de langue ni fichier de traduction externe n’est utilisé.
- Portable : un seul `WHEACheck.exe`, sans installation, sans droits d’administrateur, sans modification du Registre, sans télémétrie et sans connexion Internet.

### Configuration requise

- Windows 10 ou Windows 11.
- .NET Framework 4.8.
- Un dossier accessible en écriture pour `WHEACheck.exe` et ses fichiers de données. Les droits d’administrateur ne sont pas nécessaires.

### Lancement et téléchargement

Téléchargez directement `WHEACheck.exe` depuis la [dernière version](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases/latest/download/WHEACheck.exe), ou consultez [toutes les versions](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases). Pour signaler un problème, utilisez [Issues](https://github.com/ShekhovtsovMaksym/WHEA-Check/issues).

Placez `WHEACheck.exe` dans un dossier accessible en écriture distinct et lancez-le. L’application passe directement dans la zone de notification et crée `Logs\`, `state.ini` et, à l’enregistrement des paramètres, `settings.ini` à côté de l’EXE. Double-cliquez sur l’icône pour ouvrir la dernière erreur ou le message de service en cours.

Démarrage automatique facultatif : **Paramètres → Système → Démarrer avec Windows** crée un raccourci pour l’utilisateur actuel dans le dossier Démarrage (sans modification du Registre). La liste **Langue de l’interface** propose Automatiquement (Windows), English, Français et Русский.

WHEA Check enregistre les événements WHEA de Windows et ne prétend pas déterminer avec certitude la cause exacte d’une panne matérielle ni reproduire tous les compteurs internes d’outils comme HWiNFO.

### États de l’icône dans la zone de notification

- **Vert, coche** — surveillance active, aucune erreur enregistrée pendant cette session.
- **Ambre, point d’exclamation** — erreurs matérielles corrigées confirmées.
- **Rouge, croix** — erreurs matérielles non corrigées (graves) confirmées.
- **Bleu, point d’interrogation** — événements dont l’état de correction est indéterminé.
- **Gris, tiret** — surveillance indisponible ; rétablissement de l’abonnement en cours.

### Journaux

- `Logs\WHEA-YYYY-MM.log` — événements matériels, un bloc par événement, UTF-8, un fichier par mois calendaire. Contient les détails de l’événement, le matériel et la topologie, les paramètres PCI Express, le décodage AER, le message Windows d’origine et les données supplémentaires. Les enregistrements utilisent la langue d’interface sélectionnée ; les blocs existants ne sont pas réécrits après un changement de langue.
- `Logs\Diagnostic.log` — messages de diagnostic internes, rotation à 1 Mo.
- En cas d’erreur d’écriture, l’événement n’est pas confirmé et le point de contrôle n’avance pas ; les tentatives sont limitées et l’état est signalé à l’utilisateur.

### Auteur

**Maksym Shekhovtsov** — auteur et développeur.  
© 2026 Maksym Shekhovtsov. Tous droits réservés.

---

## Русский

[↑ В начало](#whea-check)

WHEA Check — лёгкая портативная утилита для системного трея Windows, которая отслеживает аппаратные ошибки Windows Hardware Error Architecture (WHEA).

### Возможности

- Подписка на события `Microsoft-Windows-WHEA-Logger` через журнал событий Windows без периодического опроса оборудования.
- Определение связанного оборудования по структурированным данным события (PCI/PCIe, Root Port, подключённые устройства, накопители NVMe) без привязки к конкретной модели ПК.
- Расшифровка регистров PCI Express Advanced Error Reporting (AER) для подтверждённого шаблона WHEA-Logger Event ID 17 версии 1.
- Всплывающие уведомления без захвата фокуса, с группировкой повторных событий и обработкой переполнения.
- Текстовые месячные журналы событий и диагностический журнал рядом с EXE.
- Светлая и тёмная темы, поддержка масштабирования DPI и высокой контрастности Windows.
- Три полных языка интерфейса — Русский, English, Français — с автоматическим выбором по языку Windows и мгновенным переключением в настройках без перезапуска мониторинга. Внешние языковые DLL и файлы переводов не используются.
- Портативность: один `WHEACheck.exe`, без установки, прав администратора, изменений реестра, телеметрии и подключения к интернету.

### Системные требования

- Windows 10 или Windows 11.
- .NET Framework 4.8.
- Доступная для записи папка для `WHEACheck.exe` и файлов данных. Права администратора не требуются.

### Запуск и загрузка

Скачайте `WHEACheck.exe` напрямую: [WHEACheck.exe](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases/latest/download/WHEACheck.exe); все выпуски доступны на странице [Releases](https://github.com/ShekhovtsovMaksym/WHEA-Check/releases). Чтобы сообщить о проблеме, откройте [Issues](https://github.com/ShekhovtsovMaksym/WHEA-Check/issues).

Поместите `WHEACheck.exe` в отдельную доступную для записи папку и запустите. Приложение сразу уходит в системный трей и создаёт рядом с EXE папку `Logs\`, файл `state.ini`, а при сохранении настроек — `settings.ini`. Двойной клик по значку открывает последнюю ошибку или текущее служебное сообщение.

Автозагрузка по желанию: **Настройки → Система → Запускать вместе с Windows** создаёт ярлык текущего пользователя в папке «Автозагрузка» (реестр не изменяется). В списке **Язык интерфейса** доступны «Автоматически (Windows)», Русский, English и Français.

WHEA Check регистрирует события WHEA Windows и не обещает абсолютной точности определения причины неисправности оборудования или совпадения со всеми внутренними счётчиками программ вроде HWiNFO.

### Состояния значка в трее

- **Зелёный, галочка** — мониторинг активен, ошибок за сеанс нет.
- **Янтарный, восклицательный знак** — подтверждённые исправленные аппаратные ошибки.
- **Красный, крест** — подтверждённые неисправленные (серьёзные) аппаратные ошибки.
- **Синий, вопросительный знак** — события с неопределённым состоянием исправления.
- **Серый, черта** — мониторинг недоступен, выполняется восстановление подписки.

### Журналы

- `Logs\WHEA-YYYY-MM.log` — аппаратные события, один блок на событие, UTF-8, один файл на календарный месяц. Содержит сведения о событии, оборудовании и топологии, параметры PCI Express, расшифровку AER, оригинальное сообщение Windows и дополнительные данные. Записи ведутся на выбранном языке интерфейса; старые блоки при смене языка не переписываются.
- `Logs\Diagnostic.log` — внутренние диагностические сообщения, ротация при 1 МБ.
- При ошибке записи событие не подтверждается и checkpoint не продвигается; повторные попытки ограничены, состояние сообщается пользователю.

### Автор

**Maksym Shekhovtsov** — автор и разработчик.  
© 2026 Maksym Shekhovtsov. Все права защищены.
