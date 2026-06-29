# EventLogView

**Windows event log forensic viewer — made by Safa & Diff**

A fast, self-contained GUI tool that parses Windows `.evtx` logs for threat-relevant events and displays them in a sortable, filterable table. No dependencies, no installation — single portable `.exe`.

---

## Features

- Parses **10 Windows event logs** simultaneously on a background thread
- Covers Security, System, Application, PowerShell (Classic + Operational), Kernel-PnP, Firewall, WMI Activity, Windows Defender, and PCA logs
- Threat levels: **Critical / High / Medium / Low**
- Per-column filtering via right-click on any column header
- Sortable by any column (multi-column sort supported)
- Boot-session filter — show only events from the current boot
- UTC / local time toggle
- Export results to CSV (all rows or filtered subset)
- Embedded **Poppins** font, DirectX 11 renderer — no runtime dependencies

---

## Detected Event Categories

| Category | Source Log | Threat |
|---|---|---|
| Audit Log Cleared | Security | Critical |
| USN Journal Deleted | Application | Critical |
| System Log Cleared | System | Critical |
| System Time Changed | Security | High |
| Service Installed | Security | High |
| New Service Installed | System | High |
| Scheduled Task Created | Security | High |
| User Account Created | Security | High |
| User Added to Security Group | Security | High |
| Logon Using Explicit Credentials | Security | High |
| PS Engine Started / Pipeline Executed | PowerShell | High |
| Script Block Logged (keyword match) | PS Operational | High |
| WMI Event Consumer Created | WMI Activity | High |
| Firewall Rule Deleted | Firewall | High |
| Malware Detected | Defender | High |
| Malware Remediation Failed | Defender | High |
| Process Creation | Security | Medium |
| Script Block Logged | PS Operational | Medium |
| Module Pipeline Executed | PS Operational | Medium |
| Device / Driver events | Kernel-PnP | Medium |
| PCA Executable | PCA | Medium |
| Malware Action Taken | Defender | Medium |
| Failed Logon | Security | Low |
| Application Error / Hang | Application | Low |

---

## Requirements

- Windows 10 / 11 x64
- Administrator privileges (UAC prompt appears automatically)
- DirectX 11 capable GPU (any modern system qualifies)

---

## Usage

1. Launch `EventLogView.exe` — UAC prompt will request elevation
2. The tool scans `C:\Windows\System32\winevt\Logs\` automatically on startup
3. Results appear after parsing completes
4. **Right-click any column header** to filter by that column
5. Use the **Critical / High / Medium / Low** checkboxes to filter by threat level
6. **Boot session only** — restricts results to the current boot session
7. **File → Export** to save results as CSV

---
---

# EventLogView

**Форензик-просмотрщик журналов событий Windows — сделано Safa & Diff**

Быстрый автономный GUI-инструмент, который парсит файлы `.evtx` на предмет угроз и отображает результаты в сортируемой, фильтруемой таблице. Без зависимостей, без установки — один портативный `.exe`.

---

## Возможности

- Парсит **10 журналов событий Windows** одновременно в фоновом потоке
- Охватывает Security, System, Application, PowerShell (Classic + Operational), Kernel-PnP, Firewall, WMI Activity, Windows Defender и PCA
- Уровни угроз: **Critical / High / Medium / Low**
- Фильтрация по каждому столбцу через правый клик на заголовке
- Сортировка по любому столбцу (поддерживается многоколоночная сортировка)
- Фильтр по сессии загрузки — показывает только события текущего бута
- Переключение UTC / локальное время
- Экспорт в CSV (все строки или только отфильтрованные)
- Встроенный шрифт **Poppins**, рендерер DirectX 11 — без рантайм-зависимостей

---

## Детектируемые категории событий

| Категория | Журнал | Угроза |
|---|---|---|
| Audit Log Cleared | Security | Critical |
| USN Journal Deleted | Application | Critical |
| System Log Cleared | System | Critical |
| System Time Changed | Security | High |
| Service Installed | Security | High |
| New Service Installed | System | High |
| Scheduled Task Created | Security | High |
| User Account Created | Security | High |
| User Added to Security Group | Security | High |
| Logon Using Explicit Credentials | Security | High |
| PS Engine Started / Pipeline Executed | PowerShell | High |
| Script Block Logged (ключевые слова) | PS Operational | High |
| WMI Event Consumer Created | WMI Activity | High |
| Firewall Rule Deleted | Firewall | High |
| Malware Detected | Defender | High |
| Malware Remediation Failed | Defender | High |
| Process Creation | Security | Medium |
| Script Block Logged | PS Operational | Medium |
| Module Pipeline Executed | PS Operational | Medium |
| Device / Driver events | Kernel-PnP | Medium |
| PCA Executable | PCA | Medium |
| Malware Action Taken | Defender | Medium |
| Failed Logon | Security | Low |
| Application Error / Hang | Application | Low |

---

## Требования

- Windows 10 / 11 x64
- Права администратора (UAC-запрос появляется автоматически)
- GPU с поддержкой DirectX 11 (любой современный компьютер)

---

## Использование

1. Запустить `EventLogView.exe` — появится UAC-запрос на повышение прав
2. Инструмент автоматически сканирует `C:\Windows\System32\winevt\Logs\` при старте
3. Результаты появляются после завершения парсинга
4. **Правый клик на заголовке столбца** — открывает фильтр по этому столбцу
5. Чекбоксы **Critical / High / Medium / Low** — фильтрация по уровню угрозы
6. **Boot session only** — только события текущего сеанса загрузки
7. **File → Export** — сохранить результаты в CSV

---


