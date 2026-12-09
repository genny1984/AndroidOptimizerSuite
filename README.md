# Android Optimizer Suite

Applicazione desktop **Windows Portable (`.exe`)** senza installazione per gestire, ottimizzare e ripulire smartphone e tablet Android (da **Android 5/6** fino ad **Android 15/16**) collegati via **USB**.

---

## Funzionalità Principali

- **Zero Installazione (ADB Portable Integrato):**
  - `adb.exe` e le librerie necessarie sono già inclusi nell'eseguibile portable `AndroidOptimizerSuite.exe` (con supporto anche a `platform-tools/` esterna accanto all'`.exe`).
- **Auto-Polling & Wizard Debug USB Multi-Marca:**
  - Rilevamento automatico ogni 2 secondi dello stato USB (`Nessun dispositivo`, `Non autorizzato`, `Connesso`).
  - Guida passo-passo per **Samsung**, **Xiaomi / Redmi / POCO**, **Google / Motorola**, **OPPO / Realme / OnePlus** e **Huawei / Honor**.
- **Dashboard Dispositivo & Adattamento Automatico:**
  - Mostra Marca, Modello, Versione Android, SDK, Patch di sicurezza, RAM, Storage, Batteria/Temperatura e il metodo di debloat attivo:
    - `SDK >= 26` (Android 8+): `pm uninstall -k --user 0` (ripristino con `cmd package install-existing`)
    - `SDK < 26` (Android 5–7): `pm disable-user --user 0` (ripristino con `pm enable`)
- **Debloater Interattivo & Estrazione APK On-Demand:**
  - Database `bloatware_db.json` suddiviso per produttore (`Google`, `Samsung`, `Xiaomi/MIUI/HyperOS`, `Meta/Partner`, `Generico`) con 3 livelli di sicurezza (**Sicuro**, **Attenzione**, **Sistema** bloccato di default), filtro *App utente / Sideload* e separazione delle app popolari preinstallate.
  - Pulsante manuale **Estrai APK** (`extracted_apks/<MODELLO>/`) con supporto sia per APK singoli sia per Split APK.
- **Backup Obbligatorio & Rollback 1-Click:**
  - Prima di ogni modifica (debloat o animazioni), salva automaticamente uno snapshot JSON in `backups/<MODELLO>_<YYYYMMDD_HHMMSS>.json`. Se il backup fallisce, l'operazione viene annullata.
  - Ripristino 1-click di un singolo pacchetto o dell'intera sessione.
- **Strumenti Extra ADB & Diagnostica:**
  - Scala animazioni UI (`1.0x`, `0.5x`, `0.0x` con backup automatico).
  - Ottimizzazione profonda (`cmd package bg-dexopt-job`, `pm trim-caches`), riavvio in Recovery con conferma.
  - Diagnostica Wi-Fi (banda 2.4/5/6 GHz, Link Speed, DNS, ping Gateway/`1.1.1.1`) e Top processi RAM.
  - Installatore APK / Split APK (`adb install -r` / `adb install-multiple -r`).
  - Console Log ADB in tempo reale e controllo aggiornamenti da GitHub Releases.

---

## Utilizzo Rapido

1. Scarica l'ultima release (`AndroidOptimizerSuite_v1.0.0_win64.zip`) ed estrai `AndroidOptimizerSuite.exe` in una cartella dedicata.
2. Avvia `AndroidOptimizerSuite.exe` *(se Windows SmartScreen mostra un avviso al primo avvio, clicca **Ulteriori informazioni → Esegui comunque**)*.
3. Collega il dispositivo Android con un cavo dati USB e attiva il **Debug USB** seguendo il Wizard sullo schermo.

> **Nota sui file generati:** accanto all'eseguibile verranno create automaticamente le cartelle `backups/` (snapshot JSON di sicurezza) ed `extracted_apks/` (eventuali APK estratti).

---

## Struttura del Repository

```text
Android_Optimizer_Portable/
├── src/
│   ├── app.py              # Interfaccia grafica CustomTkinter e logica schede
│   ├── adb_manager.py      # Gestione portable ADB, polling, diagnostica, estrazione APK
│   ├── backup_manager.py   # Backup pre-modifica obbligatori e rollback JSON
│   └── updater.py          # Controllo e auto-aggiornamento da GitHub Releases
├── bloatware_db.json       # Database multi-marca bloatware e app preinstallate
├── .gitignore
└── README.md
```

---

## Sviluppo e Compilazione (Opzionale)

Se vuoi compilare l'`.exe` dai sorgenti Python in un ambiente virtuale:

```powershell
python -m venv .venv
.\.venv\Scripts\pip.exe install customtkinter pillow pyinstaller
.\.venv\Scripts\pyinstaller.exe --onefile --noconsole --name "AndroidOptimizerSuite" `
  --paths src --add-data "bloatware_db.json;." --add-data "platform-tools;platform-tools" `
  --collect-all customtkinter src\app.py
```
