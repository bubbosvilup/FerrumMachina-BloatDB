# Changelog

## 0.3.0 — copertura HP / ASUS / Lenovo

- 297 voci (+27). Seconda ricerca centrata sui marchi venduti: HP, ASUS, Lenovo.
  - HP: AI Companion, Smart Support / WXP Insights, Sure Run / Sure Sense / ProtectTools nella suite Wolf, AppX Sure Shield AI, telemetria legacy (Customer Experience, Odometer), utility dismesse (Velocity, Sure Connect, Battery Recall), ePrint, System Default Settings, MAC Address Manager.
  - ASUS: ExpertWidget (tasti F1-F4 ExpertBook), Armoury Crate e AURA completi, ROG CustomHotKey, GameFirst, DriverHub, AI Suite, GPU Tweak, Sonic Studio/Radar, vecchie app promozionali.
  - Lenovo: Qira, Smart Storage, Ready For, Service Bridge, Quick Clean, Dock Manager, Legion Accessory Central, X-Rite Color Assistant, componenti Smart Meeting/Smart Appearance, app legacy (Solution Center, Companion, Reach…).
  - Altri: Razer (Synapse, Cortex), GIGABYTE/AORUS, Dirac, Intelligo, Dolby Digital Plus OEM, Intel ME status; varianti di publisher MSI e Samsung confermate da winget-pkgs.
- Identità ricavate da script di debloat pubblici e manifest winget; ancora da collaudare sul campo.

## 0.2.0 — BDB M01/M02

- Schema 2: `match.desktop_name_prefixes` (prefisso + publisher esatto) per prodotti con nome variabile (lingue Office, versioni Norton, WildTangent…); vincolo formale famiglia/modello → produttore.
- `tools/build.py`: validazione completa (chiavi duplicate, identità uniche tra le voci, prefissi generici, ambiti, fonti, versione comune) e generazione dell'aggregato.
- Prima popolazione: 270 voci.
  - Microsoft: app MSN/Bing, Cortana, Suggerimenti, Solitaire, Clipchamp, Teams personale, Copilot, Widget, Outlook nuovo, Dev Home, Power Automate, Xbox, Office in prova, OneDrive, PC Health Check e altre.
  - Terze parti: giochi e app sponsorizzate (Candy Crush, Gameloft, Spotify, Netflix, TikTok…), McAfee, Norton, Avast/AVG, Avira, TotalAV, PUP (Wave, OneLaunch, ByteFence, Segurazo, Driver Support, IObit, toolbar…), WildTangent, Dropbox OEM, ExpressVPN, CyberLink, Corel.
  - OEM: HP, Dell, Lenovo, ASUS, Acer, MSI, Samsung, Toshiba/Dynabook, Fujitsu, Huawei, LG, Surface, Intel, Realtek, Dolby, Waves, Nahimic.
- Identità da ricerca, in attesa di collaudo sul campo.

## 0.1.0 — BDB M00

- Contratto JSON schema 1 e struttura iniziale.
- Database aggregato vuoto; ricerca e popolamento previsti nelle milestone successive.
