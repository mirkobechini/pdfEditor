# Known Issues & Technical Debt

> **Scopo:** Tracciare bug minori, debito tecnico e miglioramenti che non hanno rilevanza architetturale (non vanno in `ADR.md`).  
> **Aggiornato:** 2026-11-28 (riconciliato con lo stato reale del codice e con l'audit di fine novembre — molte voci sotto erano ferme a settembre/ottobre e non riflettevano più il codice)

---

## ✅ Risolte in v0.1.35 (Sep 2026)

| Issue | Fix                                                                                                                                                          |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| B3    | Google login desktop (JWT sync corretto)                                                                                                                     |
| B4    | Startup page fallback rimosso (no silent passthrough)                                                                                                        |
| B5    | Wizard finish va a `/login` invece di `/app`                                                                                                                 |
| T3    | Migration auto-detect colonne mancanti                                                                                                                       |
| B2    | Replace text su web/desktop/mobile (preserva formato)                                                                                                        |
| #712  | Keep-warm 14min invece di 5min (fix compute exhaustion)                                                                                                      |
| #714  | CI release-desktop parte subito (no timeout 15min)                                                                                                           |
| CVE   | Security fix @xmldom/xmldom DoS vulnerability                                                                                                                |
| #718  | Mobile: auto-refresh 401 gestisce formato errore {code, detail}                                                                                              |
| #725  | Desktop: 500 su /pdfs — `_add_missing_columns` popola NULL con default                                                                                       |
| #727  | Desktop: download sidecar 403 — `syncResult` per token locale dopo login Google                                                                              |
| #728  | Upload cloud 403 CSRF — esentato CSRF per richieste Bearer-authenticated                                                                                     |
| #732  | Rename PDF: `Sidebar.tsx` salva via `updateMetadata(id, { new_filename })`                                                                                   |
| #733  | Merge CSRF: `_fetch` garantisce `X-CSRF-Token` prima dei POST state-changing                                                                                 |
| #736  | Test E2E merge riabilitato + `e2e/**` nei paths CI + license enforcement off                                                                                 |
| #737  | Merge/split S3: `pdf_merge_split_service` usa `get_file_content()` (S3-aware)                                                                                |
| #749  | K5: auth offline — profilo utente salvato in cache per uso offline                                                                                           |
| #757  | Google login CI: `verify_oauth2_token` chiamato anche con audience vuota                                                                                     |
| #761  | Refactor unify: web re-exporta tauri/error-map dal shared; `api.ts` web ripristinato originale cookie-based (il re-export shared rompeva login/register e2e) |
| #1027 | Mobile: lag al cambio tab Home↔Impostazioni — `enableFreeze()` di react-native-screens all'avvio + `React.memo` su `SettingsScreen` in `MainTabs` (PR #1028) |
| #990  | Desktop (giro #990): sync non ricarica i PDF eliminati dal cloud (dialog Elimina/Tieni in locale, PR #1019), deletePdf default sicuro `local` invece di `both` (PR #1023), installer + loader definitivi — start-up 3 step, dialog "Sync completato", fallback 20s, smoke test sidecar (PR #1026) |

---


## ✅ Risolte il 09/11 (giro test funzionali Deep Agent)

| Issue | Fix |
| ----- | ---- |
| DA-1 | 401 "User not found" in chat con test verde: era una chiave VECCHIA nel keystore, non quella appena creata. Fix: `test_connection` replica la CHIAMATA REALE (`chat/completions`, max_tokens=1) oltre a `/auth/key` — non può più dire OK se la chat fallisce |
| DA-2 | Errori provider ora leggibili e diagnosticabili: `provider:modello` + da dove arriva la chiave (keystore/env/assente, mascherata) + URL + corpo grezzo. Il `label` di `/auth/key` NON viene mostrato (era un frammento di chiave) |
| DA-3 | Modello in uso visibile in chat: evento SSE `[MODEL] provider:modello` + badge nell'header |
| DA-4 | Impostazioni: prima scrollava tutta la pagina con la sidebar → `h-screen`+`overflow-hidden`, `main` scrolla da solo, sidebar con scroll proprio; scrollbar custom |
| DA-5 | Chiave incollata sporca (spazi/newline/virgolette/prefisso `Bearer `): `keystore.clean_key()` in lettura e scrittura |
| DA-6 | `leggi_pdf`/`riassumi`/`estrai`/`confronta` con un percorso ASSOLUTO fuori workspace: prima FileNotFoundError mostrato come "errore del provider"; ora la ricerca è sandbox alla workspace e risponde "file non trovato..." coi file disponibili |
| DA-7 | HITL `scrivi_output` illeggibile ("Tool execution requires approval Args:{...}") → "Scrivi il file output/note.txt con il testo 'ciao'" |
| DA-8 | `compress`: ora chiede il livello (leggera/media/forte) e l'HITL lo mostra; prima comprimeva in silenzio con default |
| DA-9 | Conversione errata (ha firmato un PDF al posto di convertire un JPG): regola prompt "se manca lo strumento giusto NON eseguire un'azione diversa" |
| DA-10 | Chat con scrollbar orizzontale / testo che sborda → pannello 440px adattivo, `break-words`, niente overflow-x, blocchi di codice scrollabili internamente |

### Cloud sync — report scorretto (segnalato da Mirko 09/11) ✅

- **Sintomo:** con 3 file locali sincronizzati con il cloud, il report di sync continua a dare **0** su caricati, scaricati e saltati.
- **Causa reale (trovata 28/11):** NON è un bug di conteggio. `syncAll()` ritorna correttamente tutti zeri quando non c'è nulla da caricare/scaricare — è lo stato stazionario normale dopo il primo sync, non un errore. La UI mostrava quegli zeri nudi senza contesto, indistinguibile da un sync rotto.
- **Fix:** desktop (dialog "Sync completato") e mobile (snackbar in `SettingsScreen`) mostrano ora "Tutto già sincronizzato" invece dei contatori vuoti quando non c'è nulla da fare.
- **Stato:** ✅ Risolto (issue #1072, PR #1073).

### Viewer PDF desktop — testo non selezionabile/cercabile (causa reale "OCR sembra non funzionare") — APERTO 10/11

- **Sintomo:** dopo l'OCR, né Ctrl+F né la selezione col mouse trovano il testo (sia via deep agent sia via il pulsante OCR in-app).
- **Causa reale:** NON è l'OCR. `PdfViewer.tsx` renderizza la pagina SOLO su `<canvas>` e non monta il **text layer** di pdf.js → in app NESSUN PDF (nemmeno uno già testuale) è selezionabile/cercabile: il testo disegnato su canvas non è nel DOM, quindi il Ctrl+F del browser non lo trova.
- **Verifica:** pdf.js 3.11.174 (versione usata) estrae correttamente il testo OCR invisibile da `getTextContent` (testato localmente: `PAROLA_RICERCABILE_INVISIBILE` presente). Quindi il file OCR è buono; manca il supporto selezione/ricerca nel viewer.
- **Fix necessario (feature):** aggiungere il text layer di pdf.js in `PdfViewer` — FATTO (testo selezionabile/Ctrl+F per qualunque PDF).
- **Qualità OCR su scan reali (19/11, Mirko) — CHIUSO come da decisione Mirko.** OCRmyPDF integrato (strada A) e validato in locale sul file reale: riconoscimento e allineamento corretti per il testo stampato (es. intestazione "REPUBBLICA ITALIANA / MINISTERO..."). Limite noto: su calligrafie/testo decorativo dentro cornici (es. diplomi) il motore non legge (è lo stesso limite di Adobe/Tesseract base).
- **⬆️ Miglioria futura possibile (registrata 19/11):** per leggere anche calligrafie/firme/dati in documenti decorativi servirebbe un **OCR a IA** (Google Vision / Azure Form Recognizer / Amazon Textract) come servizio esterno a pagamento, oppure un preprocessing avanzato (deskew+enhance) — NON nel sidecar. Da valutare se necessario.
- **Licenze OCR**: documentate in `THIRD_PARTY_NOTICES.md` (Ghostscript AGPL-3.0 con nota, tesseract/qpdf Apache-2.0, ocrmypdf/pikepdf MPL-2.0, img2pdf LGPL-3.0).
- **Workaround per verificare subito l'OCR:** aprire `output/*_ocr.pdf` in un viewer esterno (Adobe/Chrome/Okular) → il testo è selezionabile.

### Deep Agent — feature request (Mirko 09/11)
- **Aprire in app i file del deep agent**: i file che il deep agent manipola/vede nella workspace (es. il risultato OCR in `output/`) dovrebbero potersi aprire direttamente nell'editor PdfEditor, senza doverli ricaricare ogni volta. Da progettare: selezione file dell'agent → apertura nel viewer (probabilmente via un elenco dei file della workspace con "Apri" che chiama l'apertura del PDF esistente in app).

### Deep Agent — bug aperti / futuri

- **OCR su file del workspace** risponde "PDF not found": 🟡 **probabilmente già risolto** — verificato 26/11, `ocr_pdf` in `pdf_ops.py` usa `_resolve_workspace_pdf_path` come tutti gli altri tool (refactor pattern-wide, nota in testa al file). Da confermare con un test reale prima di chiudere definitivamente.
- **Convertitore immagine→PDF** (`convert_image_to_pdf`): ✅ **Fatto** (issue #1067, PR #1068, 27/11) — tool aggiunto seguendo lo stesso pattern di `convert_docx_to_pdf` (Pillow + PyMuPDF).
- **Split in cartella `x-split`**: ✅ VERIFICATO OK da Mirko (09/11) — la cartella viene creata come da requisito (chiuso).

### Render "Auto-Deploy: After CI Checks Pass" non funziona con GitHub Actions — frontend e backend erano fermi a build vecchie ✅

**Descrizione:** né il frontend web (`pdeditor-frontend`, fermo dal 19 settembre) né il backend (`pdeditor-api`, mancavano le route OCR/Annotazioni/Condivisione) si ridistribuivano automaticamente, nonostante decine di merge su `main` con CI verde. Causa: Render legge la Commit Status API classica di GitHub, che i workflow nativi di GitHub Actions non popolano (solo la Checks API più recente). Vedi `LESSONS_LEARNED.md` per il dettaglio tecnico completo.
**Fix parziale (codice):** aggiunto `.github/workflows/render-status.yml`, che dopo ogni push su `main` ripubblica il risultato della Checks API come status classico — ha sbloccato l'auto-deploy del frontend nei tentativi successivi (non ha funzionato al primo tentativo, sembra che Render vada rivalutato con un secondo push/status dopo il primo).
**Fix applicato (backend):** redeploy manuale triggerato dal developer (2026-09-28) — **verificato via `GET /openapi.json`**: tutte le route `/pdfs/{id}/ocr`, `/pdfs/{id}/annotations`, `/pdfs/{id}/share*` ora presenti (60 route totali, da 41). OCR, annotazioni e condivisione via link ora funzionanti in produzione su tutte le piattaforme.
**Da valutare per il futuro:** disattivare "After CI Checks Pass" su Render (sia frontend che backend) e usare l'auto-deploy diretto su push, dato che la branch protection di GitHub già garantisce che solo codice con CI verde arrivi su `main` — eviterebbe di dover ripetere un deploy manuale o affidarsi al workflow-ponte ogni volta.
**Stato:** ✅ Risolto per questa release (frontend e backend entrambi aggiornati e verificati, 2026-09-28). Il meccanismo di fondo resta fragile — vedi nota sopra.

### `mobile/android/` (progetto nativo generato) disallineato da `app.json`

**Descrizione:** `mobile/android/app/build.gradle` ha `versionCode 5` / `versionName "0.2.3"`, mentre `mobile/app.json` dichiara `versionCode: 7` / `version: "0.2.4"`. La cartella `android/` (generata da `expo prebuild`, committata) non è stata rigenerata dopo gli ultimi bump di versione in `app.json`.
**Impatto:** una build locale (`expo run:android` o `gradlew assembleDebug`) usa i valori del progetto nativo, non quelli di `app.json` — imballa un versionCode/versionName vecchio a meno di rilanciare `expo prebuild` prima.
**Aggiornamento 28/11:** il gap si è **allargato** (era 3 vs 5, ora 5 vs 7) — nessuno ha ancora rilanciato `expo prebuild` dopo i bump successivi. Rilevante ORA se si procede con una build mobile nativa locale (vedi richiesta di rilascio in corso).
**Fix consigliato:** rilanciare `npx expo prebuild --platform android` (o aggiornare `build.gradle` a mano) prima della prossima build/release nativa.
**Stato:** ⏳ Aperto, non bloccante per lo sviluppo (Metro/Fast Refresh/EAS Build funzionano comunque — EAS legge `app.json`, non `build.gradle`).

### Branch `feature/parity-desktop` orfano su GitHub

**Descrizione:** branch remoto con 18 commit propri, **88 commit indietro** rispetto a `dev`, ultimo commit 2026-09-20. Conteneva un tentativo precedente (probabilmente superato) di OCR/annotazioni/condivisione desktop+mobile e della pagina "Browse documents" desktop.
**Trovato:** durante un audit di branch/issue attivi (2026-09-27).
**Stato:** ✅ Risolto (2026-10-03) — branch eliminato insieme alla pulizia generale dei branch mergiati; su `origin` restano solo `dev` e `main`.

### K6 — Disinstallazione non cancella dati utente in %APPDATA%

**File:** `desktop/src-tauri/installer.nsh`  
**Descrizione:** L'uninstall di NSIS cancella solo i file in `C:\Program Files\PdfEditor/`, non i dati utente in `%APPDATA%/PdfEditor/` (PDF, DB SQLite, secret.key). Reinstallando l'app, i vecchi PDF e utenti sono ancora presenti.

**Comportamento:** Voluto — è lo standard Windows (Chrome, Discord, Spotify fanno lo stesso). I dati utente sono separati dall'applicazione.

**Se in futuro si volesse cambiare:** Aggiungere una MessageBox in `NSIS_HOOK_PREUNINSTALL` che chiede "Vuoi cancellare anche i tuoi PDF e dati utente?" e, se confermato, cancella `%APPDATA%/PdfEditor/`.

**Stato:** Non pianificato.

### M5 — Google login mobile "accesso negato" (issue #796) ✅

**File:** `mobile/src/components/GoogleLoginButton.tsx`
**Descrizione:** Il login Google su mobile falliva con "accesso negato". Il backend in produzione era aggiornato (fix Android client ID), ma il flusso `expo-auth-session` non completava l'autenticazione.
**Causa:** (1) `GOOGLE_ANDROID_CLIENT_ID` non configurato nel backend in produzione; (2) mancava `maybeCompleteAuthSession()`; (3) mancava lo scheme `com.mirkobechini.pdfeditor` in `app.json`; (4) il redirect URI Android (`com.mirkobechini.pdfeditor:/oauthredirect`) non era configurato in Google Cloud Console.
**Fix:** configurato `GOOGLE_ANDROID_CLIENT_ID` in produzione, aggiunto `maybeCompleteAuthSession()`, aggiunto scheme in `app.json`, configurato redirect URI in Google Cloud Console.
**Stato:** ✅ Risolto (issue #796). Vedi LESSONS_LEARNED.

### M6 — Lag nel passaggio tra Home e Settings (issue #801) ✅

**File:** `mobile/src/hooks/useCloudSync.ts`, `mobile/src/screens/*.tsx`
**Descrizione:** L'app laggava quando si passava tra la tab Home (editor) e Settings (impostazioni) e viceversa.
**Causa:** `useCloudSync` era istanziato **3 volte** (HomeScreen, SettingsScreen, OnboardingWizard), ognuna con il proprio sync all'avvio → sync duplicati che bloccavano il thread JS. Inoltre `useFocusEffect` ricaricava i PDF a ogni focus con spinner.
**Fix:** creato `CloudSyncContext` provider che condivide una singola istanza di `useCloudSync`. Le schermate ora usano `useCloudSyncContext()`. Aggiunto `useCallback` per l'inline function in MainTabs e `freezeOnBlur: true`.
**Stato:** ✅ Risolto (issue #801, PR #802).

### M7 — Home screen: spinner infinito se il sync non parte (issue #866) ✅

**File:** `mobile/src/screens/HomeScreen.tsx`
**Descrizione:** Al riavvio dell'app (login automatico da sessione ripristinata), la Home restava bloccata sullo spinner a schermo intero all'infinito, anche se i PDF locali erano già stati caricati correttamente.
**Causa:** `loading` partiva `true` e veniva messo a `false` **solo** dentro `loadPdfs()`, chiamata unicamente al completamento della sincronizzazione cloud (transizione `isSyncing: true → false`). Se il sync non partiva mai (offline, disabilitato, o semplicemente non ancora avviato), quella transizione non si verificava mai e lo spinner restava visibile per sempre — nonostante `useFocusEffect` avesse già caricato e mostrato i PDF locali in `pdfs` (ma non toccava `loading`, per design, per evitare il flicker dello spinner ad ogni focus, vedi M6).
**Fix:** `useFocusEffect` ora chiama `setLoading(false)` nel `.finally()` del primo caricamento locale, così lo spinner iniziale si chiude non appena i PDF locali sono pronti, indipendentemente dal sync cloud.
**Stato:** ✅ Risolto (issue #866).

### OCR — Binary `tesseract` incluso nel sidecar desktop (issue #829, fix #831) ✅

**File:** `backend/app/core/tesseract.py`, `backend/app/services/pdf_service.py`, `desktop/build-sidecar.ps1`, `desktop/build-sidecar.sh`, `desktop/run_backend.py`
**Descrizione:** La funzione OCR richiede il binary `tesseract` (motore OCR) oltre alla libreria Python `pytesseract`. Il binary **non** è incluso nel sidecar PyInstaller del desktop, quindi l'OCR desktop falliva con `503 OCR_UNAVAILABLE` se l'utente non aveva tesseract installato a parte.
**Fix:** Il binary `tesseract` + i language pack (eng/ita/fra/deu/spa) sono ora **inclusi nel sidecar PyInstaller** (`tesseract/` + `tessdata/`). `app/core/tesseract.py` centralizza la discovery del binary (PATH, bundle, env var `TESSERACT_CMD`). `run_backend.py` imposta `TESSERACT_CMD` e `TESSDATA_PREFIX` dal bundle. L'utente finale **non deve installare nulla**.
**Stato:** ✅ Risolto (issue #831, PR #832).

### Stampa desktop — riscritta come dialogo custom con stampa silenziosa (issue #8, plan 0138-0139) ✅

**File:** `desktop/frontend/src/components/PrintOptionsModal.tsx`, `desktop/frontend/src/app/app/page.tsx`, `desktop/src-tauri/src/lib.rs`, `desktop/src-tauri/scripts/*.ps1`
**Descrizione:** La stampa in Tauri (WebView2) non funzionava correttamente. Vari tentativi falliti: iframe con blob URL, data URL base64, comando Rust `print_pdf` (apre viewer esterno — rifiutato), modal anteprima in-app (rifiutato), `webview.print()` (stampa tutto il DOM), canvas clone + `<img>` overlay senza attesa (anteprima bianca per timing — window.print() invocato prima che il browser finisse di decodificare l'immagine).
**Fix finale:** dopo aver risolto il timing, il dialogo nativo (sia "Browser" di Edge che "System" di Windows) è stato giudicato inadeguato dall'utente (dispersivo / senza anteprima / nessun controllo su pagine e colore). Sostituito con un dialogo di stampa **completamente custom**: anteprima live via pdf.js, scelta stampante/copie/colore/pagine/orientamento/margini, e **stampa silenziosa** — i comandi Rust `list_printers`/`print_pages` invocano script PowerShell (`System.Drawing.Printing.PrintDocument`) senza mai aprire un dialogo di sistema.
**Stato:** ✅ Risolto e verificato in build reale (2026-09-26).

### DOCX → PDF — qualità media (issue #807)

La conversione DOCX→PDF usa **python-docx + reportlab** (web/mobile online, desktop offline via sidecar). Supporta testo e paragrafi con formattazione base. **Limiti noti:**

- Tabelle, immagini e stili complessi possono perdere fedeltà
- Per conversione di alta qualità servirebbe LibreOffice (solo desktop)
- PDF → DOCX NON è in scope (feature futura)

### Stampa PDF — limiti per piattaforma (issue #809)

- **Web**: `window.print()` su iframe — il layout dipende dal browser
- **Desktop**: dialogo di stampa custom con stampa silenziosa via PowerShell (vedi sopra) — non passa più da `window.print()`/iframe
- **Mobile**: `expo-print` stampa il PDF locale (AirPrint). Se il PDF è solo nel cloud (non scaricato localmente), serve prima il download
- iOS non supporta asset URL locali in HTML (ma `printAsync({ uri })` con URI file funziona)

### Auto-login lento all'avvio desktop (plan 0138-0139) ✅

**File:** `shared/src/auth.tsx`, `desktop/frontend/src/app/startup/page.tsx`
**Descrizione:** con una sessione già salvata, l'app mostrava per alcuni secondi la pagina di login prima di reindirizzare automaticamente a `/app`.
**Causa:** `restoreSession()` parte al boot in parallelo con l'avvio del sidecar Python e spesso perde questa "gara" su installazioni fresche — il tentativo falliva silenziosamente.
**Fix:** nuovo `refreshSession()` nel context di autenticazione, richiamato esplicitamente dalla startup page dopo la conferma che backend/DB/API sono pronti; redirect diretto a `/app` se la sessione è valida.
**Stato:** ✅ Risolto e verificato in build reale (2026-09-26).

### `build-sidecar.sh` — due crash `set -u` distinti hanno bloccato la release v0.1.39 su tutte le piattaforme ✅

**File:** `desktop/build-sidecar.sh`
**Descrizione:** (1) `"$TESSERACT_CMD"` referenziato senza fallback sotto `set -u` crashava quando la env var non è settata (sempre vero su CI); (2) risolto quello, `"${BUNDLE_ARGS[@]}"` con array vuoto crashava **solo su bash 3.2** (default macOS, mai aggiornata da Apple) con "unbound variable" — bash 4.4+ (Linux/Windows CI, qualunque bash locale moderno) non ha il problema, il che ha nascosto il bug fino alla prima vera release build su macOS.
**Fix:** `"${TESSERACT_CMD:-}"` per la stringa, `"${BUNDLE_ARGS[@]+"${BUNDLE_ARGS[@]}"}"` per l'array (idioma portabile bash 3.2+). Vedi `LESSONS_LEARNED.md` per la lezione generale su `set -u` + valori opzionali.
**Stato:** ✅ Risolto, release v0.1.39 pubblicata con successo su tutte e 3 le piattaforme (2026-09-28).

### Link di condivisione PDF sempre rotto — 403 CSRF (plan 0138-0139, #C) ✅

**File:** `backend/app/core/csrf.py`, `backend/app/api/v1/share.py`
**Descrizione:** `POST /share/{token}/download` (download pubblico, non autenticato) restituiva sempre `403 CSRF validation failed`. Nessun link di condivisione avrebbe mai funzionato per un visitatore esterno.
**Causa:** `CSRF_EXEMPT_PATHS` è un set di stringhe esatte, incompatibile con un path a segmento dinamico (`{token}`). I test non l'hanno mai intercettato perché `conftest.py` disabilita il CSRF globalmente e `test_share.py` non lo riattivava per testare il percorso reale. Trovato in code review pre-deploy, non da un test manuale.
**Fix:** nuovo meccanismo a prefisso (`CSRF_EXEMPT_PATH_PREFIXES`) per esentare `/share/` (pubblico, nessuna sessione da proteggere). Aggiunto anche rate limiting (10/min per IP) mancante sul download, per evitare brute-force della password di un link protetto.
**Stato:** ✅ Risolto e testato (test di regressione verificato: fallisce senza il fix). **Non ancora testato con un deploy reale.**

---

## 🔵 Debito tecnico

### T2 — Test E2E cross-origin (Playwright) — ✅ PARZIALE

**Descrizione:** 399 test backend (con `TestClient` same-origin) + 938 test desktop (vitest) + 313 test mobile. I test unitari non coprono i flussi cross-origin reali (cookie, CSRF, CORS).  
**Risoluzione prevista:** Playwright (T7).  
**Stato:** ✅ **Parziale (2026-09-12)** — Suite E2E Playwright in `e2e/` con **15 test verdi** (auth, CSRF/CORS, upload PDF, download, delete, merge, cloud sync, token refresh). Job `e2e` aggiunto a `ci-web.yml` con `e2e/**` nei paths. Il backend E2E parte con `DISABLE_LICENSE_ENFORCEMENT=true`. I flussi PDF avanzati (split/reorder/protect) restano fragili in E2E (pdf.js) e coperti da pytest. Vedi `.specs/active/roadmap-test-e2e.md`.

**Nota (2026-09-12):** Il testing E2E del binario desktop Tauri **non è fattibile con Playwright** — Tauri usa WebDriver (Selenium/WebdriverIO) + `tauri-driver`. Se in futuro si vuole testare il binario desktop reale, usare **WebdriverIO + tauri-driver** (richiede build Tauri + sidecar PyInstaller, costoso in CI). I flussi desktop-specifici sono già coperti dai test unitari vitest (938 test).

### T3 — `@swc/helpers` lock file desync

**Descrizione:** `npm ci` fallisce se `package-lock.json` non contiene `@swc/helpers@0.5.23`. Succede quando si installa `@tauri-apps/plugin-dialog` o altri pacchetti che modificano la risoluzione delle dipendenze.
**Soluzione:** `rm package-lock.json && npm install @swc/helpers@^0.5.23 --save-dev && npm ci`
**Prevenzione:** Il preflight check cattura questo errore prima del tag.

### T4 — Tauri CLI via npm: `npm run tauri build` richiede `@tauri-apps/cli` installato

**Descrizione:** Il nuovo sistema di build usa `@tauri-apps/cli` via npm. Se il pacchetto non è installato (es. `npm ci` fallito), la build fallisce.
**Risoluzione prevista:** Il preflight job in CI verifica che `npm ci` + `next build` funzionino prima di avviare la build Tauri.

---

## 📱 Bug/limitazioni mobile

### M4 — Password protect/unlock PDF (F4) ✅

**File:** `mobile/src/services/pdfService.ts`, `mobile/src/screens/ToolsScreen.tsx`
**Descrizione:** Implementato con `@cantoo/pdf-lib@2.8.1` che supporta encryption/decryption. UI in ToolsScreen con dialog per protect (conferma password) e unlock (password singola). Funzionante in APK standalone.
**Stato:** ✅ Risolto (issue #622).

### M3 — `react-native-pdf` non rimonta il viewer per un secondo PDF

**File:** `mobile/src/screens/PdfViewerScreen.tsx`
**Descrizione:** Il viewer non si aggiorna quando si apre un secondo PDF perché il componente non viene rimontato. Fix: `key={refreshKey}` incrementata in `useEffect([pdfId])` **dopo** aver settato `pdfUri`.
**Stato:** Risolto (Build #6). Documentato come pattern obbligatorio.

### M2 — Dynamic import non funziona in APK standalone

**File:** `mobile/src/services/pdfService.ts`, `mobile/src/screens/ScannerScreen.tsx`
**Descrizione:** `await import("expo-file-system")` a runtime non risolve in APK standalone — rompe pdfService e Scanner. **Regola:** SEMPRE import statici.
**Stato:** Risolto (Build #6). Lezione in `LESSONS_LEARNED.md`.

### M1 — `.easignore` pattern non ancorati escludevano `mobile/src/shared/`

**File:** `.easignore` (root)
**Descrizione:** Pattern senza `/` iniziale matchavano a qualsiasi profondità, escludendo `mobile/src/shared/` → Metro non trovava auth/api. Fix: ancorare tutti i pattern con `/` (es. `/shared/`, `/*.png`).
**Stato:** Risolto (Build #5). Documentato in `mobile/ADR.md`.

### M0 — Sync cloud PDF mobile ✅ (parziale)

**File:** `mobile/src/hooks/useCloudSync.ts`, `mobile/src/screens/SettingsScreen.tsx`, `mobile/src/screens/HomeScreen.tsx`
**Descrizione:** Sync bidirezionale implementato (upload/download/conflitti), onboarding wizard, dialog conflitti/import/delete, badge sync in Home, progress bar, trigger all'avvio e background.
**Stato:** ✅ Implementato (issue #619). **Nota:** token JWT scade dopo 1h — refresh automatico implementato in issue #623 (endpoint `/auth/refresh` + retry automatico su tutte le piattaforme).

## 📊 Coverage gaps (non bloccanti)

| Area                       | Coverage              | Bloccante? | Note                                                                                                  |
| -------------------------- | --------------------- | ---------- | ----------------------------------------------------------------------------------------------------- |
| Backend totale             | % non ri-misurata (687 test al 28/11) | ❌ No | 3 failure note sono env-dipendenti in locale (`test_deep_agent_key_flow`/`key_mask`, legate a variabili d'ambiente della macchina, non al codice) — non il `test_seed_super_admin` qui riportato in precedenza, ormai non più valido |
| **Webapp totale**          | % non ri-misurata (≥706 test al 28/11) | ❌ No | Numero cresciuto dalle sessioni successive (issue #1069 ecc.) — percentuale da ri-misurare |
| **Desktop totale**         | % non ri-misurata (1056 test al 28/11) | ❌ No | 193 failure note sono flakiness ambientale jsdom/localStorage in run multi-file (confermato ripetutamente: stesso numero identico su `dev` pulito, nessuna relazione col codice) — percentuale da ri-misurare |
| **Mobile totale**          | % non ri-misurata (379 test al 28/11) | ❌ No | 44/44 suite verdi, zero flakiness — percentuale da ri-misurare |
| Desktop: Settings/Profile  | 51% / 38%             | ❌ No      | Da migliorare (non bloccante)                                                                         |
| Desktop: Wizard/Startup    | 66% / 46%             | ❌ No      | Da migliorare (non bloccante)                                                                         |
| Desktop: PdfViewer         | 81.7%                 | ❌ No      | Rendering PDF.js in jsdom                                                                             |
| Desktop: GoogleLoginButton | 76.31%                | ❌ No      | Redirect flow difficile da testare                                                                    |
| ReorderPagesModal DnD      | 81.17%                | ❌ No      | DnD handlers (@dnd-kit) non copribili in jsdom — richiedono test E2E con Playwright                   |
| Mobile: PositionSelectorNative PanResponder | non coperto | ❌ No | Logica gesture drag/resize (`PanResponder` di RN core) non testabile in jsdom — richiede device/emulatore reale. Verificato manualmente su device fisico (issue #866). |
| Mobile: *FlowDialog (Sign/Annotation/Ocr/Share) | non coperto | ❌ No | Componenti RN Paper con `Dialog`/`Portal` non renderizzabili nel setup RTL di questo progetto (vedi commento in `mobile/src/components/positionMath.ts`). Verificati manualmente su device fisico. |
| Web: ImportExportDialog    | 98.14%                | ❌ No      | Guard `if (!importFile) return` non raggiungibile via UI (bottone import disabled senza file)         |

---

## 🧪 Dipendenze (Dependabot)

> ⚠️ **Questa sezione non mantiene più uno storico per-pacchetto** (le tabelle precedenti, ferme a settembre, erano già completamente superate da una nuova ondata di CVE comparse nel frattempo — Next.js, pypdf, zip/Rust, ecc., tutte diverse da quelle qui sotto). **La fonte di verità è la pagina Dependabot del repo** (`Security → Dependabot` su GitHub, o `gh api repos/mirkobechini/pdfEditor/dependabot/alerts`), non questo file.
>
> **Stato al 28/11:** 11 alert aperti su `main` (1 critical, 2 high, 8 medium), quasi tutti già risolti su `dev` in attesa del prossimo rilascio `dev`→`main` (si chiuderanno da soli), o build-tooling/Rust transitivi non forzabili senza rischiare di rompere la build:
>
> | Pacchetto | Severità | Stato |
> |---|---|---|
> | `zip` (Rust, via tauri-plugin-updater) | 1 critical + 2 | ✅ Già fixato su `dev` (bump tauri core 2.11.5→2.12.7), in attesa del rilascio |
> | `@vitest/mocker` | 4 medium | ✅ Già fixato su `dev` (bump a 4.1.12), dev-only, in attesa del rilascio |
> | `zod`, `glob`, `minimatch` (mobile) | 1 high + 2 medium | ⛔ Annidati in profondità sotto `expo`/`@expo/cli` (build tooling, non spedito nell'app) — in attesa che Expo stesso li aggiorni |
> | `glib` (Rust, via Tauri) | 1 medium | ⛔ Non raggiungibile nemmeno con `cargo update` completo — bloccato dall'ecosistema gtk-rs, forzarlo romperebbe la build Linux |
>
> Risolte nelle sessioni di fine novembre (da 74 a 48 a 11 alert): `next`, `undici`, `sharp`, `vite`/`launch-editor`, `shell-quote`, `pypdf`, `node-forge`, `uuid` — vedi i merge commit su `dev`/`main` per i dettagli, non duplicati qui.

---

## 📝 Note operative

- I bug contrassegnati con **piano** hanno un file `.specs/plans/` corrispondente con dettagli e implementazione step-by-step.
- Questo file va aggiornato quando un bug viene fixato o quando se ne scopre uno nuovo.
- I fix risolti vanno spostati in `CHANGELOG.md`.
- Le **lezioni apprese** (QA, migrazioni, CSRF/CORS, security audit) sono in [`LESSONS_LEARNED.md`](./LESSONS_LEARNED.md).
