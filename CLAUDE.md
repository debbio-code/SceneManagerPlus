# Scene Manager+ — SketchUp 2019 Plugin

Plugin di gestione scene avanzata per SketchUp 2019, in stile "livelli Photoshop":
lista scene riordinabile, cartelle, batch export con watermark logo, naming pattern.

## Stato attuale: Fase 4 completata

Sviluppo in 4 fasi:

1. **Fase 1 — Scaffolding + finestra base con lista scene + selezione/DnD** ✅
2. **Fase 2 — Cartelle (logiche + DnD scene↔cartelle)** ✅
3. **Fase 3 — Settings + naming pattern + Properties dialog** ✅
4. **Fase 4 — Batch export + watermark** ✅

Feature aggiunte fuori-fase (Fase 3):
- **Defer mode** (`Core::Buffer`): tutte le scritture vivono in RAM, un solo
  flush a SU. Bottone in toolbar, auto-flush alla chiusura.
- **Per-scene previews** (`Core::Previews`): PNG persistenti per-modello
  (`~/.scene_manager_plus/previews/<model_guid>/`). Generazione asincrona con
  progress bar.
- **Inline thumbnails** nella lista — dal 2026-09-24 non più un bottone della
  toolbar ma una checkbox in Settings → Interface (flag per-macchina
  `write_default('SceneManagerPlus','show_thumbs')`, arriva al JS come
  `state.show_thumbs`). Il posto in toolbar l'ha preso il Controllo rilievo.
- **Controllo rilievo** (📍 in toolbar, `Core::SurveyCheck`): vedi sezione
  "Controllo rilievo (3D Disto)".
- **Polling 250ms** per syncare in plugin la scena attivata da tab nativi SU.

Feature aggiunte post-Fase 4:
- **Style letter badge** per-row al posto di ⟳: mostra A,B,C... (alfabetico
  su tutti gli stili del modello). Click sx → mini Style Manager; click dx →
  picker per riassegnare lo stile. Vedi "Style management" più in basso.
- **Update from view in toolbar**: l'icona ⟳ è stata spostata dalla row al
  bottone `btn-update` della toolbar, ora opera sulla selezione (anche
  multipla). La row ha solo la lettera stile, non più due trigger di update.

## Documentazione di supporto

- **`docs/SU2019-LESSONS.md`** — Gotcha e pattern di SU 2019 (BGRA pixel
  order, CEF cache, `PAGE_USE_*` per versione, `module_function`, ecc.).
  Consultare quando si tocca composite/export, CEF/HtmlDialog, predicate
  API, settings UI.
- **`docs/RESOLVED-BUGS.md`** — Cronologia bug risolti con sintomo/causa/
  fix. Consultare se un problema "suona familiare", o per capire perché un
  pattern strano nel codice è strano.
- **MCP `eval_ruby` per probing API live** — esiste un server MCP locale
  (repo sibling `debbio-code/SketchUp-Mcp-mhyrr`, in `D:\Claude\sketchup-mcp`)
  che esegue Ruby arbitrario dentro SketchUp via socket. Usarlo per rispondere
  in un turno a "questa API/costante/RenderingOption esiste davvero in SU 2019?"
  invece di scrivere `tools/dump-*.rb` + copia/incolla dalla Ruby Console.
  Dettagli, gotcha di setup e funzione PowerShell `Invoke-SUEval` per il test
  diretto: `docs/SU2019-LESSONS.md` (sezione "MCP per il probing API") e il
  CLAUDE.md del repo MCP. Va avviato da `Extensions → MCP Server → Start Server`
  dopo ogni restart di SU.
  ⚠️ **Prove che SCRIVONO: solo su un file di prova salvato, aperto apposta**,
  mai sul modello su cui l'utente sta lavorando — il 2026-10-10 ne è stato
  corrotto uno ("Save Problem: File Corrupt"). Niente `Sketchup.undo` nelle
  prove (è asincrono, e se la propria operazione non ha cambiato niente si
  porta via l'ultima dell'utente) e mai `abort_operation` su una transparent
  op: vedi "Varianti colore", fatti verificati.

## Decisioni di design

| Tema | Scelta |
|---|---|
| UI | `UI::HtmlDialog` (CEF, SU 2017+) — niente WebDialog legacy |
| Stile finestra principale | `STYLE_UTILITY` (palette sempre sopra viewport, posizione+dimensione persistite affidabilmente — `STYLE_DIALOG` non salva la posizione su SU 2019). Auto-riaprire all'avvio se era aperta (flag `main_dialog_open` via `write_default`, ri-show con timer 0.5s dopo `file_loaded`). Settings/Properties restano `STYLE_DIALOG` (sono modali-ish). |
| Navigazione tastiera | **Solo col focus nella finestra del plugin** (keydown in `app.js`): Freccia Su/Giù = scena precedente/successiva; `PageUp`/`PageDown` = salto di una schermata (`pageJumpTarget`, misurato sulla geometria vera delle row); `Home`/`End` = prima/ultima; **`Ctrl`(o Cmd)`+Freccia Su/Giù` sposta** la scena (singola o multi-contigua sotto lo stesso parent). Tutto lungo l'ordine logico visibile (cartelle chiuse saltate). Fuori dalla finestra i tasti restano a SketchUp, **per scelta dell'utente (2026-09-28)**. ⚠️ **Tentativo abbandonato (v1.1.0, 2026-09-25 → revertito 2026-09-28)**: PagSu/PagGiù come tasti scena anche fuori dalla finestra, via comandi Extensions → Next/Previous scene da legare in Preferences → Shortcuts. **Non regge: SU 2019 non salva le scorciatoie su PageUp/PageDown** — la riassegnazione funziona fino alla chiusura, poi `SharedPreferences.json` non la contiene (non contiene nemmeno i binding nativi PageUp/PageDown → View/Animation/Next-Previous Scene: sono cablati) e al riavvio tornano ai comandi nativi. La J su "Jump to active scene" invece persiste. L'unica alternativa sarebbe intercettare il `WM_COMMAND` 10535/10536 sottoclassando la finestra principale via fiddle: **scartata dall'utente** per il rischio di crash (sgancio alla chiusura di SU). Non riproporre. |
| Posizione scena nuova | `add_from_view` mette la scena nuova **subito sotto quella attiva** (nella stessa cartella se l'attiva è in una cartella) via `SceneModel.place_after`, dentro la stessa operazione (1 Ctrl+Z), anche nel ramo Match Photo (`finalize_native_page`). Per non aprire operazioni annidate (una `start_operation` dentro un'altra chiude la prima in silenzio) gli uid vengono persistiti prima con `persist_uids_for_ids(..., own_op: false)`. |
| Ri-clic sulla scena attiva | `select_page` riassegna `selected_page` anche se la scena è già attiva = "ri-applica scena" (come "Jump to active scene"), **Match Photo comprese** dal 2026-09-25: lo skip per le MP era un residuo della diagnosi smontata (vedi sezione Match Photo). Resta bloccato solo il caso `use_style? && page.style == nil`. |
| Nuova scena da vista | Icona toolbar (📷+) → `SceneModel.add_from_view`. Replica gli override di visibilità layer della pagina attiva (vedi sotto, "Add visible tag"). **Forza tutti gli 8 `FLAG_KEYS` (use_camera, use_style, ecc.) a `true`** dopo `pages.add`, così la nuova scena cattura sempre lo state completo del viewport — `pages.add` da solo rispetta i "Default Scene Properties" globali di SU e se l'utente li ha personalizzati (es. Style/Fog OFF) la scena nascerebbe monca. Scelta UX: il flusso del plugin è "scatta foto completa", non "rispetta i miei default SU". **Se la scena attiva è Match Photo** prende invece il ramo `add_from_view_native` (comando nativo via `send_action`, asincrono → post-processing in timer): vedi sezione "Match Photo". Da lì in poi `add_from_view` ritorna la Page solo nel ramo sincrono — **i chiamanti devono usare il blocco `on_created`**. |
| Update da view (`⟳`) | `SceneModel.update_from_view(id)` costruisce una bitmask `PAGE_USE_*` con lookup difensivo (vedi `docs/SU2019-LESSONS.md`). Per `use_style?` tenta `PAGE_USE_STYLE` → `PAGE_USE_SKETCHCS` → `PAGE_USE_RENDERING_OPTIONS` (fallback piggyback). Per `use_axes?` tenta `PAGE_USE_AXES` → `PAGE_USE_CAMERA`. Script `tools/dump-page-use.rb` per verificare i nomi delle costanti effettivamente esposte dalla SU in uso. **Se lo stile attivo è dirty** (`styles.active_style_changed`), mostra un `UI.messagebox` 3-button YES/NO/CANCEL equivalente al "Warning - Scenes and Styles" nativo: YES → `update_selected_style` poi page.update; NO → mostra istruzioni per "Save as new" via browser (l'API Ruby SU 2019 non lo espone) e abort; CANCEL → toglie il bit style dal mask, salva il resto. Senza questo dialog le modifiche pending allo stile si perdono silenziosamente: `page.update(PAGE_USE_SKETCHCS)` lega la scena allo stile ma non lo flusha. UI: il trigger ⟳ vive nella toolbar (`btn-update`), opera su selezione (anche multipla con loop client-side). Niente più icona update per-row: quello slot è occupato dal badge lettera stile. |
| Style letter badge | Sostituisce la vecchia ⟳ per-row. Mostra A,B,C... derivato da `SceneModel.styles_map` (ordine alfabetico su `model.styles.map(&:name)`, **tutti** gli stili, anche orfani). Per-scena `scene.style_name` da `page.style.name`. JS lookup via `letterForStyle()` → '?' se manca. Render solo (zero interazione di update): click sx apre mini Style Manager, click dx apre picker riassegna. |
| Style assignment (click dx lettera) | **Vale per tutta la selezione** se il clic destro cade su una scena selezionata (dal 2026-10-16; fuori dalla selezione la selezione passa alla scena cliccata, come il tasto destro sulla riga). Header "Assign style to N scenes"; lo stile è evidenziato come attuale solo se lo usano tutte; si mandano solo le scene che non lo hanno già. `SceneModel.assign_styles(ids, name)` (`assign_style(uid, name)` resta come wrapper): per ogni scena la attiva, fa `styles.selected_style = X`, forza `use_style/use_rendering_options = true` (solo se spenti), `page.update(STYLE_BIT \| RO_BIT)`; alla fine torna alla scena che era nel viewport (+ `PrintScale.on_scene_activated` per le bande) e, se quella non salva lo stile, rimette lo stile di prima. Tutto in una `start_operation` (1 Ctrl+Z). Attivare ogni scena serve anche a tenerle la SUA nebbia (lo stile non porta la nebbia: verificato, scena con nebbia → stile cambiato → nebbia intatta). Conferma Match Photo una sola per tutta la selezione. Immediato anche in defer mode (operazione viewport-dipendente, analoga a `update_from_view`). Side-effect noto: se lo stile nel viewport era dirty, le pending si perdono (come comportamento native SU). Verificato dal vivo (19.0.685), anche con le transizioni fra scene accese. |
| Mini Style Manager (click sx lettera) | `UI::StyleDialog` (`STYLE_DIALOG`) con 3 gruppi: **Edges** (`EdgeColorMode` 0/1/2 = All same/By material/By axis — è il colore *delle linee*, non delle facce; `TransparencySort` 0/1/2); **Background** (`BackgroundColor`, `DrawHorizon` on/off, `SkyColor`); **Display** (`DrawHidden`, Model axes checkbox `DisplaySketchAxes`, `DisplaySectionPlanes`, `DisplaySectionCuts`). Edit live → `rendering_options[k] = v` + `styles.update_selected_style` per committare al persistente. All'apertura, la scena di contesto viene attivata nel viewport per feedback live. **Scope sempre = "all scenes using this style"**: niente "only this scene" perché l'API Ruby SU 2019 non espone `style.name=` né `Styles#add_style` da memoria, quindi clonare programmaticamente uno stile non è fattibile pulitamente. Banner nel dialog spiega il workaround manuale: duplicare lo stile in Window → Styles nativo, poi riassegnare via right-click su lettera. **Model Axes è un checkbox stateful** come gli altri Display: la rendering option `DisplaySketchAxes` (bool) controlla il display degli assi del modello — scoperto via MCP `eval_ruby` su SU 2019.0.685 (vedi sezione "Style management"). Niente più hack `Sketchup.send_action(10522)`/`axes_cmd_id`. |
| Rinomina inline | **F2** (solo F2: Invio non apre più la rinomina, scelta dell'utente 2026-10-15) oppure right-click su scena → context menu → "Rename" → input nella row, Enter = commit, Esc/blur-senza-modifiche = annulla. Passa dal controllo dei nomi doppi (sezione "Nomi doppi delle scene"). |
| Selezione vs scena attiva | Due stati **distinti** nel JS: `selection` (array, barra azzurra, può essere multipla) e `activeId` (singolo, marker giallo sul `.grip`, = scena effettivamente nel viewport). `push_state` invia `active_id` dal `pages.selected_page` di Ruby. `setActiveFromNative` (polling 250ms) aggiorna SOLO `activeId`, mai la selezione (prima la collassava all'uid, e ogni cambio tab nativo distruggeva la multi-selezione). Helper `selectPageLocal(id)` per i click/keynav: in **defer mode è no-op** (la scena nel viewport non cambia → il giallo non deve seguire la selezione), altrimenti setta `activeId` e chiama `SMBridge.selectPage` per feedback immediato senza attendere il polling. **Ordine obbligatorio nei handler keynav (frecce/PageUp/Down/Home/End) e click**: `selectPageLocal(id)` PRIMA di `render()`, perché `selectPageLocal` muta `activeId` ma non re-renderizza; se invertito, il marker giallo resta sulla scena precedente fino al successivo `push_state` (lag di 1 step). |
| Preview thumbnail | 300×150 (stesso aspect ratio dell'export finale). Durante batch generation: transizioni scena disabilitate, antialias off, yield a CEF batched ogni ~total/25 scene. Cache-buster `?t=` bumpato solo a cambio set chiavi o fine-generazione, non a ogni `setState`. |
| Cartelle | Solo logiche (ordine in `model.attribute`), no sync alle pagine native (vedi sotto) |
| Formati export | PNG + JPG |
| Watermark | Composizione via `Sketchup::ImageRep` (PNG + JPG unificati). ChunkyPNG scartato, niente `vendor/`. Logo bundled in `scene_manager_plus/assets/default_logo.png` |
| Persistenza cartelle/ordine | Attributi sul `Sketchup.active_model` (vivono col file SKP) |
| Persistenza settings | `Sketchup.write_default` per-leaf (vedi `SU2019-LESSONS.md`) |
| Lingua UI | Inglese (UX standard) |
| Preview scene | NON implementata nel pannello, per richiesta utente (no rallentamento refresh). Esiste come thumbnails inline opzionali. |
| Export-include per-scena | Checkbox in row (tra ⟳ e idx). Flag persistente come page attribute `SceneManagerPlus/export_included` (default true). Filtra solo scope `'all'` in `Exporter.collect_targets`; scope `selected` e `folders` lo ignorano per design. Click su checkbox di scena in multi-selezione → bulk: target = `!tutte_incluse` (mixed→tutte; all-on→all-off). Singola `start_operation` per il bulk = un Ctrl+Z. **Numerazione `{nnn}` / "Tavola nr." mantiene i buchi** (es. escludendo la 3 i numeri sono 1,2,4,5): l'index resta la posizione 1-based in `Naming.ordered_scene_pairs` (ordine logico globale), non un counter sui soli target — la posizione tavola resta stabile a prescindere dall'inclusione. Il numero mostrato in lista (`render()` in `app.js`) segue la stessa regola: le scene di una cartella **chiusa** vengono contate lo stesso (`counter += item.scenes.length`), altrimenti chiudere una cartella rinumerava tutte le scene successive (bug corretto 2026-09-23). Cartelle aperte/chiuse non influiscono né sul numero né sull'export. |

## Struttura repo

```
scene_manager_plus.rb               # loader, registra l'extension
scene_manager_plus/
├── main.rb                         # entry point: menu + toolbar + comando
├── assets/default_logo.png         # logo bundled per watermark
├── assets/eyedropper.png           # cursore della pipetta nel modello (selettore colore)
├── assets/styles/_template.style   # UNICO template per creare stili nuovi
│                                   # (vedi sez. "Stili nativi: creazione + rinomina")
├── assets/titleblock/              # asset bundlati per il cartiglio
│   ├── company.txt                 # 4 righe dati aziendali
│   └── logo.jpg                    # logo aziendale per il cartiglio
├── core/
│   ├── buffer.rb                   # Defer mode: stato globale edit in RAM + flush!
│   ├── native_panel.rb             # controlli Win32 dei pannelli nativi (fiddle)
│   ├── scene_tabs.rb               # Scene Tabs di SU sempre nascoste (timer + Win32)
│   ├── color_pick.rb               # pipette del selettore colore (modello, schermo)
│   ├── exporter.rb                 # Batch export PNG/JPG + watermark + titleblock via ImageRep
│   ├── folders.rb                  # cartelle logiche (schema + load/save)
│   ├── layers.rb                   # layer/tag model-wide + payload per-scena
│   ├── naming.rb                   # format/preview/apply_rename pattern
│   ├── previews.rb                 # cache PNG anteprime per-modello persistente
│   ├── scene_model.rb              # wrapper su Sketchup.active_model.pages
│   ├── settings.rb                 # config persistente con defaults
│   ├── styles.rb                   # pool slot + nickname per-modello
│   ├── style_presets.rb            # preset di stile (Photomatch, Disegni Tecnici, Prospettive)
│   ├── survey_check.rb             # Controllo rilievo: import DWG 3D Disto pulito
│   ├── text_render.rb              # PowerShell+System.Drawing per filename label
│   ├── titleblock.rb               # PowerShell+System.Drawing per cartiglio
│   └── variants.rb                 # varianti colore per-scena (override materiali)
└── ui/
    ├── dialog.rb                   # Main HtmlDialog + bridge + polling scene attiva
    ├── export_dialog.rb            # Dialog Export (scope picker + progress)
    ├── layer_info_dialog.rb        # Contenuto di un layer (HTML generato, no asset)
    ├── properties_dialog.rb        # Dialog Properties singola scena (dblclick)
    ├── settings_dialog.rb          # Dialog Settings (naming + export + logo)
    ├── style_dialog.rb             # Mini Style Manager (click lettera badge)
    └── html/
        ├── index.html              # finestra principale
        ├── export.html             # finestra Export
        ├── properties.html         # finestra Properties
        ├── settings.html           # finestra Settings
        ├── style.html              # finestra Mini Style Manager
        ├── css/{style,export,properties,settings,style_dialog}.css
        └── js/
            ├── app.js              # logica lista, selezione, defer, thumbs
            ├── bridge.js           # window.SMBridge → sketchup.<callback>
            ├── dnd.js              # drag&drop custom (no HTML5 native)
            ├── export.js           # logica dialog Export
            ├── properties.js      # logica dialog Properties (live commit)
            ├── props_print_scale.js # sezione "Print to scale" della scheda scena
            │                       # (file a parte, si aggancia a SMP.setState)
            ├── settings.js         # logica dialog Settings
            └── style_dialog.js     # logica Mini Style Manager (window.SMS)
```

## Limite SU 2019 e scelta "ordine logico only"

`Sketchup::Pages` **non espone API pubblica per riordinare le pagine** in SU 2019.

**Soluzione adottata**: l'ordine vive solo come *ordine logico* in
`model.set_attribute('SceneManagerPlus', 'logical_order', [id, id, ...])`.
La lista è *mista* (uids di scene root + ids di cartelle). Le pagine native SU
restano nell'ordine di creazione — **e va bene così**: l'utente usa solo il
plugin per navigare scene, e l'export legge dall'ordine logico.

La "Sync to SketchUp" originariamente prevista è stata scartata: sarebbe
stata destructive (cancella+ricrea pagine), rischiosa per lo stato per-pagina
(hidden geometry, layer states, section planes non sono facilmente preservabili
via API 2019), e non strettamente necessaria per il workflow dell'utente.

**Ri-verificato il 2026-09-25** (su file di prova, SU 19.0.685), la risposta resta
no, ma adesso si sa perché. Nelle risorse di `SketchUp.exe` (menu `#410`, il menu
contestuale delle linguette scena; letto con `LoadLibraryEx` + `LoadMenu`, niente
SketchUp acceso) esistono **Move Left = 21178** e **Move Right = 21177**. Però
agiscono sulla linguetta **cliccata col destro**, e senza quel contesto sono
no-op: `send_action`, `WM_COMMAND` mandato alla barra linguette
(`msctls_statusbar32` → `SysTabControl32`, figlia diretta della finestra
principale), al frame e alla view ritornano "ok" e non spostano niente, anche con
le linguette visibili. Nemmeno clic destro simulato con `PostMessage`
(`WM_RBUTTONDOWN/UP`, `WM_CONTEXTMENU`, `NM_RCLICK`, cursore vero spostato sopra)
apre il menu. Restava solo l'input mouse reale (`SendInput`) su linguette accese:
scartato, fragile e visibile. Non rifare queste prove.

Ogni pagina riceve un `uid` stabile salvato come attributo `SceneManagerPlus/uid`,
così l'ordine logico e le cartelle sopravvivono a rinomine.

## Compatibilità con "Add visible tag" del plugin Layers Manager

Il plugin Layers Manager espone "Add visible tag" — un tag visibile solo
nella scena attiva, ottenuto creando il layer globalmente hidden e
aggiungendolo alla hidden-list (`page.layers`) di tutte le altre pagine
esistenti. `Sketchup::Pages#add` di SU snapshotta solo la visibilità a
livello modello, quindi questi tag spariscono dalle nuove scene.

`SceneModel.add_from_view` risolve questo: cattura `selected_page` prima
di `pages.add`, poi per ogni `model.layers` chiama
`new_page.set_visibility(layer, !active.layers.include?(layer))` —
allinea la visibilità *effettiva* della nuova scena a quella che il
viewport sta renderizzando. Vedi `docs/SU2019-LESSONS.md` (sezione
"Sketchup::Page#layers in SU 2019") per la semantica esatta — è
controintuitiva (è la lista degli hidden, non degli "override").

Se in futuro aggiungiamo altri punti che creano scene da view (es.
"Duplicate scene"), riusare la stessa logica.

## `state.scenes` vs `state.tree` — due payload da tenere allineati

In `push_state` (`ui/dialog.rb`) il JS riceve due rappresentazioni delle
scene: `state.scenes` (flat list, da `SceneModel.list_ordered`) e
`state.tree` (albero misto folder+scene, da `SceneModel.tree`, che internamente
usa `scene_hash`). Il render legge dal tree; lookup come `sceneById(id)` in
`app.js` leggono invece da `state.scenes`.

**Trappola**: i due builder devono includere gli stessi campi che il JS
consulta. Già successo con `export_included`: il bulk toggle in
multi-selezione confrontava `state.scenes[i].export_included !== false` e
con il campo mancante il check restituiva sempre `true` (undefined !== false),
quindi `allIncluded` era sempre true e il toggle poteva solo escludere, mai
re-includere. Fix: tenere `list_ordered` allineato a `scene_hash` su tutti i
campi che il JS può leggere via `sceneById` (oggi: `export_included`,
`flags`, `name`, `description`, `style_name`).

Se in futuro si aggiungono attributi per-scena letti dal JS lato bulk/state,
metterli in entrambi (o far convergere `list_ordered` a riusare `scene_hash`).

## Bridge Ruby ↔ JavaScript

JS chiama Ruby via `window.sketchup.<callback>(JSON.stringify(payload))`.
Ruby risponde via `dlg.execute_script("window.SM.setState(...)")` che
ri-renderizza tutta la lista (pattern unidirezionale, niente diff).

Callback principali in `ui/dialog.rb`:

| Callback | Scopo |
|---|---|
| `sm_ready` | UI pronta, manda primo state |
| `sm_refresh` | force refresh state |
| `sm_reorder` | drop completato, riordina ordine logico |
| `sm_select_page` | attiva scena nel viewport |
| `sm_update_page` | salva name/desc/flags |
| `sm_update_from_view` | come bottone Update nativo |
| `sm_delete` | cancella scene selezionate |
| `sm_folder_create` / `_update` / `_delete` / `_toggle` | CRUD cartelle |
| `sm_assign_style` | riassegna stile a una o più scene (`{ ids: [], style_name }`; `id` singolo ancora accettato). Anche `sm_style_new` prende `{ ids }` |
| `sm_open_style` | apre Mini Style Manager (`{ id, style_name }`) |
| `sm_log` | debug → `Ruby Console` |

Firma `sm_reorder`: `{ ids: [], before_id: id|null, dest_folder_id: id|null }`.
`dest_folder_id=null` = root; `before_id=null` = append in coda.

`SettingsDialog`, `PropertiesDialog`, `ExportDialog`, `StyleDialog` registrano i
propri callback (prefissi `sm_settings_*`, `sm_properties_*`, `sm_export_*`,
`sm_style_*` rispettivamente).

## Installazione e deploy locale

**Macchina dev (questa postazione)**: i file in
`%APPDATA%\SketchUp\SketchUp 2019\SketchUp\Plugins\scene_manager_plus`
sono **copie reali**, non junction (admin privileges non disponibili sempre).

**Claude esegue automaticamente la copia** dopo ogni modifica al codice del
plugin (anche dopo `git pull` che tocca file del plugin), senza chiedere
conferma. Comando da eseguire:

```powershell
$src = "C:\Claude\Sketchup Plugins\SceneManagerPlus"
$plug = "$env:APPDATA\SketchUp\SketchUp 2019\SketchUp\Plugins"
Remove-Item "$plug\scene_manager_plus" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item "$plug\scene_manager_plus.rb" -Force -ErrorAction SilentlyContinue
Copy-Item "$src\scene_manager_plus.rb" "$plug\scene_manager_plus.rb" -Force
Copy-Item "$src\scene_manager_plus" "$plug\" -Recurse
```

⚠️ **Con più sessioni in parallelo (worktree in `.claude/worktrees/`)**
(2026-10-24): la cartella Plugins è una sola e la copia la sostituisce per
intero, quindi vince l'ultima sessione che copia. Da un worktree `$src` va
messo al percorso **del worktree** (il comando sopra porterebbe in SketchUp i
file della cartella principale, cioè il lavoro di un'altra sessione). Prima di
copiare, controllare che le altre sessioni non abbiano modifiche già copiate
in Plugins (`git -C <loro cartella> status --short` + un file loro presente in
Plugins): in quel caso **non** copiare in automatico, avvisare l'utente e
aspettare di unire. In una `reload` a caldo di `ui/settings_dialog.rb` (e degli
altri dialog con `@dialog = nil` in testa al modulo) salvare prima l'handle
della finestra e rimetterlo dopo il `load`, altrimenti la finestra aperta
resta orfana.

- Modifiche **Ruby (.rb)** → **avvisare l'utente di riavviare SketchUp**.
  In alternativa, se l'MCP è attivo, **reload a caldo** via `eval_ruby` senza
  riavvio: dopo la copia in Plugins, `load '<path>/file.rb'` sui file toccati
  (i moduli sono `module_function`, il re-eval è idempotente). Verificare poi
  che il cambiamento sia attivo (es. `Method#parameters`). Pattern già usato
  per aggiungere kwarg a `Exporter.export` senza restart. Trappola diagnostica:
  se la UI mostra una feature nuova ma "non fa quanto concordato", controllare
  PRIMA che il Ruby in memoria sia aggiornato — l'HTML/JS si ricaricano da soli
  (cache-bust) ma il `.rb` no, e un payload sconosciuto può cadere su un ramo
  `else` col comportamento di default sbagliato.
- Modifiche **HTML/CSS/JS** → basta chiudere+riaprire la finestra del plugin
  (c'è cache-bust su `index.html` / `settings.html` / `properties.html` /
  `style.html` / `export.html`).

Per il deploy ideale via symlink/junction (richiede admin) e altre note vedi
`docs/SU2019-LESSONS.md` (sezione "Deploy / packaging").

Avvio: SketchUp 2019 → menu **Plugins → Scene Manager+** (o icona toolbar).

**Versione nel titolo della finestra** (oggi `Scene Manager+ v1.1.1`, alzata il 2026-09-28): serve a
verificare a colpo d'occhio che le postazioni dei colleghi girino tutte con la
stessa build. Sorgente unica `SceneManagerPlus::PLUGIN_VERSION` in
`scene_manager_plus.rb` (la stessa che va in `ext.version`), letta da
`ui/dialog.rb`. ⚠️ **Va alzata a mano prima di distribuire**: se resta ferma
mentre il codice cambia, il numero mente e diventa peggio che non averlo.

## Defer mode (`Core::Buffer`)

Quando attivo, le scritture vengono accumulate in RAM. Stato globale
(module-level var) in `core/buffer.rb`:

```ruby
@deferred       = bool
@page_edits     = { uid => { 'name'?, 'description'?, 'flags'? } }
@pending_delete = [uid, ...]
@folders        = lazy snapshot di Folders.all (mutato in place)
@order          = lazy snapshot di logical_order
@folders_dirty / @order_dirty = flag dirty
```

`SceneModel.update_page`, `delete_pages`, `set_logical_order` e
`Folders.all/save` controllano `Buffer.deferred?` e si comportano di
conseguenza. Display via `scene_hash` fa l'overlay degli edit; `tree` filtra
le pending-delete.

`Buffer.flush!` applica tutto in un'unica `model.start_operation`:
1) edit pagine, 2) erase pending-delete, 3) `Folders.write_raw`, 4)
`SceneModel.write_order_raw`. Singolo Ctrl+Z annulla tutto.

Eccezioni che restano immediate anche in defer mode:
- `select_page` (navigation)
- `update_from_view` (cattura viewport dipende dal qui-e-ora)
- `assign_style` (modifica `styles.selected_style` + `page.update` con bit STYLE,
  dipende dal qui-e-ora come `update_from_view`)
- Mini Style Manager (`StyleDialog.apply_changes`): edit live, scrive
  `rendering_options` + `styles.update_selected_style` immediatamente

Auto-flush in `Dialog.set_on_closed`.

## Previews persistenti

`Core::Previews` salva PNG 480×300 in
`~/.scene_manager_plus/previews/<model_key>/<uid>.png`.

`model_key`: preferisce `Sketchup::Model#guid` (stabile per file SKP),
fallback hash MD5 del path.

Cache in-memory idratata da disco al primo accesso (`refresh_from_disk!`).
Idempotente: se `model_key` non cambia non rilegge.

Generazione asincrona: `generate(uids, on_progress:, on_done:)` usa catena
di `UI.start_timer(0.01, false)` per processare una scena per tick (con
delay 0 diretto, CEF non ridipinge la progress bar).

Salva e ripristina `pages.selected_page` e `view.camera` prima/dopo.

## Sync scena attiva nativo → plugin

Polling 250ms in `Dialog#poll_active_scene`. Legge `pages.selected_page`,
confronta con `@last_active_uid`, se diverso esegue
`dlg.execute_script("SM.setActiveFromNative(uid)")`. In defer mode il polling
è no-op.

**Uid letto via `Core::SceneModel.page_id(page)`** (non `page.get_attribute`
diretto): `page_id` restituisce l'uid transient se non ancora persistito,
garantendo che il marker giallo funzioni anche su scene mai riordinate/cartellate
(che non hanno ancora uid su disco). `page_id` è read-only (no write su SU):
usa solo la cache `@transient_uids` in RAM — sicuro nel polling.

Polling attaccato in `Dialog.show` e fermato in `set_on_closed`.

(`Pages#add_frame_change_observer` NON funziona per i tab clicks — vedi
`SU2019-LESSONS.md`.)

## Properties dialog (dblclick)

Live commit, niente Apply: name salva su Enter o blur, description su blur,
flag su change. `commitText` manda **solo** i campi testo cambiati
(`{id, name?, description?}`), `commitFlags` solo `{id, flags}`: niente più
form intero a ogni commit, e niente più guardia `SMP.applying`.

**Quando Ruby può riscrivere un campo testo** (dal 2026-10-15, sostituisce il
vecchio `setIfNotFocused` "cursore dentro = non toccare"): `textBase` tiene
nome e descrizione come li conosce Ruby (o come li ha appena mandati il JS), e
`syncText` lascia stare il campo solo se ha il cursore **e** un testo diverso
da `textBase`, cioè una modifica non ancora salvata. Serve per due motivi:
- **Cambio scena col cursore nel campo** (bug segnalato: doppio click su
  un'altra scena a metà rinomina). Prima il campo teneva il testo vecchio e al
  primo clic fuori lo salvava sulla scena **nuova**. Ora `setState`, se arriva
  un id diverso, chiama `closeEditsForSwitch` **prima** di sostituire
  `SMP.state`: nome/descrizione non salvati vanno alla scena di prima (quella
  per cui erano stati scritti), poi `blur()` su qualunque campo. Per i campi
  nebbia mette prima `fogValues.active = false`, così il loro commit-on-blur
  esce subito: la nebbia si scrive sulla scena attiva, che ormai è l'altra.
- **Nome cambiato da Ruby** (alternativa del nome doppio, o avviso annullato)
  mentre la finestra è disattivata ma il cursore è ancora nel campo: il campo
  non è "sporco" e si allinea. Per questo `sm_props_apply` rimanda lo state
  quando il payload ha un nome, e `sm_update_page` (rinomina dalla lista)
  rimanda lo state anche alla scheda scena.

`textBase` rende anche idempotente `commitText`: `change` e `blur` scattano
tutti e due e solo il primo manda qualcosa.

`scene_payload` usa `SceneModel.scene_hash(p, uid)` che fa già l'overlay del
Buffer in defer mode, così il dialog mostra valori coerenti.

## Nomi doppi delle scene (2026-10-15)

SU accetta due scene con lo stesso nome; il plugin no, sulle rinomine fatte
dall'utente (lista e scheda scena). `SceneModel.check_rename(id, attrs)`, da
chiamare prima di `update_page` (lo fanno `sm_update_page` e
`sm_props_apply`): se il nome è già di un'altra scena, `resolve_scene_name`
mostra un messagebox OK/Cancel con un nome libero proposto
(`unique_scene_name`: "Nome (2)", "Nome (3)"…, stessa forma di
`Clipboard.dedup_name`; se il nome finisce già con "(N)" riparte da N+1).
OK = usa quello, Cancel = la chiave `name` sparisce dagli attrs e la scena
tiene il suo nome (descrizione e flag passano comunque).

- Confronto senza maiuscole/minuscole e senza spazi ai bordi.
- In defer mode conta il nome che la scena **avrà** (rinomina in attesa) e le
  scene da cancellare non contano.
- Nome uguale a quello attuale = nessun controllo: altrimenti un file che ha
  già due scene omonime farebbe scattare l'avviso a ogni blur della scheda.
- Non coperti (non sono rinomine dell'utente): nomi automatici di SU sulle
  scene nuove, Controllo rilievo, incolla da clipboard (ha il suo dedup).
- ⚠️ Collaudato solo il lato JS (browser, finto `window.sketchup`); il lato
  Ruby è stato scritto senza poterlo eseguire (niente Ruby sulla postazione,
  MCP spento). Se l'avviso non compare, guardare prima lì.

## Settings dialog

Tre sezioni: `naming`, `export`, `logo`. Tutte **auto-save** (debounce 350ms
sui campi testuali, immediato su checkbox/select). Naming espone in più un
bottone "Rename scenes now" per l'apply action.

Vedi `core/settings.rb` per i defaults.

Pattern naming: `{prefix}{sep}{nnn}{sep}{scene_name}` con `prefix_mode` =
`skp_name` | `custom` | `none`.

## Export — smart output dir: `Immagini` / `Immagini/Superate/NN`

> ⚠️ **Dal 2026-08-05 l'export non produce una sola forma di immagine.** Una
> scena che ha una scala di stampa esce come **tavola in scala** (foglio a
> misura fisica, DPI scritti nel file, cartiglio col box SCALA), non come
> immagine a `export.width × height`. Vedi "Stampa in scala", sezione
> "un percorso solo". Tutto quello che segue vale per le scene senza scala.

Quando `export.output_dir` è vuoto:
- **Caso A**: `Immagini/` non esiste accanto al `.skp` → la crea, esporta lì
- **Caso B**: `Immagini/` esiste e ha file (oltre alla sotto-cartella
  `Superate`) → crea `Immagini/Superate/NN/` con NN successivo
  (zero-padded 2 cifre), SPOSTA i file di `Immagini` lì (skippando la
  cartella `Superate` stessa), poi esporta in `Immagini` ora svuotata
- **Caso C**: `Immagini/` esiste vuota (o contiene solo `Superate/`) →
  esporta lì
- Se il `.skp` non è salvato → fallback al picker manuale

`Superate` vive **dentro** `Immagini/` (non al fianco del `.skp`) così la
root del progetto resta pulita. Conseguenza: la scansione di Immagini per
decidere Caso B vs C **deve escludere** la entry `Superate`, altrimenti
dopo il primo archivio scatterebbe sempre Caso B.

Le note di archivio entrano negli `errors` mostrati nel messagebox finale.

⚠️ **Accenti (2026-12-24, cliente «Modè Lorenzo»)**: `Dir.entries` su Windows dà i
nomi in Windows-1252, `model.path` è in UTF-8. Con un accento sia nel percorso sia
nel nome del file, `File.join` solleva `Encoding::CompatibilityError`: l'export non
partiva, senza messaggi, e lasciava solo `Superate/NN` vuota. Per questo i nomi si
leggono con `Dir.entries(dir, encoding: 'UTF-8')`: usarlo ovunque i nomi letti dal
disco si uniscono a un percorso del modello.

### Nota "Version Control X" nel dialog Export (solo promemoria)

In fondo alla sezione Output di `export.html` c'è un riquadro ambra
(`.warn-vcx` in `export.css`) che ricorda la trappola dei set condivisi via
Version Control X (repo `C:\Claude\Version Control X`): l'export archivia e
rimpiazza solo il set **locale**; se si tolgono o rinominano scene, nelle
cartelle dei colleghi restano immagini del set vecchio che sembrano valide
(la numerazione `{nnn}` slitta: l'orfano è l'ultimo numero) e la bonifica di
VCX le riporterebbe sul master. È testo statico, nessuna logica — se si
cambia il flusso di export/archivio, aggiornare anche la nota. VCX dal canto
suo esclude `Superate/` dalla propria bonifica (dalla sua v3.18); una difesa
attiva (manifest del set scritto dall'export) è discussa ma non implementata.

### Quarta opzione: "Current selection → choose folder…"

Radio `selected_dir` nel dialog Export (sotto "Specific folders…"). Esporta
le scene della **selezione blu** (stessi uid di `scope='selected'`) in una
cartella scelta **ogni volta** col picker Windows (`UI.select_directory`),
**bypassando del tutto** la logica `Immagini/`/`Superate/` e **sovrascrivendo**
in caso di conflitto nome (no `unique_path`). Si abilita/disabilita come
"Current selection" (dipende da `has_select`).

Implementazione: in `ExportDialog.run`, se `scope=='selected_dir'` apre il
picker (se annullato → resta nel dialog), poi rimappa a `scope='selected'`
passando a `Exporter.export` i due nuovi kwarg `out_dir_override:` (bypassa
`resolve_output_dir`) e `overwrite: true` (salta `unique_path`). `collect_targets`
NON è stato toccato (riusa il caso `'selected'`).

## Modello dati cartelle

```ruby
# salvato come JSON in model.attribute('SceneManagerPlus', 'folders')
[
  {
    "id": "f1", "name": "Sezioni", "color": "#4ea1ff",
    "expanded": true, "parent_id": null,
    "scene_ids": ["p123-abc", "p456-def"]
  },
  ...
]
```

Cartelle annidabili nel modello (`parent_id`), ma UI/DnD oggi filtra le
nested. Scene non in nessuna cartella vivono al root. L'ordine root è
quello di `Core::SceneModel.logical_order`.

## Filename label sull'export

Stampa il nome file (senza estensione) in basso-sx dell'immagine esportata.
Settings group `filename_label` (font_family, font_size, bold, color hex,
offset_x/y, opacity).

- **Render testo**: `Core::TextRender.render_batch` lancia PowerShell +
  `System.Drawing` (font/size/colore real). Una sola spawn per export
  (rende tutte le label in batch, una PNG ciascuna). Spawn **nascosta**
  via `WScript.Shell.Run(cmd, 0, true)` — niente flash di console.
  Fallback a `system()` se Win32OLE non c'è.
- **Composite**: `Core::Exporter.apply_overlays(image_path, specs)` sostituisce
  il vecchio `apply_watermark` e gestisce logo + label in **un solo**
  load/blend/save → su JPG niente doppia ri-codifica quando entrambi attivi.
  Le spec hanno `anchor_x` (`:left`/`:right`), `anchor_y` (`:top`/`:bottom`),
  `offset_x/y`, opzionale `width_pct` per scalare, `opacity`.
- **Color picker**: `<input type="color">` in CEF di SU 2019 è
  **completamente broken**: cliccato non apre il dialog nativo OS, non
  scatena eventi, è un dead element. Stesso problema in tutti i contesti
  dove viene usato. Quirks ulteriori scoperti prima (accetta solo hex
  lowercase, change event inaffidabile) sono irrilevanti perché non
  riusciamo nemmeno a interagire col picker. Per i settings (filename
  label) usato input testuale hex + swatch + 6 preset clickabili.
  Ovunque altro (Mini Style Manager, colore scena, layer, varianti) c'è il
  selettore condiviso costruito in HTML/JS: vedi la sezione "Selettore
  colore condiviso (`SMColorPopup`)".
- **Spellcheck italiano**: non riusciti a forzarlo. Tentato (2026-05) con
  `spellcheck="true" lang="it"` su input rename inline + Properties name/desc
  e `<html lang="it">` + `<meta http-equiv="Content-Language" content="it">`:
  CEF di SU 2019 ignora — il dizionario resta inglese (parole italiane
  sottolineate come errori). Causa probabile: la lista lingue per i
  dizionari Hunspell di CEF è una command-line flag (`--accept-lang=it`) che
  Trimble non espone all'API Ruby, e non c'è verso di forzare il download
  del dizionario IT dall'interno del plugin. **Scelta**: spellcheck
  disabilitato (`spellcheck="false"`) sul rename inline scena e sui campi
  Name/Description del Properties dialog. Se in futuro si vuole riprovare:
  esplorare se SU 2019 espone una pref CEF nascosta via `write_default`, o
  se è possibile pre-installare manualmente il dizionario `it-IT.bdic` nella
  cache CEF di SketchUp.

## Settings: persistenza per-file (model attributes)

Tutti i settings viaggiano col file `.skp` via `model.set_attribute` /
`model.get_attribute` (dict `'SceneManagerPlus_cfg'`). Non più
`Sketchup.write_default` (era globale per macchina).

- `read_one`: legge da `model.get_attribute`, ritorna `default` se `nil`.
- `write_one`: scrive su `model.set_attribute` con coercizione di tipo.
- Se `Sketchup.active_model` è `nil`: no-op / ritorna default.

La costante `SECTION = 'SceneManagerPlus'` non è più usata per i settings
(resta per folder/order/uid page attributes).

## Title block (cartiglio) sull'export

`Core::TitleBlock` aggiunge un cartiglio sotto l'immagine esportata
(estende il canvas verso il basso, NON copre l'immagine). Coesiste
indipendente da logo watermark e filename label.

Layout 6 box (left → right):
1. **Cliente** (top) / **Oggetto** (bottom, merged) — box 0. Cliente = il
   **prefisso del naming pattern** secondo `naming.prefix_mode` (non solo
   `prefix_custom`!): `custom`→`prefix_custom`, `skp_name`→titolo SKP
   sanitizzato, `skp_first_word`→prima parola del titolo, `none`→vuoto.
   Stessa logica di `Naming.format` (replicata in `Exporter`, non riusata —
   `Naming.format` costruisce il nome intero, qui serve solo il prefisso).
   Già stato un bug: era hardcoded su `prefix_custom`, quindi con
   `skp_first_word` (oggi default) il Cliente usciva vuoto.
   Oggetto = `page.name`. CLIENTE è nella sola riga
   superiore del box 0; OGGETTO si estende su tutta la larghezza di box 0 +
   box 1b (riga inferiore unificata).
1b. **Fase di progetto** — box 1b, solo riga superiore. Label "PROGETTO:"
   (midLabelFont bold), valore scelto nei settings tra "Preliminare",
   "Definitivo", "Esecutivo" (midValueFont regular). Centrata in [0, halfH].
   Il divisore verticale tra box 0 e box 1b è **parziale** (0..halfH), così
   la riga OGGETTO non viene spezzata.
2. **Tavola nr. / Data** — MID font (`midRatio = 0.82` × labelSz/valueSz),
   block centrato come unità nel box; label "TAVOLA nr.:" e "DATA:"
   alla stessa X, valore inline dopo. Tavola = stesso `{nnn}` del naming
   pattern padded. Data = `Time.now.strftime('%d/%m/%Y')` o override da
   `titleblock.date_override`.
3. **Progetto / Disegnato e controllato da** — stessi MID font del box 2.
4. **Dati aziendali** — bundlato in `assets/titleblock/company.txt`. Prima
   riga in `boldFont`, le altre in `smallFont`. Interlinea compatta
   (`lineHeight = smallSz`, no descent intero), blocco centrato verticalmente.
   Tutte le righe left-aligned alla stessa X.
5. **Logo** — bundlato in `assets/titleblock/logo.jpg`, 10% di W fissa.

**Trappola `$halfH` prima del loop bordi**: nel PS script `$halfH` DEVE essere
definito PRIMA del loop che disegna i divisori verticali (che usa `$halfH` per
il divisore parziale del box 1b). Se definito dopo, la riga parziale viene
disegnata da 0 a 0 (invisibile). Già successo — `$halfH = [int]($H / 2)` va
subito dopo `$g.FillRectangle`.

**Divisore verticale parziale** (pattern per celle unite):
```powershell
if ($i -eq 0) {
  $g.DrawLine($borderPen, $xAccum, 0, $xAccum, $halfH)  # solo metà
} else {
  $g.DrawLine($borderPen, $xAccum, 0, $xAccum, $H)
}
```

Assets bundlati in `scene_manager_plus/assets/titleblock/`:
`company.txt` (4 righe), `logo.jpg`. Letti da
`Settings.titleblock_company_txt_path` / `Settings.titleblock_logo_path`
(percorsi sotto `PLUGIN_DIR` per funzionare anche su Junction install).

**Auto-size dei box**: Logo fisso 10%; box 1b/2/3/4 = larghezza testo
× `boxBreath` (1.15, "respiro" 15%) + 2×pad; box 0 (Cliente) = remainder.

**Font global auto-shrink**: il calcolo larghezze gira in loop. Se
`sum(box widths) > target`, scala TUTTI i font -1px e ricalcola.
Mid font ricreati al volo a `labelSz × midRatio`. Ferma quando entra
o a `valueSz ≤ 10`. Iters tipico 5-10. **L'OGGETTO (nome scena) NON
partecipa a questo `autoSum`**: il box 0 (Cliente/Oggetto) è il
"remainder" e ha come floor solo `CLIENTE:` (valore costante) + il label
`OGGETTO:`. Prima il box 0 era dimensionato sul nome scena più lungo del
batch, così un oggetto lungo gonfiava `autoSum` e rimpiccioliva il testo
di TUTTI i box. Regola: a parità di altezza del cartiglio, i testi delle
altre voci devono restare invariati.

**Wrap dell'OGGETTO su 2 righe** (`Fit-Object` + `Split-Balanced` nel PS):
- Sta su una riga a font pieno → una riga, **nessun rimpicciolimento**.
- Non ci sta → va **sempre** davvero a capo su 2 righe, partendo da -30%
  del font pieno e scalando ancora solo se serve fino a 9px. Le 2 righe
  sono centrate verticalmente nella riga inferiore `[halfH, H]` del box 0
  (label `OGGETTO:` allineata alla 1ª riga).
- **Trappola risolta**: un wrap *greedy* (riempi riga 1 fino a maxW, resto
  in riga 2) al 70% faceva rientrare tutto su riga 1 lasciando riga 2 vuota
  → usciva un testo rimpicciolito su UNA riga (= il difetto segnalato).
  Fix: `Split-Balanced` divide le parole nel punto che minimizza la
  differenza di larghezza tra le due righe → SEMPRE 2 righe non vuote
  (con ≥2 parole). Parola singola troppo lunga: non si può andare a capo,
  fallback `Fit-Fnt` (shrink su una riga).

**Cross-box baseline alignment**: `bY_top` e `bY_bot` calcolati una sola
volta sul `labelFont`/`valueFont` (box 1, font più grande). Tutti i
testi degli altri box vengono posizionati a `bY - propria_ascent`
(via `Get-Asc`, che calcola ascent in pixel da `FontFamily.GetCellAscent
/ GetEmHeight × Font.Size`). Così la riga superiore di tutti i box ha
la stessa baseline anche con font size diverse.

**Render**: `Core::TitleBlock.render_batch` — singola spawn PowerShell
in batch (uno per scena, cambia solo Cliente/Tavola/Oggetto). Stesso
pattern hidden-spawn di `TextRender`.

**Composite**: `Exporter.append_titleblock(image_path, tb_png_path)`
estende il canvas verso il basso. Carica image base + titleblock,
costruisce buffer BGRA top-down `bw × (bh + th)`, copia base nella parte
superiore e titleblock in quella inferiore, salva via `ImageRep.set_data`
+ `save_file`. Applicato DOPO `apply_overlays` così logo+label restano
nell'immagine originale.

**Trappola PS case-insensitive**: PowerShell tratta `$w` e `$W`,
`$h` e `$H` come la STESSA variabile. Mai usare `$w` come temp se in
scope esterno c'è `$W` (width canvas) — collassa width totale a un
numero piccolo e l'output viene schiacciato. Usare `$ww`, `$bw`, ecc.
Già successo due volte durante lo sviluppo del cartiglio.

## Line scale multiplier

Due moltiplicatori separati nei settings:
- `export.line_scale_multiplier` (default 2.0): applicato durante l'export.
- `preview.line_scale_multiplier` (default 1.0): applicato durante la
  generazione thumbnail 300×150.

Pattern (SU 2019 senza `scale_factor` in write_image): si mutano
temporaneamente `RenderingOptions['EdgeWidth']` e `['ProfileWidth']` e si
ripristinano in `finish`. **Trappola**: se la scena ha
`PAGE_USE_RENDERING_OPTIONS`, SU al `pages.selected_page = page` ripristina
i valori salvati nella scena, sovrascrivendo la modifica fatta prima del
loop. Soluzione: settare EdgeWidth/ProfileWidth **dentro lo step**, dopo
`pages.selected_page = page` e prima di `view.write_image` (sia in Exporter
sia in Previews).

⚠️ **TUTTO QUANTO SOPRA È INEFFICACE — misurato 2026-08-02.**
`rendering_options['EdgeWidth']` **non esiste** in SU 2019 (una delle 61
chiavi enumerate: non c'è): si scrive senza errore e si rilegge `nil`. Quindi
la guardia `prev_edge_width.is_a?(Numeric)` in `Exporter` è sempre falsa e il
ramo non gira **mai**, né su export né su thumbnail. La vecchia nota
"sulle thumbnail non funziona, sull'export sì" era sbagliata in entrambe le
metà, e l'ipotesi del clamp a 300×150 era una spiegazione costruita su una
premessa falsa (quarta volta che succede in questo progetto: vedi Match Photo).

Gli **spigoli ordinari non hanno spessore** in SketchUp — sono sempre 1 px.
Hanno una larghezza solo `SilhouetteWidth` (profili, round-trip esatto fino a
20), `SectionCutWidth`, `DepthQueWidth`, `LineEndWidth`. Il fix va rifatto su
quelle chiavi — vedi `docs/SU2019-LESSONS.md`, sezione "RenderingOptions: le
chiavi inesistenti…", e il task aperto sul moltiplicatore.

## `add_from_view` e visibilità layer — risolto (2026-05)

Storia in due atti.

**Atto 1 — drift da toggle manuale**: quando l'utente toggla un layer dal
Layer Manager dopo aver attivato una scena, SU 2019 aggiorna
`layer.visible?` ma NON sincronizza `page.layers` (override stale). Il
viewport in caso di drift mostra sempre `layer.visible?`. Confermato con
diag in entrambe le direzioni (accensione e spegnimento) sul modello
Pedrazzoli.

**Atto 2 — `pages.add` muta il model**: il Layers Manager registra un
observer su `pages.add` che, per i layer con "Add visible tag" attivo
(globally visible quando la AVT-page è attiva), durante l'add:
1. Riporta `layer.visible? = false` (model)
2. Aggiunge il layer alla hidden list della nuova scena

Quindi tra PRE e POST `pages.add` lo stato del modello cambia. Nessuna
formula calcolata POST-add può ricostruire la visibilità effettiva del
viewport PRE-add.

**Fix applicato** in `SceneModel.add_from_view`:
1. **Prima** di `pages.add`, snapshottare `layer.visible?` di tutti i
   layer (= ciò che il viewport sta mostrando).
2. Dopo `pages.add`, ripristinare il model state per i layer dove
   l'observer LM ha sbragato, e applicare lo stesso state alla nuova
   page via `page.set_visibility`.

Questo gestisce contestualmente sia AVT sia il drift da toggle manuale:
in entrambi i casi la fonte di verità è `layer.visible?` PRE-add.

Tabella di verità chiusa:

| Caso                          | visible? PRE | in active.layers | viewport | new page |
|-------------------------------|--------------|------------------|----------|----------|
| Layer normale hidden          | F            | T                | F        | F ✓      |
| Layer normale visible         | T            | F                | T        | T ✓      |
| AVT (Add Visible Tag)         | T            | F                | T        | T ✓      |
| Utente accende layer hidden   | T            | T (stale)        | T        | T ✓      |
| Utente spegne layer visible   | F            | F (stale)        | F        | F ✓      |

## Scene Tabs sempre nascoste (`Core::SceneTabs`) — 2026-11-04

**Richiesta dell'utente: le linguette scena sopra il viewport non devono
comparire mai.** Settings → Interface → "Always hide SketchUp's Scene Tabs",
flag **per-macchina** `write_default('SceneManagerPlus', 'hide_scene_tabs')`,
default **acceso**. Sostituisce il vecchio setting per-file
`ui.hide_scene_tabs_on_open` (non esiste più).

Bug di SU 2019, **riprodotto a ogni apertura di file** (19.0.685): le linguette
ricompaiono mentre il flag interno di `View → Scene Tabs` resta spento. Il
primo toggle non cambia niente a video (accende un flag già "acceso" a video),
il secondo le spegne davvero. Rimedio manuale storico: due clic sulla voce.

**Perché il vecchio rimedio non bastava** (era `Dialog#force_hide_scene_tabs_if_enabled`:
due `send_action(10534)` alla cieca in `Dialog.show`): scattava **una volta
sola**, all'apertura della finestra del plugin. All'avvio questa si riapre
0,5 s dopo il caricamento del plugin, quindi un file pesante finiva di
caricarsi dopo e le linguette tornavano; aprendo un altro file con la finestra
già aperta non scattava niente; e se le linguette erano accese davvero, due
toggle le lasciavano accese.

**Adesso**: timer da 0,3 s, indipendente dalla finestra del plugin, che gira
**solo a finestre di pochi secondi** (scelta dell'utente: niente controllo
permanente): `STARTUP_FOR` dopo il caricamento del plugin e `AFTER_OPEN_FOR`
dopo ogni file aperto o nuovo (`AppObserver#onOpenModel`/`onNewModel`), poi si
ferma da solo (mai a metà di una coppia di toggle). Guarda se la barra è
**davvero visibile** e manda un toggle; al giro dopo il prossimo (~0,6 s) se è
ancora visibile ne manda un secondo (caso del bug). Il feedback è la barra
stessa, non il segno di spunta del menu (MFC lo aggiorna solo quando il menu si
apre). Dopo 2 toggle a vuoto si ferma finché non la vede nascosta (niente
lampeggio infinito). Salta i giri con una finestra modale aperta (finestra
principale disabilitata). Solo letture, nessuna scrittura sul modello; il
toggle non sporca il modello (`modified?` resta false).

⚠️ **10 s è un valore DI PROVA** (entrambe le costanti), voluto corto
dall'utente: "proviamo meno e segnatelo, al massimo aumentiamo". **Se le
linguette ricompaiono dopo l'apertura di un file, alzare `STARTUP_FOR` /
`AFTER_OPEN_FOR` in `core/scene_tabs.rb`.** Diagnosi:
`SceneManagerPlus::Core::SceneTabs.log` (ultimi 20 eventi con orario: armato,
toggle, fermato). Se le linguette le accende l'utente a mano, restano accese
fino al prossimo file aperto: accettato, nessuno le usa più.

⚠️ **`expectsStartupModelNotifications` → `true` nell'observer è
indispensabile**: senza, SketchUp non chiama `onOpenModel` per il file aperto
all'avvio (doppio clic sul .skp). Misurato: registro con il solo "startup", e
linguette comparse 9,6 s dopo, a un soffio dalla fine della finestra.

Fatti misurati (19.0.685, 2026-11-04):
- **Costo**: un controllo = **2,1 µs** (5000 chiamate in 11 ms dentro SketchUp).
  Anche il primo progetto, sempre acceso, costava ~7 µs al secondo:
  trascurabile. La finestra limitata è una scelta di pulizia, non di prestazioni.
- **Tempi, da `onOpenModel` alla comparsa delle linguette**: file aperto da
  dentro SketchUp 0,3 s (file piccolo) e 1,8 s (`Galeazzi - Preventivo Slim.skp`,
  58 MB, 8 s di caricamento); file aperto all'avvio 2,6 s (piccolo e Galeazzi).
  In tutti i casi nascoste con 2 toggle e controllo fermo dopo ~10 s.
- **Creare una scena NON le fa ricomparire** a controllo fermo: provato sia col
  comando nativo Add Scene (21067, il ramo Match Photo) sia con `pages.add`.
- La barra è un **`SysTabControl32` dentro un `msctls_statusbar32` figlio
  diretto della finestra principale** (classe `Afx:...`). Nascosta = WS_VISIBLE
  tolto (il rettangolo resta alto 33 px), quindi basta `IsWindowVisible`. Il
  pannello Styles flottante è un `#32770` top-level con un suo `SysTabControl32`:
  `find_bar` salta i `#32770`.
- Dopo `send_action(10534)` la barra cambia stato in **~35 ms**, prima del giro
  di timer successivo.
- Collaudo: con le linguette accese a mano → 1 toggle, nascoste in 0,3 s; aprendo
  un altro file e poi riaprendo → 2 toggle a ~0,6 s, nascoste; casella dei
  Settings cliccata nella finestra vera → spenta lascia le linguette, riaccesa
  le nasconde subito.

Override dell'ID via
`Sketchup.write_default('SceneManagerPlus', 'scene_tabs_cmd_id', N)`; prova di
un ID da console: `SceneManagerPlus::Core::SceneTabs.try_cmd(N)`. La console
mostra `[SM+] Scene Tabs visible -> hiding (toggle N)` a ogni intervento.

### Come trovare command IDs su SU 2019 Windows

Trimble non documenta gli ID numerici di `send_action` per Windows.
Selectors string Mac (`"showSceneTabs:"` ecc.) ritornano `false` su
Windows e non funzionano. Soluzione deterministica:
`tools/dump-su-menu.ps1` enumera il menu di SU via Win32 `GetMenu` /
`GetSubMenu` / `GetMenuString` / `GetMenuItemID` e stampa tutti gli item
con percorso menu + command ID.

Uso: SU aperto in primo piano, poi:
```
powershell -ExecutionPolicy Bypass -File tools/dump-su-menu.ps1
```

Output esempio: `ID=10534     > &View > &Scene Tabs`. ID utili scoperti:
- 10522 = View → Axes (storicamente usato dal Mini Style Manager come hack
  toggle; NON più necessario: la RO `DisplaySketchAxes` espone state+setter —
  vedi sezione "Style management")
- 10534 = View → Scene Tabs
- 10535 = View → Animation → Next Scene
- 10536 = View → Animation → Previous Scene
- 21067 = View → Animation → Add Scene
- 21068 = View → Animation → Update Scene
- 21078 = View → Animation → Delete Scene

Anti-pattern (perso ~mezz'ora): cercare l'ID online. Su forum si trova
10624 ma è "Camera Properties dialog" (undocumented Windows-only test
window), NON Scene Tabs. Per qualsiasi nuovo bisogno di command ID,
lanciare direttamente lo script.

## Style management (lettera badge + Mini Style Manager)

Tre layer di interazione sulla stessa lettera per-row:

| Trigger | Effetto |
|---|---|
| Render | Lettera A,B,C... (badge mono) = lo stile assegnato alla scena |
| Click sx | Apre Mini Style Manager (`StyleDialog.show_for`) per quello stile |
| Click dx | Apre style picker (`showStylePickerMenu` in app.js) — lista A `<name>`, B `<name>`... lo stile corrente in giallo, click per riassegnare. Su una scena selezionata vale per **tutta la selezione** (`styleTargetsFor`) |

**Letter mapping** (`SceneModel.styles_map`): ordine alfabetico per nome stile,
include **tutti** gli stili del modello (non solo quelli usati). Oltre la Z
continua con AA, AB... (`letter_for_index`, base 26). Esposto nel `push_state`
come `state.styles = [{ name, letter }, ...]`. Per-scena `state.scenes[].style_name`
da `Sketchup::Page#style` (esistente in SU 2019). JS `letterForStyle()` cerca
e ritorna '?' se nil (stato pre-push o stile orfano).

**Riassegnazione** (`SceneModel.assign_styles`, una o più scene; dettagli
nella tabella "Decisioni di design"): non c'è un setter pulito
`page.style=` in SU 2019. Workaround: attiva la pagina target, set
`styles.selected_style = X`, forza `use_style = true` + `use_rendering_options =
true` (altrimenti `page.update` con STYLE bit non lega davvero lo stile), poi
`page.update(STYLE_BIT | RO_BIT)`, ripristina la pagina attiva precedente.
Tutto in 1 `start_operation` = 1 Ctrl+Z. Side-effect: se lo stile uscente era
dirty, le pending si perdono (comportamento equivalente al nativo). Anche in
defer mode è immediata (dipende dal qui-e-ora del viewport).

**Mini Style Manager** (`ui/style_dialog.rb`, `STYLE_DIALOG`): edit live di
rendering options (chiavi `EdgeColorMode`, `TransparencySort`, `BackgroundColor`,
`DrawHorizon`, `SkyColor`, `DrawHidden`, `DisplaySectionPlanes`,
`DisplaySectionCuts`). Apre attivando la scena di contesto (live feedback nel
viewport). Ogni edit → coerce per tipo (hex→`Sketchup::Color`, bool, int) →
`ro[k] = v` → `styles.update_selected_style` (committa al persistente; senza
questo gli edit valgono solo per la sessione e all'attivazione successiva
SU riapplica lo stile salvato perdendo le modifiche).

**Segue la scena attiva** (dal 2026-10-16, come il Properties dialog):
`StyleDialog.follow_active(uid)` da `sm_select_page` e dal polling,
`StyleDialog.after_assign` dopo un cambio stile dalla lista. Era la
"confusione nella finestra di dettaglio dello stile" segnalata dall'utente:
la finestra restava legata allo stile da cui era stata aperta, quindi dopo un
cambio scena o un cambio stile dalla lista mostrava ancora il vecchio nome e
valori presi dal viewport (cioè da un altro stile), e al primo edit
`select_style!` rimetteva il vecchio stile nel viewport su una scena che non
lo usa. I valori mostrati vengono sempre dalle rendering options del
viewport: sono giusti solo se lo stile in edit è quello attivo, ed è per
questo che la finestra deve seguire la scena. In defer mode resta ferma.
Nome/descrizione: i commit mandano lo stile per cui sono stati scritti
(`style` nel payload) e `flushHeaderEdits` in `style_dialog.js` salva una
modifica rimasta in sospeso **prima** che lo state passi allo stile nuovo
(stessa trappola del Properties dialog: a finestra disattivata il blur non
arriva).

**Scope = sempre "all scenes using this style"**: l'API Ruby SU 2019 non
permette di clonare/rinominare uno stile programmaticamente
(`Sketchup::Style` non ha `name=`; `Sketchup::Styles#add_style` accetta solo
file `.style` da disco). Quindi "Only this scene" non è implementabile in
modo pulito. Banner nel dialog spiega: per override per singola scena,
duplicare lo stile via Window → Styles nativo, poi riassegnare con
right-click sulla lettera.

**Trappola "Color is for edges, not faces"**: il dropdown "Color" del Style
panel SU si riferisce al colore delle **linee/spigoli** (RenderingOption
`EdgeColorMode`). Esiste anche `FaceColorMode` per le facce, ma il controllo
nativo SU lo chiama "Color" e si applica agli edges — già confuso una volta
in dev, lasciato come `EdgeColorMode`.

**Valori reali di `EdgeColorMode` (verificati empiricamente):**
`0 = By material`, `1 = All same`, `2 = By axis`. **Controintuitivo**: 0 non
è "All same" come si aspetterebbe — nel Mini Style Manager le opzioni HTML
hanno `value="1"` per "All same" e `value="0"` per "By material".

**`TransparencySort`**: solo due valori reali in SU 2019: `0 = Faster`,
`2 = Nicer`. Il valore `1` ("Medium") non corrisponde a niente di nativo e
non produce effetti visibili — non esporre nella UI.

**X-Ray**: la chiave RenderingOptions per il modo X-Ray è `ModelTransparency`
(bool). Il nome `XRayAll` non esiste in SU 2019 — trovato per diff delle RO
prima/dopo toggle nativo.

**`use_style` + `use_rendering_options` = "Style and Fog" nativo**:
la UI nativa SU espone 7 checkbox (non 8). "Style and Fog" corrisponde a
ENTRAMBI i flag Ruby `use_style?` e `use_rendering_options?` — sempre settati
insieme. Nel plugin: un solo checkbox "Style and Fog" scrive entrambi. Il
flag `use_rendering_options` da solo non ha effetto visibile in SU 2019.

**Model axes: rendering option `DisplaySketchAxes` (bool)**. Contrariamente a
quanto si era concluso in passato (e a quanto SU documenta), il display degli
assi del modello SI è leggibile/settabile via `rendering_options['DisplaySketchAxes']`.
Scoperto via MCP `eval_ruby` su SU 2019.0.685 (vedi `docs/SU2019-LESSONS.md`,
sezione "MCP per il probing API"): `Object.constants.grep(/PAGE_USE/)` e l'enum
delle RO hanno rivelato la chiave, che la vecchia indagine "enumerando tutto"
aveva mancato. Verificato empiricamente: `ro['DisplaySketchAxes']=false` nasconde
gli assi nel viewport; ed è catturato **per-scena** via `PAGE_USE_RENDERING_OPTIONS`
(una scena con `use_rendering_options` ripristina il valore salvato). Quindi nel
Mini Style Manager Model Axes è un **checkbox stateful** come gli altri Display
controls — niente più `Sketchup.send_action(10522)`, `WIN_AXES_CMD_ID` né override
`axes_cmd_id`. **Lezione di metodo**: il MCP eval_ruby chiude in un turno indagini
API che prima richiedevano `tools/dump-*.rb` + copia/incolla dalla Ruby Console.

## Match Photo — cosa l'API non espone, e cosa invece si può fare

> ⚠️ **Sibling repo accoppiato**: `3dg_photomatch` vive in
> `C:\Claude\Sketchup Plugins\3dg_photomatch\` (remote
> https://github.com/debbio-code/3dg_photomatch). Le guard MP descritte
> qui sotto esistono **per le scene create da quel plugin**. Modifiche
> a una delle due parti vanno verificate sull'altra:
>
> - Se cambia `3dg_photomatch.rb` (es. flag impostati alla creazione MP,
>   chiamata `update_selected_style`, comportamento `add_matchphoto_page`),
>   le guard di SM+ qui sotto potrebbero richiedere aggiornamento.
> - Se cambia un guard di SM+ (es. block in `assign_style`, `update_page`,
>   `capture_style!`), assicurarsi che il comportamento atteso da
>   3dg_photomatch sia ancora coperto. In particolare: le scene create da
>   `add_matchphoto_page` nascono con `page.style == nil`, ed è quello che
>   rende necessaria la cattura dello stile (vedi "Style and Fog" più sotto).
>   Se un domani 3dg_photomatch salvasse uno stile alla creazione, la
>   cattura diventerebbe un no-op — non un problema, ma sapendolo si evita
>   di cercare un bug che non c'è.
> - Il `CLAUDE.md` di 3dg_photomatch contiene la stessa storia da
>   prospettiva opposta — leggi entrambi se devi toccare il dominio MP.
>
> **Stato al 2026-09-20.** La versione di riferimento di 3dg_photomatch è la
> **1.2.8 di Guido Bazzotti** (solver PnP in Ruby, niente più Python). Misurato
> su 19.0.685: `add_matchphoto_page` crea una scena che ricorda **solo**
> camera e layer visibili, `page.style == nil`; il `send_action('pageUpdate:')`
> che la 1.2.8 chiama subito dopo **ritorna `true` anche su Windows** (non
> tutti i selector Mac falliscono qui) ma un Update salva solo le proprietà
> già spuntate, quindi non cambia nulla. La copia patchata nel repo sibling
> (1.2.8 + un blocco in `apply_camera_to_sketchup`, proposta a Bazzotti in
> `PATCH-scena-completa-per-Bazzotti.md`) accende gli 8 flag e fa
> `page.update(PAGE_USE_ALL)` con la scena attiva: la stessa sequenza di
> `capture_style!`. Con quella versione le scene MP nascono complete e
> `capture_style!` / `style_missing?` diventano no-op su di esse — restano
> necessari per i file creati prima.


**Sintomo**: creare una nuova scena dal plugin partendo da una scena Match
Photo fa sparire la foto di sfondo nella nuova scena.

**Causa**: SU 2019 Ruby API non espone praticamente nulla del Match Photo
subsystem:
- `Sketchup::Page#matchphoto?` NON esiste
- `Sketchup::Page#matchphoto` NON esiste
- Nessun flag `use_matchphoto?` né costante `PAGE_USE_MATCHPHOTO`
- `Sketchup::Matchphoto` class NON definita
- `Page#attribute_dictionaries` e `Model#attribute_dictionaries` NON
  contengono nulla relativo a Match Photo (verificato con
  `tools/dump-matchphoto-attrs.rb`)
- Nessuna `Sketchup::Image` o ComponentDefinition nasconde la foto
- Nessun path di file immagine accessibile via attributi
- **Opacità "Foreground Photo" / "Background Photo"** (gli slider nella
  sezione Match Photo del pannello Styles → Edit) NON è esposta da
  nessuna parte. Verificato live via MCP `eval_ruby` (2026-07-07,
  SU 2019): enumerate tutte le **61** rendering options (`ro.each_pair`)
  → nessuna chiave photo/foreground/background-opacity/alpha; enumerate
  tutti i 5 provider di `model.options` (PageOptions, UnitsOptions,
  SlideshowOptions, NamedOptions, PrintOptions) → niente. Le uniche RO
  "fore/back" sono `ForegroundColor`/`BackgroundColor` (colori bordi/sfondo)
  e `FaceBackColor`/`DrawBackEdges`.
  Ri-verificato il **2026-08-01 con la scena Match Photo ATTIVA nel
  viewport** — la condizione in cui una chiave dovrebbe materializzarsi:
  61 chiavi prima, 61 dopo, **zero chiavi nuove**. Altri angoli battuti,
  tutti negativi: 14 nomi plausibili letti a mano
  (`ForegroundPhotoOpacity`, `PhotoOpacity`, `DisplayForegroundPhoto`...)
  → tutti `nil`; `Sketchup::Style` **è un `Entity`** e quindi espone
  `attribute_dictionaries`/`get_attribute`, ma sullo stile MP ritorna
  `nil`; `page.attribute_dictionaries` vuoto; **`page.rendering_options`
  ritorna `nil`** in SU 2019; il formato `.style` su disco non contiene
  campi photo/opacity. (La costante globale `PhotoMatch` che compare in
  `Object.constants` è il plugin `3dg_photomatch`, non un'API SU.)
  ⚠️ **La feature è comunque implementata** (2026-08-01): il valore vive
  nel pannello nativo, che su Windows è Win32, e i suoi slider sono
  `msctls_trackbar32` veri — leggibili e scrivibili dall'interno di
  SketchUp. Vedi la sezione **"Controlli dei pannelli nativi
  (`Core::NativePanel`)"**. La conclusione precedente ("archiviata come
  non fattibile") era giusta sull'API e sbagliata sulla feature: non
  confondere "l'API non lo espone" con "non si può fare".

L'unica API esposta è `Sketchup::Pages#add_matchphoto_page(image_filename,
camera, page_name)`, che richiede il path della foto — non leggibile
dall'API. (La foto però è recuperabile dal `.skp`: vedi più sotto.)

### RISOLTO (2026-07-31): `pages.add` era l'unico colpevole

**La vecchia teoria dei "due binari diversi" era sbagliata.** Sosteneva che
solo il click manuale sul menù raggiungesse l'handler C++ con accesso al
Match Photo, mentre `send_action(21067)` sarebbe stato instradato su un
handler "scripting-safe" che lo bypassa. Non è così.

Verificato live su SU 19.3.253 (modello `Roman - Esecutivo.skp`):

| Via | Foto nella scena creata |
|---|---|
| `pages.add(name)` | ❌ persa — **è l'unico percorso che la perde** |
| `Sketchup.send_action(21067)` | ✅ **0 differenze su 47.000 campioni** |
| `PostMessage(WM_COMMAND, 21067)` al frame Win32 | ✅ 0 differenze |

**Come verificare** (usare questo, non le proprietà della pagina):
attivare un'altra scena, tornare sulla nuova, `view.write_image` e
**confrontare i pixel** con un render dell'originale. Leggere
`aspect_ratio` / `is_2d?` NON basta — vedi falsi positivi più sotto.

**Perché l'errore è sopravvissuto così a lungo**: `send_action` è
**asincrono**. Accoda il comando e ritorna subito; nella stessa chiamata
Ruby `pages.count` è ancora quello di prima e la pagina non esiste
ancora. Chi controlla immediatamente dopo vede "non ha fatto niente" e
conclude che non funziona. Quella misura fragile è finita in questo file
promossa a *"limite invalicabile"*, e da lì nessuna sessione l'ha più
rimessa in discussione. **Lezione di metodo: una misura negativa su
un'API asincrona non è una prova.** (Trappola viva: è ricascato nello
stesso errore anche chi ha scritto il fix, misurando il callback prima
che il timer scattasse.)

**Implementazione** (`SceneModel.add_from_view`, ramo `is_mp`):

- `add_from_view_native` → `send_action(add_scene_cmd_id)`;
- `await_native_page` → catena di `UI.start_timer(0.05)` (max 60 giri)
  che rileva la pagina nuova per diff di `page.object_id` (**stabile in
  sessione**, verificato);
- `finalize_native_page` → nome, flag, override visibilità layer, uid,
  dentro `start_operation(..., transparent=true)` così un solo Ctrl+Z
  annulla scena + finalizzazione insieme;
- `add_from_view` accetta un blocco `on_created`, chiamato in linea nel
  ramo normale e **dal timer** nel ramo MP. Il valore di ritorno è la
  Page solo nel ramo sincrono: **chi chiama deve usare il blocco**;
- la finalizzazione scrive un flag **solo se differisce** (write spuri
  costano ~5s sui modelli con AttributeObserver terzi), e il dialog dello
  stile dirty è saltato di proposito: il ramo "Save as new style"
  cambierebbe `selected_style` sostituendo lo stile che porta la foto;
- **`use_style` / `use_rendering_options` NON sono più esclusi**
  (2026-08-01): venivano lasciati spenti per la vecchia teoria del
  "toccarli su MP crasha", smontata dal fix del null-deref. Ora li accende
  `capture_style!`, che scrive i flag **e** cattura lo stile nella stessa
  mossa — accenderli e basta è ciò che lascia la pagina nello stato che
  splatta quando `page.style` è `nil`. Risultato: la scena copiata da una
  MP nasce con tutte e 8 le proprietà spuntate (grip **giallo**, non
  rosso). Precondizione di `capture_style!`: la pagina dev'essere quella
  attiva — il comando nativo la attiva, ma se non lo fosse la cattura
  viene **saltata con un warning**, mai forzata attivandola in quello
  stato. Stessa protezione difensiva aggiunta al ramo sincrono
  (`pages.add` con i Default Scene Properties che hanno "Style and Fog"
  spento produceva `page.style == nil` + flag accesi = stesso stato
  pericoloso);
- command ID overridabile:
  `Sketchup.write_default('SceneManagerPlus', 'add_scene_cmd_id', N)`.

**Differenza visibile**: il comando nativo inserisce la scena **subito
dopo quella attiva**, mentre `pages.add` accodava in fondo.

### `matchphoto?` dà falsi positivi (2026-07-31)

L'euristica resta `page.camera.aspect_ratio != 0`. Ma `pages.add` copiava
la camera MP (aspect incluso) **senza** la foto: le scene create dal
vecchio percorso restano quindi marcate come Match Photo pur non
avendola. Col fix non se ne creano di nuove, ma i file esistenti ne
contengono. L'unico segnale davvero affidabile trovato finora per
distinguerle è renderizzare e guardare lo sfondo.

### La foto Match Photo È dentro il `.skp` (2026-07-31)

Non serve più per `add_from_view`, ma serve per la **clipboard
cross-file**, dove oggi le scene MP sono escluse per principio.

Nel binario del `.skp` c'è il path della foto come stringa **UTF-16**
(relativo al modello, es. `.\Rilievo\Foto\2026-06-04 19.12.32.jpg`),
subito dopo il blocco di geolocalizzazione della scena. **~90 byte più
avanti inizia il JPEG completo**, a piena risoluzione (4096×3072 nel caso
provato, aspect coincidente con `page.camera.aspect_ratio`).

Note pratiche:
- funziona anche quando il **file originale su disco non esiste più** —
  ed era il caso reale;
- serve il `.skp` **salvato**: il modello in RAM non basta;
- per isolare il JPEG **non fidarsi del primo `FF D9`** (il thumbnail
  EXIF ne ha uno suo, e si ottiene un file troncato): passare una coda
  abbondante al decoder lasciandogli ignorare il resto, oppure cercare il
  primo `FF D9` che produce un decode valido;
- anche le texture dei materiali stanno nello stesso file con lo stesso
  schema: distinguerle per path (quelle MP sono relative, `.\`) o per
  aspect ratio.

Con questo `add_matchphoto_page(foto_estratta, camera, nome)` torna
percorribile. Incognita mai testata: se la calibrazione two-point
sopravviva (`camera.is_2d?`) — vedi "Two Point Perspective" in
`docs/SU2019-LESSONS.md`.

Documentazione di partenza: `tools/dump-matchphoto-api.rb` (cosa l'API
Ruby espone su Match Photo) e `tools/dump-matchphoto-attrs.rb` (cosa
salva negli attribute_dictionaries — niente di utile).

### RISOLTO (2026-08-01): "Style and Fog" era un null-deref, non una maledizione MP

**Sintomo storico**: accendere "Style and Fog" (`use_style` +
`use_rendering_options`) su una scena Match Photo da SM+ portava al
BugSplat alla successiva attivazione. Ripiego adottato per mesi: il
checkbox non toggava, apriva il pannello **Scenes nativo** e l'utente
metteva la spunta lì.

**Causa reale** (misurata su 19.3.253 via MCP `eval_ruby`): non c'entrano
né Match Photo né i setter Ruby. Quelle pagine hanno **`page.style == nil`**
— non hanno MAI salvato uno stile, perché sono nate con i flag di stile
spenti (`add_matchphoto_page` di plugin terzi, o il vecchio
`pages.add` di SM+). Accendere `use_style` significa "all'attivazione
ripristina lo stile salvato": se non ce n'è uno, `pages.selected_page = page`
mette **`model.styles.selected_style` a `nil`** e da lì il modello è in uno
stato dal quale qualunque operazione successiva può splattare.

Sequenza verificata, con dentro il controllo negativo:

| Passo | `page.style` | `styles.selected_style` |
|---|---|---|
| partenza (scena MP legacy) | `nil` | ok |
| `use_style = true` (solo flag) | `nil` | ok |
| → attivazione | `nil` | **`nil`** ← qui nasce lo splat |
| `use_style = true` + `page.update(8\|2)` con la pagina attiva | lo stile corrente | ok |
| → attivazione, ripetuta | stabile | ok, **foto intatta** |

Il pannello nativo non usa un "pathway C++ pulito": fa esattamente
flag + cattura, cioè quello che ora fa `SceneModel.capture_style!`.

**Fix applicato** — `Core::SceneModel.capture_style!` / `style_missing?`,
chiamati da `update_page`, `Buffer.flush!` e dal comando "Save all
properties" in `main.rb`. Due vincoli d'ordine non negoziabili:

1. la pagina va **attivata PRIMA** di scrivere i flag — attivarla dopo
   significa attivare proprio la combinazione che azzera `selected_style`;
2. `page.update` cattura ciò che il viewport mostra **adesso**, quindi la
   pagina deve essere quella attiva (in `Buffer.flush!` le pagine da
   catturare sono rimandate a un secondo passaggio per questo).

La condizione è `page.style.nil?`, **non** `matchphoto?`: è generale, le
scene MP sono solo il caso in cui capita in pratica. Una volta che una
pagina ha uno stile salvato, spegnere e riaccendere il flag **non** lo
perde (verificato) — il pericolo esiste solo alla prima accensione.

**Persistenza verificata**, ed era la prova che contava di più: salvato il
file e riletto davvero da disco, flag e stile ci sono ancora e le foto sono
intatte. Se il flag persistesse e lo stile no, riaprire il file ricreerebbe
lo stato che splatta — il fix sarebbe peggio del problema. Per forzare una
rilettura di un file già aperto (serve per rifare questa prova) vedi
`SU2019-LESSONS.md`: `open_file` sullo stesso path è un **no-op** che ritorna
`true`, e `file_new` è **accodato** come `send_action`.

**Lezione di metodo, la stessa di `send_action`**: "scrivere i flag su una
scena MP crasha" era una correlazione osservata una volta e promossa a
causa. La causa vera si vedeva leggendo `page.style` un istante prima
dell'attivazione. Prima di aggirare un crash con un ripiego UI, misurare
*quale stato* il crash trova.

### Crash pattern: write spuri sui flag `use_*` su scene MP (2026-05)

Scoperto debuggando interazione con plugin terzo `3dg_photomatch`: scrivere
TUTTI i flag `page.use_xxx = v` (anche su quelli già allineati al valore
corrente) dentro una singola `start_operation` su una scena Match Photo
→ il subsystem MP C++ marca lo state interno come dirty → al successivo
`pages.selected_page = page` (anche un semplice click in SM+) il restore
re-entra sopra uno state non più consistente → BugSplat.

Riprodotto deterministicamente: scrivere un singolo flag (`p.use_axes = true`)
non crasha; iterare e scrivere tutti gli 8 con `p.send(setter, v)` senza
controllo se sono cambiati → crash al re-attivare la scena.

**Fix applicato** in `SceneModel.update_page` e `Buffer.flush!`: scrivere
un flag solo se `current != v`. Beneficio collaterale anche sui modelli con
AttributeObserver di plugin terzi (meno write = meno freeze a 5s).

**Regola generale per il futuro**: ogni volta che si scrivono attributi/flag
su `Sketchup::Page` in loop, fare il diff `current_value != new_value` prima
del setter. Non è solo questione di performance — è questione di stabilità.

⚠️ **Questa diagnosi è probabilmente sbagliata nella parte "write spuri"**
(vedi la sezione precedente, 2026-08-01). Il repro citato — "scrivere tutti
gli 8 flag crasha, `p.use_axes = true` da solo no" — si spiega interamente col
null-deref: fra gli 8 c'è `use_style = true`, e quelle pagine avevano
`page.style == nil`; `use_axes` da solo non tocca lo stile. Non è stato
rimisurato isolando le due ipotesi. La regola del diff **resta valida** per
un'altra ragione, quella sì verificata: sui modelli con AttributeObserver di
plugin terzi ogni write costa ~5s.

### RISOLTO (2026-08-01): cambiare stile a una scena MP si può — era lo stesso null-deref

**Storia**: `SceneModel.assign_style` (e di riflesso "+ New style…") era
**vietato** sulle scene MP, con questa motivazione agli atti: *"`page.update`
con bit STYLE+RO sovrascrive lo stile MP interno (background foto) →
corruzione → splat; e comunque sostituire lo stile MP toglie la foto"*.
Il click destro sul badge lettera deviava sul pannello Styles nativo.

**Rimisurato**, un passo per volta, con **confronto di render** (non leggendo
proprietà): scena MP reale su 19.3.253, `styles.selected_style = altro` →
`page.update(8|2)` → uscita e rientro nella scena → `save` + rilettura da
disco.

| Passo | Esito |
|---|---|
| cambio stile attivo stando sulla scena MP | nessun crash, **foto presente** |
| `page.update(STYLE\|RO)` per legare la scena | nessun crash |
| esco e rientro (dove arrivava il BugSplat) | nessun crash, foto e `is_2d?` intatti |
| rimetto lo stile MP originale | render **identico** alla partenza |
| salvo, riapro da disco | foto presente, stile nuovo mantenuto |

**Due affermazioni della vecchia motivazione erano false**:

1. **La foto NON è agganciata allo stile.** Cambiando stile la foto resta;
   cambia solo come è disegnata la geometria. Coerente col fatto, già noto,
   che **nessuna delle 61 rendering options ha a che vedere con la foto**:
   se la foto non è nelle RO, uno stile non può portarsela via.
2. **Il crash non era del Match Photo.** È lo stesso null-deref di "Style and
   Fog": quelle scene hanno `page.style == nil` (le MP di plugin terzi
   nascono così) e accendere `use_style` su una pagina senza stile salvato
   mette `selected_style` a `nil`. Le scene MP di questo test uno stile ce
   l'avevano (`[Architectural Design Style]1`, il duplicato che SU crea da
   sé) e infatti non è successo nulla.

**Fix applicato**:
- `assign_style`: il divieto è sostituito da `confirm_mp_style_change` —
  `UI.messagebox` OK/Cancel mostrato **una sola volta per macchina**
  (`Sketchup.write_default('SceneManagerPlus', 'mp_style_change_ack', true)`;
  rimettere a `false` per rivederlo). Serve solo perché l'operazione cambia
  visibilmente il disegno e può partire da un clic destro di striscio.
- `assign_style` chiama `capture_style!(p) if style_missing?(p)` **con la
  pagina già attiva**, prima di toccare `selected_style`. È il vero
  discrimine, e copre le scene MP di `3dg_photomatch`.
- `sm_style_new` (`ui/dialog.rb`) chiede la conferma **prima** di creare lo
  stile: `assign_style` la chiederebbe da sé, ma a stile già creato, e un
  annullamento lascerebbe uno stile orfano nel modello.
- `app.js`: rimossa la deviazione `is_matchphoto → openNativeStylesPanel` nel
  `contextmenu` del badge. Il callback `sm_open_native_styles` e
  `SMBridge.openNativeStylesPanel` restano (non più chiamati da lì).

**NON verificato** (da fare quando capita sotto mano un file adatto): il ramo
`capture_style!(p) if style_missing?(p)` dentro `assign_style` è stato scritto
per le scene MP di `3dg_photomatch` (`page.style == nil`) ma **collaudato solo
su scene MP che uno stile ce l'avevano già** — nel file di prova non c'erano
scene senza stile. Il ramo è difensivo e replica una sequenza già verificata
altrove (il fix "Style and Fog"), ma non è stato esercitato in quella
condizione. Se un domani riappare un BugSplat assegnando uno stile a una scena
MP, **è il primo posto da guardare**.

⚠️ **Terza volta che la stessa diagnosi sbagliata viene smontata** (dopo
`send_action` e "Style and Fog"). Il pattern è sempre lo stesso: un crash
osservato una volta su una scena MP, promosso a proprietà del Match Photo,
e da lì mai più rimesso in discussione. Se in questo file trovi un'altra
frase del tipo "su Match Photo non si può X", **prima di costruirci sopra un
ripiego, misura quale stato il crash trova** — di solito è `page.style`.

### Letter badge "?" = scena MP (sintomo diagnostico)

Se nel main dialog di SM+ il letter badge di una scena mostra `?`, significa
che `page_style_name` ritorna nil.

Causa misurata (2026-08-01, 19.3.253): quasi sempre **`page.style` è proprio
`nil`** — la pagina non ha mai salvato uno stile. Non è che "lo stile MP non
sia enumerato in `model.styles`": su un file MP reale il suo stile c'era
eccome (`"[Architectural Design Style]1"`, il duplicato che SU crea per la
scena MP). Il badge resta comunque un buon marker delle scene MP di plugin
terzi, perché sono quelle che nascono senza stile salvato.

Conseguenza del fix "Style and Fog" (sezione sopra): appena si accende quel
flag la pagina acquisisce uno stile e **il `?` diventa una lettera**.

### `add_matchphoto_page` lascia lo selected_style dirty

`Sketchup::Pages#add_matchphoto_page` configura `model.rendering_options`
per il background image MP, ma NON committa lo stile risultante. Il Match
Photo nativo dopo aver creato la scena chiama internamente
`styles.update_selected_style`. Plugin terzi che usano solo
`add_matchphoto_page` (es. `3dg_photomatch` nella sua versione originale)
lasciano lo stile precedente "dirty" — se l'utente clicca "Update" nello
Style panel inquina lo stile uscente con le RO Match Photo. Disastro.

**Per chi scrive plugin che usano `add_matchphoto_page`**: chiamare
`model.styles.update_selected_style` subito dopo, come fa il nativo.
Applicato nella nostra copia patchata di `3dg_photomatch.rb`.

## Controlli dei pannelli nativi (`Core::NativePanel`) — 2026-08-01

Quando l'API Ruby non espone un'impostazione **ma il pannello nativo sì**, il
plugin può pilotare il controllo Win32 vero. Primo (e per ora unico) uso:
l'opacità Foreground/Background Photo della sezione Match Photo del pannello
Styles, che non esiste da nessuna parte nell'API (vedi la sezione Match Photo
per l'elenco degli angoli battuti).

**`fiddle` funziona dentro SU 2019** (stdlib Ruby): si parla con `user32.dll`
direttamente, niente spawn di PowerShell come per `TextRender`/`TitleBlock`.
Le `SendMessage` partono dal thread UI di SketchUp, che è lo stesso che
possiede quelle finestre → sono chiamate sincrone dirette alla window proc,
nessun rischio di deadlock.

### Le due trappole che fanno "non succede niente"

1. **`TBM_SETPOS` da solo non basta**: sposta il cursore dello slider ma NON
   notifica il parent. Serve il `WM_HSCROLL` successivo
   (`SB_THUMBPOSITION` + `SB_ENDSCROLL`, con l'hwnd della trackbar in lParam),
   altrimenti l'applicazione non sa che il valore è cambiato.
2. **`BM_SETCHECK` idem**: cambia solo il disegno della checkbox, serve il
   `WM_COMMAND`/`BN_CLICKED` al parent.

Con solo il primo messaggio tutto "sembra" funzionare (rileggendo il controllo
il valore è quello nuovo) ma il viewport non cambia: verificare sempre con un
confronto di render, non con la rilettura del controllo.

### Identificazione dei controlli: etichetta, non ID

Gli ID numerici non sono documentati e cambiano tra versioni. La strada
primaria è l'**etichetta**: nel pannello ogni slider segue immediatamente la
propria checkbox, quindi si cerca il `Button` con testo "Foreground Photo" e
si prende la prima trackbar dopo di lui. Si auto-valida (ha ritrovato
esattamente gli ID mappati a mano). Gli ID restano come fallback per SU
localizzato, sovrascrivibili con `write_default` (`mp_fg_track_ctrl_id` ecc.),
stessa convenzione di `add_scene_cmd_id`.

Per rimappare su un'altra versione: **`Core::NativePanel.dump('Styles')`**
stampa classe/id/testo/valore di ogni controllo. È l'equivalente di
`tools/dump-su-menu.ps1` per i command ID dei menu.

Mappa su 19.3.253: `Button 2881 "Foreground Photo"` + trackbar `2884`,
`Button 2880 "Background Photo"` + trackbar `2882` (range 0..100).

### Note operative

- **Dove sta il pannello dipende da come l'utente ha sistemato i tray**
  (misurato 2026-09-20 su 19.0.685, dopo che su questa postazione la sezione
  Match Photo risultava "not reachable"): pannello flottante → finestra
  top-level col titolo; tray flottante ("Tray N") → MiniFrame top-level con
  dentro un dialog `#32770` il cui testo è il titolo; tray **agganciato** alla
  finestra principale ("Default Tray") → il dialog `#32770` è un discendente
  della finestra principale di SU. La prima versione cercava solo il primo
  caso. `NativePanel.panel` ora prova tutti e tre (`find_dialog_titled`,
  profondità ≤ 6). Se non esiste proprio, `panel!` lo apre con
  `UI.show_inspector`.
- I controlli rispondono ai messaggi **anche quando il pannello è su una
  scheda nascosta** del tray, e le **scritture** fanno presa comunque. ⚠️ Ma
  le **letture** in quello stato possono essere **vecchie**: il pannello
  rinfresca i suoi controlli solo quando viene mostrato (letto 0/0 da
  nascosto, 80/100 appena visibile, senza che nulla fosse cambiato).
  `match_photo_state` espone `panel_visible`, e la sezione Match Photo del
  Mini Style Manager mostra una nota "valori forse non aggiornati" quando è
  `false`. Da studiare se serve: forzare il refresh da codice
  (`show_inspector` ritorna `true` ma non rende visibile la scheda nello
  stesso tick).
- Gli hwnd sono cachati e validati con `IsWindow`, così la chiusura del
  pannello non lascia handle morti.
- Tutto degrada: se `fiddle` manca o il controllo non si trova, i chiamanti
  disabilitano la UI invece di fallire.

### Sezione "Match Photo" nel Mini Style Manager

Checkbox + slider 0-100 + campo numerico per Foreground e Background Photo.
Dettagli non ovvi:

- **Visibile solo sulle scene Match Photo** (`state.is_matchphoto`): i controlli
  nativi esistono per qualunque stile ma non fanno nulla altrove. Il contesto è
  la scena da cui il dialog è stato aperto (fallback: la scena attiva).
  `match_photo_state` viene letto solo se serve — sulle scene normali non
  cammina nemmeno l'albero delle finestre.
- ⚠️ **`update_selected_style` SERVE, e serve che lo stile sia dirty**
  (2026-09-20, sostituisce la nota precedente "regge al cambio scena anche
  senza commit", che era **falsa**: misurato con confronto di render, 100 →
  30 → cambio scena → 100). Due condizioni, entrambe necessarie:
  1. la scrittura deve far segnare a SketchUp lo stile come modificato
     (`active_style_changed == true`). Per la **checkbox** basta il
     `BM_SETCHECK + WM_COMMAND` di sempre. Per lo **slider** no: né
     `WM_HSCROLL`, né la tastiera (`VK_RIGHT`), né `TRBN_THUMBPOSCHANGING`
     lo segnano — cambiano il viewport e basta. L'unica via è un **click
     emulato col mouse sul cursore** (`TBM_SETPOS` silenzioso al valore
     esatto, poi `WM_LBUTTONDOWN/UP` al centro del `TBM_GETTHUMBRECT`);
  2. poi `styles.update_selected_style` (= il bottone Update del pannello
     nativo). `StyleDialog.commit_style!` lo fa dopo ogni checkbox e sul
     valore **finale** dello slider (`final: true` dal JS), non a ogni tick.
  Con entrambe la modifica regge al cambio scena (render identico prima e
  dopo). Il salvataggio su `.skp` e rilettura **non è stato verificato**, ma
  ora passa dalla stessa strada del pannello nativo (stile dirty + Update).
- Drag throttlato a 60ms: ogni invio è un messaggio Win32 + un redraw.
- Dopo ogni scrittura si ri-pusha lo stato **letto dal pannello**: se la
  scrittura non fa presa la UI torna al valore reale invece di mentire.

### ⚠️ `selected_style = <stile già selezionato>` NON è un no-op

Riassegnare lo stile corrente **riapplica lo stile salvato e scarta le
modifiche pendenti**. `StyleDialog.select_style!` ora esce subito se il target
è già selezionato: senza quella guardia, ogni tick del drag dello slider Match
Photo (che passa da `select_style!` prima di scrivere) azzerava la scrittura
precedente. Vale per qualunque codice futuro che tocchi `selected_style=`.

### Rinfresco delle letture (2026-09-20)

SketchUp aggiorna i controlli della scheda Edit **solo quando la scheda viene
mostrata**: a tray nascosto, o con la scheda Select davanti, si leggono valori
vecchi (0/0 su un pannello mai mostrato). `refresh_styles_panel!` simula la
selezione della scheda (`TCM_SETCURSEL` + `WM_NOTIFY/TCN_SELCHANGE` al parent,
stessa famiglia della trappola `TBM_SETPOS`) e la rimette com'era: **funziona
anche a tray nascosto** (letto 60 vecchio, poi 100 vero). Non si fa niente se
il pannello è visibile e già su Edit. Non gestita la **sotto-pagina**
(Edge/Face/…/Modeling): i suoi bottoni ignorano `BM_CLICK` e `WM_COMMAND`;
nei test era sempre Modeling. `match_photo_state` espone `refreshed`, e la UI
avvisa se è `false`.

### Non verificato

Se il valore finisca nel `.skp` salvato e riletto. `model.modified?` non
diventa mai `true`, quindi i proxy non bastano: serve salvare e rileggere da
disco. Ora però la scrittura passa dalla stessa strada del pannello nativo
(stile dirty + Update), e regge al cambio scena.

## Stili nativi: creazione + rinomina (2026-08-01 — sostituisce il pool)

> ⚠️ **Il pool dei 25 slot e i nickname NON esistono più.** Le sezioni
> "Fase 1A…1E" più sotto sono conservate come storia del perché il codice
> ha avuto quella forma, ma descrivono API rimosse
> (`allocate_new_slot*`, `prompt_nickname_loop`, `next_free_slot_index`).
> Il riferimento attuale è questa sezione.

### Cosa era sbagliato

Tutta l'architettura precedente poggiava su "`Sketchup::Style#name=` non
esiste in SU 2019". **È falso.** `name=` e `description=` esistono,
funzionano, e **persistono nel `.skp` salvato e riletto da disco**
(verificato 2026-08-01 su 19.3.253 — vedi tabella sotto). Da lì:

- **un solo template** (`assets/styles/_template.style`) importato N volte e
  rinominato subito dopo ogni import ⇒ stili illimitati con nomi arbitrari.
  I 25 `slot_NN.style` sono stati cancellati;
- **i nickname erano una finzione resa necessaria dal nome non scrivibile**.
  Ora il nome nativo è il nome: Window → Styles di SketchUp mostra finalmente
  la stessa cosa che mostra il plugin.

### Fatti verificati (19.3.253, 2026-08-01)

| Verifica | Esito |
|---|---|
| `style.name=` / `description=` dopo save + rilettura da disco | ✅ persistono |
| Legame scena→stile dopo rename | ✅ regge — è **per riferimento**, non per nome (come le istanze di un componente rinominato). Vale anche dopo reload |
| Rename sporca lo stile | ✅ no, `active_style_changed` resta `false` |
| `add_style` dello stesso file N volte | ✅ crea N stili distinti |
| `Style#persistent_id` | ❌ **stub, ritorna 0** (come `Material`) — inutilizzabile come chiave |
| Identità wrapper `Style` (`==` / `object_id`) | ✅ stabile in sessione |

### ⚠️ Unicità dei nomi: la trappola che obbliga a validare

SU **non valida l'unicità in sessione** (due stili omonimi convivono
tranquillamente), ma **al salvataggio ne rinomina uno in silenzio** con un
suffisso numerico (`"Foo"` + `"Foo"` → `"Foo"` + `"Foo1"`), e **non è
deterministico quale** dei due lo prenda. Siccome i metadata del plugin
(`SMP_style_colors`) sono chiavati per nome, un duplicato lascerebbe appunti
orfani **dopo la riapertura del file**, quando la causa non è più visibile.

Quindi l'unicità la impone il plugin, a monte: `style_name_taken?`,
`unique_style_name` (suffisso " 2", " 3"…), `rename_style` che rifiuta i
duplicati. Non è una rifinitura: è il requisito che tiene in piedi il resto.

### API `Core::Styles` attuale

| Funzione | Note |
|---|---|
| `import_template(m)` | Importa `_template.style` e ritorna lo Style nuovo. Identificazione **per identità wrapper** (`before`/`after` diff con `==`), NON per nome: il nome embedded può già esistere nel modello (file legacy) e un diff per nome fallirebbe in silenzio |
| `create_style(name:)` | Stile nuovo con le RO del template |
| `create_style_from_viewport(name:)` | Cattura le RO correnti (dirty edit inclusi) — usato da "+ New style…" e dal ramo "Save as new" del dirty-style dialog |
| `create_style_from_ro_hash(ro, name:)` | Snapshot RO arbitrario — usato dal paste cross-file |
| `rename_style(old, new)` | Rinomina + `rekey_metadata`. `false` se il nome è occupato |
| `rekey_metadata(old, new)` | Sposta il badge color; **cancella** il nickname legacy (dopo un rename esplicito il nome nativo è la verità) |
| `set_description` / `get_description` | Campo nativo SU |
| `prompt_style_name_loop(title:, label:, default:)` | Sostituisce `prompt_nickname_loop`. Ritorna stringa non vuota o `:aborted` |
| `legacy_nickname_candidates` / `migrate_legacy_nicknames!` | Migrazione (sotto) |

⚠️ **Dal 2026-10-16 uno stile ha UN nome solo, anche nei file legacy.**
`display_name`, `get_nickname`, `set_nickname`, `display_name_taken?` sono
stati rimossi; `styles_map` manda `{ name, color, letter }` e nessuna finestra
mostra più il nickname né la riga "Native:". Scelta dell'utente: due nomi per
lo stesso stile confondevano, e contribuivano alla "confusione nella finestra
dello stile". Conseguenza accettata: in un file legacy non migrato si vede
`SM+ Slot NN` finché non si preme il bottone di migrazione qui sotto. Il
dizionario `SMP_style_nicks` resta nel modello solo per quella migrazione (e
viene ripulito da rename/purge). La clipboard copia il nome nativo; il paste
legge ancora `nickname` dai `clipboard.json` vecchi.

### Migrazione dei file legacy — bottone, mai automatica

Settings → Styles → **"Update legacy style names…"**
(`sm_settings_migrate_style_names`): per ogni stile con nickname, il nickname
diventa il nome nativo, il badge color lo segue, la entry del dict sparisce.
Collisioni risolte con `unique_style_name`. Tutto in **una sola
`start_operation`** (i write di attributi costano ~5s l'uno sui modelli con
AttributeObserver di plugin terzi).

**Scelta esplicita dell'utente (2026-08-01): mai in automatico all'apertura.**
Rinominare stili dentro file già consegnati o condivisi (vedi la nota su
Version Control X) è una decisione sua, non un effetto collaterale.

(Fino al 2026-10-16 c'era anche una migrazione "opportunistica": il campo
Name del Mini Style Manager mostrava il nickname e committarlo rinominava lo
stile. Non esiste più: il campo mostra il nome nativo.)

⚠️ **Dopo un rename, `StyleDialog` aggiorna `@style_name`**: senza,
`select_style!` / `apply_changes` dei callback successivi cercherebbero un
nome che non esiste più.

### Preset di stile (`Core::StylePresets`) — 2026-10-24

Stili pronti che il plugin ricrea in qualunque file: **Photomatch**, **Disegni
Tecnici**, **Prospettive**, **Prospettive (cielo più chiaro)**, rifatti sugli
stili omonimi costruiti a mano dall'utente (screenshot del Mini Style Manager;
Prospettive ricontrollato il 2026-10-24: cielo `#5787d2`, orizzonte `#8fbde6`).
Nel picker del badge lettera
(tasto destro) ce n'è una voce per preset sotto "+ New style…"
(`sm_style_preset { ids, preset }`, elenco in `state.style_presets`). Gli
stessi preset compaiono **sempre**, anche se lo stile non è ancora nel modello,
nel selettore stile del Mini Style Manager, gruppo "New style from preset" in
fondo (`sm_style_pick_preset { preset }`, bersaglio = la scena di contesto,
`state.style_presets` anche lì). Entrambe le strade: crea lo
stile con `create_style_from_ro_hash` (template + rendering options +
`description`) e lo assegna alle scene bersaglio, senza chiedere il nome. Se
uno stile con quel nome esiste già: YES = usa quello, NO = nuovo
"Nome 2", CANCEL. Conferma Match Photo chiesta **prima** di creare lo stile,
come in `sm_style_new`. Per aggiungere un preset basta una voce in `PRESETS`.

- `description`: `nil` = quella del template, `''` = vuota.
- `badge_color`: colore del badge lettera, il colore che domina la vista (cielo
  se acceso, altrimenti sfondo): Photomatch grigio `#ccccc9`, Disegni Tecnici
  bianco, le due Prospettive il loro cielo. Scritto **solo alla creazione**,
  dentro l'operazione di `create_style_from_ro_hash` (kwarg `badge_color:`,
  un solo Ctrl+Z); poi è dell'utente e non segue i cambi di cielo (scelta
  dell'utente). Riusando uno stile omonimo (YES) il badge non si tocca.
- `match_photo` (solo Photomatch): Foreground off / Background on, scritte dal
  pannello Styles nativo (`NativePanel`) e solo se fra le scene bersaglio c'è
  una Match Photo (si attiva quella e poi si torna indietro; in defer mode solo
  se è già quella attiva). **Opacità non impostate**: nello screenshot di
  riferimento valevano 0/0, la tipica lettura vecchia del pannello. Se l'utente
  le vuole, `opacity: N` nella voce.
- ⚠️ **Mai provato dentro SketchUp** quando è stato scritto (niente Ruby sulla
  postazione, MCP spento): solo il JS, nel browser. Se qualcosa non va, il
  primo indiziato è il ramo Match Photo (`apply_match_photo!`).

**Descrizione dello stile che "non si salva"** (segnalato lo stesso giorno),
due correzioni perché la causa non è stata misurata:
1. `style_dialog.js` salva la descrizione anche dopo 800 ms di pausa nella
   scrittura, non solo sul blur (in CEF il blur non arriva cliccando fuori
   dalla finestra o chiudendola). Col nome no: ogni salvataggio è una rinomina.
2. `Core::Styles.update_selected_style_keeping_description` al posto di
   `update_selected_style` dove si aggiorna uno stile esistente (Mini Style
   Manager, YES del dialog "stile modificato"): rilegge la descrizione prima
   e la rimette se l'Update l'ha cambiata. Sospetto: l'Update copia la copia
   di lavoro di SU, che la descrizione scritta via Ruby non l'ha. Se succede
   davvero, in Ruby Console compare "update_selected_style changed the
   description…": è la prova che mancava, da riportare qui.

### Storia (obsoleta, per contesto)

Le sottosezioni "Fase 1A…1E" seguenti descrivono il pool. Conservate perché
spiegano perché esistevano `SMP_style_nicks`, la validazione sui display_name
e il messagebox "pool esaurito" — non perché siano ancora vere.

## Style pool + nickname per-modello (Fase 1A — "+ New style…") — RIMOSSO

**Problema che si credeva irrisolvibile**: SU 2019 Ruby API non permette di:
- creare programmaticamente un nuovo stile da zero (`Styles#add_style`
  accetta solo `.style` file da disco) — ✅ vero,
- rinominare uno stile esistente (`Sketchup::Style#name=` non esiste) —
  ❌ **FALSO**, vedi sezione sopra,
- clonare uno stile (no `Style#save_as`, no `Style#duplicate`) — ✅ vero,
  ma irrilevante una volta che si può rinominare.

**Soluzione architetturale**: due meccanismi disaccoppiati che insieme
emulano la creazione di stili nuovi con nomi arbitrari.

### 1. Pool di slot bundled (`Core::Styles.allocate_new_slot`)

25 file `.style` pre-generati in `scene_manager_plus/assets/styles/slot_NN.style`,
ciascuno contenente uno stile col nome embedded `"SM+ Slot NN"` (NN = 01..25).
Generati one-shot via `tools/generate-slot-styles.rb` + un `_template.style`
esportato a mano dal native Styles browser (SU 2019 non espone Style#save_as
da API, quindi il dev fa l'export manuale una volta, poi PowerShell +
System.IO.Compression duplica e rinomina lo style.name dentro
`document.xml`). Vedi commit del tool e `tools/_slot_styles_ps.ps1`.

Due funzioni di allocazione, una primitiva e una di alto livello:

**`allocate_new_slot(nickname:)`** — primitiva pulita:
1. Trova il primo NN il cui `"SM+ Slot NN"` non è già in `model.styles`
   (così supporta file legacy, riempie buchi se l'utente ha cancellato a
   mano slot, ecc. — niente counter persistito da mantenere in sync)
2. `model.styles.add_style(slot_path, false)` — activate=false per non
   toccare lo `selected_style` se c'è uno style dirty pending
3. Recupera il `Sketchup::Style` per nome (post-add) e lo ritorna
4. Se nickname passato, `set_nickname(style.name, nick)`

Lo stile risultante ha le rendering options del **template** (quello
esportato a mano nella fase generator: "Architectural Design Style").
Utile solo come primitiva interna: l'utente raramente vuole "uno stile
generico".

**`allocate_new_slot_from_viewport(nickname:)`** — quello che usa il
picker "+ New style…" e quello che userà il futuro branch "Save as new"
del dirty-style dialog. Cattura le rendering options correnti del
viewport (dirty edit inclusi) dentro lo slot. Flusso:

1. Snapshot di `model.rendering_options.each_pair` PRIMA di toccare nulla
2. `add_style(slot_path, false)`
3. `styles.selected_style = new_slot` — viewport ora mostra le RO
   template dello slot; eventuali dirty edit sullo stile precedente
   vengono droppati silenziosamente (è OK: li abbiamo nello snapshot,
   e lo stile precedente torna pulito al suo state salvato — equivalente
   al "Don't save" nativo)
4. Riapplica snapshot sulle `ro[k] = v` (rescue su chiavi read-only)
5. `styles.update_selected_style` — committa lo snapshot dentro lo slot
6. Set nickname

Tutto in 1 `start_operation` = 1 Ctrl+Z (l'assign_style alla scena di
contesto fa una seconda operazione, quindi totale 2 Ctrl+Z per la
sequenza completa "+ New style + assign").

Pool esaurito → `UI.messagebox` con istruzioni per estendere
(rigenerare con NUM_SLOTS > 25 in `tools/generate-slot-styles.rb` e
committare i nuovi `slot_NN.style`).

### 2. Nickname per-modello (`Core::Styles.{get,set,clear}_nickname`)

Mappa `native_style_name → friendly_name` salvata come attribute dict
del modello, key = `'SMP_style_nicks'`. Travels with the `.skp`.

- **Plugin-only**: il native Styles browser SU mostra sempre il nome
  reale ("SM+ Slot 03"). Solo il plugin sostituisce con il nickname
  ovunque (letter badge tooltip, picker dropdown, scene letter mapping).
- Funziona su **qualunque stile**, non solo sugli slot del pool: l'utente
  può nickname-are anche stili pre-esistenti (es. "Default Style" →
  "Vista normale") in file legacy senza toccare il nome nativo.
- `set_nickname(name, '')` salva stringa vuota = clear logico
  (`set_attribute(..., nil)` non garantisce delete della entry, usare ''
  è più semplice e `get_nickname` ritorna nil per "" comunque).

Helper `Core::Styles.display_name(style_name)` = nickname o nome nativo.

### Integrazione UI (Fase 1A)

- `SceneModel.styles_map` ora ritorna `[{ name, display_name, nick,
  letter }, ...]` — ordinato per `display_name.downcase` (la lettera
  riflette ciò che l'utente vede, non il nome nativo).
- Picker stili (right-click su letter badge): voce "+ New style…" in
  cima, sopra l'elenco. Click → `SMBridge.newStyle(sceneId)` →
  `sm_style_new` callback in `dialog.rb`.
- `sm_style_new`: prompt `UI.inputbox` per nickname (skippabile = stringa
  vuota), poi `allocate_new_slot_from_viewport(nickname: ...)` (il nuovo
  stile cattura ciò che il viewport sta mostrando!), poi `assign_style`
  alla scena di contesto se `scene_id` presente. 2 Ctrl+Z totali
  (allocate-from-viewport + assign).
- Tooltip letter badge per row: "Style: <nickname> (native: <native>)"
  se nickname presente, altrimenti solo "Style: <native>".

### Nickname edit nel Mini Style Manager (Fase 1B)

Header del dialog ora ha un input "Nickname:" editabile (commit su
Enter/blur, Esc ripristina). Sotto, riga piccola "Native: <nome>".
Stringa vuota = clear del nickname (mostra solo il nome nativo nel
plugin).

Callback `sm_style_set_nickname { nickname: str }`:
- `Core::Styles.set_nickname(@style_name, str)`
- `push_state` (refresha l'header del style dialog)
- `Dialog.push_state` (refresha lettere/picker/tooltip nel main dialog,
  che dipendono dal display_name calcolato sul nickname)

Pattern setIfNotFocused per il nickname input: nel `setState` del JS, se
l'input è attualmente in focus (utente sta scrivendo) NON sovrascriviamo
il value — evita race con push_state che arriva durante l'edit.

### "Save as new" nel dirty-style dialog (Fase 1C)

`update_from_view` e `add_from_view` ora gestiscono il branch NO del
dialog YES/NO/CANCEL con `Core::Styles.allocate_new_slot_from_viewport`:

- `UI.inputbox` chiede il nickname (skippabile = stringa vuota)
- `allocate_new_slot_from_viewport(nickname:)` cattura le RO correnti
  nel nuovo slot
- **update_from_view**: chiama `assign_style(scene, new_style.name)`
  per riassegnare la scena al nuovo stile, poi maschera fuori dal
  mask i bit STYLE+RO (li ha già gestiti assign_style) e continua
  con `page.update(mask)` per gli altri flag (camera, layers, ecc.)
- **add_from_view**: allocate_new_slot_from_viewport ha già fatto
  `selected_style = new_style`, quindi il successivo `pages.add` crea
  una page legata al nuovo stile pulito automaticamente

Lo stile originale (dirty) torna allo state salvato silenziosamente:
gli edit dirty erano in `model.rendering_options` (la "in-memory dirty
copy" di SU), che viene riscritta quando si fa `selected_style = X`.
Quindi cambia stile = perdi dirty edits sul precedente — comportamento
voluto qui (gli edit sono stati "spostati" sul nuovo slot via snapshot
+ restore + update_selected_style).

### Validazione unicità nickname (Fase 1D)

`Core::Styles.set_nickname` rifiuta il write se il nickname (o il nome
nativo) è già usato come display_name da un altro stile. Validazione
case-sensitive, trim'ata, esclude lo stile target tramite parametro
`except_native:`. Return value bool — true = scritto, false = conflict.

Helper UI `Core::Styles.prompt_nickname_loop(title:, label:)`:
re-prompt loop su `UI.inputbox` con messagebox + retry su conflict.
Ritorna stringa nickname o `:aborted`. Usato da:
- `sm_style_new` (picker "+ New style…") in `ui/dialog.rb`
- Branch NO ("Save as new") in `update_from_view` e `add_from_view` in
  `core/scene_model.rb`

Per il Mini Style Manager (`sm_style_set_nickname`): no loop perché
l'input è già "live" — su rifiuto mostriamo messagebox + push_state,
JS rispetta `setIfNotFocused` quindi l'input torna al valore
precedente automaticamente.

### Purge stili non usati (Fase 1E)

Limite SU 2019: nessuna API per cancellare uno stile specifico. Solo
`styles.purge_unused` (model-wide).

Bottone "Purge unused styles…" aggiunto a Settings dialog, sezione
"Style pool". Flusso:
1. `Core::Styles.unused_styles` enumera stili non referenziati da
   alcuna scena (compresi non-SM+: c'è un disclaimer nel testo della
   sezione)
2. Callback `sm_settings_purge_unused_styles` mostra messagebox con
   la lista completa (display_name + native se diverso) + warning
   "not undoable"
3. Conferma → `Core::Styles.purge_unused_styles` chiama
   `styles.purge_unused` + `remove_nickname_attr` per ognuno → ritorna
   l'array dei nomi rimossi
4. Messagebox finale di conferma + `Dialog.push_state` per refresh

`remove_nickname_attr(name)` usa `dict.delete_key(name)` invece di
`set_nickname(name, '')` per cancellare proprio la entry dal dizionario
modello (vs lasciare stringhe vuote che si accumulano).

### Limiti noti / TODO ancora aperti

Nessuno strettamente bloccante. Possibili miglioramenti futuri:
- **Line scale multiplier su thumbnails**: ineffective in SU 2019 a
  300×150 (documentato come limite presunto in sezione "Line scale
  multiplier"). Da indagare se diventa fastidioso.
- ~~**WM_COMMAND Win32 per Match Photo**~~: **risolto 2026-07-31**, e
  senza Win32 — bastava `send_action`. Vedi sezione "Match Photo".
- ~~**`Sketchup::Style#name=` e `#description=`**~~: **chiuso 2026-08-01.**
  Entrambe le incognite verificate (persistenza su disco ✅, unicità: SU non
  valida in sessione ma **rinomina in silenzio al salvataggio** ⚠️), pool e
  nickname rimossi. Vedi "Stili nativi: creazione + rinomina".

## Performance su modelli con AttributeObserver di plugin terzi (2026-05)

Su alcuni file dell'utente certi plugin terzi (Layers Manager, plugin BIM,
ecc.) registrano un AttributeObserver che reagisce a ogni
`model.set_attribute`/`page.set_attribute`. Quel callback gira `O(modello)`
e in pratica costa **~5 secondi per ogni write singolo**. Non possiamo
fixare l'altro plugin, ma dobbiamo evitare di scatenargli writes inutili.

Regole emerse, da rispettare in ogni feature futura:

### 1. Il polling NON deve mai scrivere

`Dialog#poll_active_scene` gira ogni 250ms. Anche una sola
`set_attribute` lì = blocco massivo. Implementazione corrente:
- Reorder-detect via `p.object_id` (stabile in sessione, zero side-effect).
- Lettura uid corrente via `Core::SceneModel.page_id(page)`: read-only,
  usa la cache `@transient_uids` in RAM se l'uid non è ancora persistito.
  **Non usare `page.get_attribute` diretto**: funzionerebbe solo per uid
  già persistiti, lasciando il marker giallo immobile su scene "vergini".

### 2. UID di pagine: cache transient in RAM + persist lazy

`SceneModel.page_id(page)`:
1. Legge l'attribute persistente. Se presente → return.
2. Altrimenti consulta `@transient_uids[[m.object_id, page.object_id]]`.
3. Se assente in cache → genera e cachea. **Nessuna scrittura su disco**.

Il transient è stabile per la sessione SU corrente. Quando l'uid deve
sopravvivere a chiusura/riapertura del file, viene persistito
esplicitamente via `SceneModel.persist_uids_for_ids(ids)` che fa una
sola `start_operation(disable_ui=true, transparent=true)` batch.

Call site che persistono (esegue persistuids automaticamente):
- `SceneModel.write_order_raw(ids)` — prima di scrivere logical_order.
- `Folders.write_raw(list)` — prima di scrivere folders+scene_ids.

Side-effect UX: la prima volta che l'utente crea una folder o riordina
scene su un file "vergine", c'è un freeze (~5s su modelli pesanti) per
il batch persist. Successivi reorder/folder edit: zero freeze.

Per file che già avevano uid persistiti dalla precedente versione del
plugin: backward compat OK, `ensure_all_uids` non scrive nulla.

NON chiamare `page_id` in loop senza pre-`ensure_all_uids` se il loop
sta solo leggendo: meglio popolare la cache transient in batch (ora è
zero-cost) e poi leggere.

### 3. Settings: RAM-only durante editing, flush on close

`Core::Settings` mantiene `@runtime[model.object_id][group][key] = value`.
- `Settings.set(group, hash)` aggiorna SOLO la RAM. Niente disk write.
- `Settings.get(group)` merge: runtime override > attribute_dictionary >
  DEFAULTS. Una sola chiamata `attribute_dictionary(..., false)` per group,
  niente get_attribute per ogni leaf.
- `Settings.flush!(model)` consolidate-write in 1 `start_operation` batch.
  Chiamato in:
  - `SettingsDialog.set_on_closed` (chiusura dialog Settings).
  - `Exporter.export` all'inizio (garantisce SKP coerente prima di esportare).

UX: l'editing dei settings ha **lag 0** anche su file con observer terzo
a 5s/write. Un solo freeze al close del Settings dialog. Tutti i lettori
(Export, Properties, ecc.) vedono i valori RAM aggiornati via `Settings.get`
senza bisogno di flush intermedi.

Lato JS (`ui/html/js/settings.js`): tutti gli input testuali/numerici
salvano su evento `change` (blur/Enter), NON `input`. Così se l'utente
digitava `"3000"` non scattavano 4 save intermedi, ma uno solo al tab-out.
Checkbox/select restano su `change` come prima (eventi discreti).

### 4. Per qualsiasi `model.set_attribute` non-trivial: start_operation

Pattern obbligatorio per write fuori dal critical path utente
(es. background, batch, lazy-persist):

```ruby
model.start_operation('SM+ <descrizione>', true, false, true)
# disable_ui=true → SU non rinfresca inspector tra write
# next_transparent=false
# transparent=true → niente entry nell'undo stack
begin
  # ... writes ...
  model.commit_operation
rescue => e
  model.abort_operation
  raise
end
```

Anche se il singolo write è inevitabilmente lento per l'observer terzo,
`disable_ui=true` evita i refresh sincroni di SU sull'undo stack e gli
inspector. `transparent=true` evita di sporcare l'undo dell'utente con
operazioni del plugin che non devono essere undoable (es. assegnazione
uid lazy, save settings).

## Composite export ottimizzato (2026-05)

`Core::Exporter` non usa più `apply_overlays + append_titleblock` (due
load/save separati = doppia ricompressione JPG). Adesso `composite_to_file`
fa tutto in un singolo load → set_data → save_file. Helpers chiave:

- **`imagerep_to_bgra(img)`**: estrae i pixel come buffer BGRA top-down
  via `ImageRep#data` (1 C-level call) invece di `colors.each` (1 oggetto
  `Sketchup::Color` per pixel). Fast path per 32bpp / no padding (PNG da
  SU). Su 24bpp fa byte-copy row-by-row senza allocazioni Color. Fallback
  finale via `colors.each` come safety net.
- **Logo pre-rasterizzato 1 volta per export**: prima del loop scene, il
  logo viene ricampionato a `tw × th` finali in BGRA, e il blend per-scena
  è solo index-math sul buffer. Prima `color_at_uv` veniva chiamato per
  pixel × ogni scena.
- **`blend_stamp!`**: fast-path per pixel completamente opachi (la=255,
  opacity=1.0) → 3 byte copy senza math floating point.
- **Singolo load/save per logo+label+titleblock**: il buffer base è
  un concat di `imagerep_to_bgra(base) + tb_bgra` (top-down). Gli
  overlay vengono blendati clippati nella zona base (`bh`), poi un solo
  `set_data + save_file` finale. Niente più doppia ricompressione JPG.

Misure indicative su modelli reali: 3-8x più veloce in funzione delle
feature attive (più sono attive più si guadagna dal merge).

## Cornice export + margine bianco anti-stampa (2026-07)

Due feature accoppiate in `Core::Exporter`, entrambe sul canvas **finale**
(disegno + eventuale cartiglio):

- **Cornice (frame)**: rettangolo nero sui 4 lati del canvas finale, come
  prosecuzione del bordo del cartiglio. Costanti `FRAME_ENABLED = true` /
  `FRAME_THICKNESS = 2` (px, = borderPen del titleblock) in cima al modulo —
  hardcoded per scelta utente, editabili al volo. Disegnata da `draw_frame!`
  (scrive byte neri opachi sul buffer BGRA, quindi visibile anche su export
  a sfondo trasparente). Il lato inferiore/angoli in basso **coincidono**
  con il bordo già disegnato dal cartiglio (stesso spessore/posizione) → si
  sovrappongono senza artefatti; drawing di un rettangolo pieno è quindi
  idempotente lì.
- **Margine bianco esterno** (`titleblock.white_margin_px`, default 2):
  `pad_white` espande il canvas di N px per lato con **bianco opaco**
  (`"\xFF".b * ...` = BGRA B=G=R=A=255) DOPO aver disegnato la cornice, così
  la cornice non è più sul bordo estremo e la stampa taglia il bianco invece
  della cornice (il problema era: in stampa il bordo destro veniva "mangiato").

Trappole / note di design:
- **`composite_to_file` ora gira SEMPRE**: la condizione di composite è
  `FRAME_ENABLED || white_margin > 0 || overlays || tb`. Con `FRAME_ENABLED`
  true, ogni export fa un load/set_data/save_file anche senza logo/label/
  cartiglio. È il costo di una cornice sempre-on (accettato). Se un domani si
  spegne la cornice, la condizione tiene comunque conto del margine e degli
  overlay.
- **Il margine vive nel gruppo settings `titleblock`** ma è applicato
  **sempre** (anche a cartiglio disabilitato), perché la cornice è
  indipendente dal cartiglio. UI: campo "White frame margin (px)" nella
  sezione Title block dei Settings.
- Ordine in `composite_to_file`: build buf (base + tb append) → blend overlays
  (clippati a `bh`) → `draw_frame!` sul canvas `bw × final_h` → `pad_white` →
  `set_data`. Il frame va disegnato PRIMA del pad, sennò finirebbe sotto il
  bianco.
- Rimosso il bottone "Rename scenes now" dai Settings (naming): era ridondante
  (l'utente non lo usa). `#apply-status` e `setStatus` restano (li usa ancora
  il "Saved" del naming auto-save); `SMS.setApplyResult` / `sm_naming_apply`
  sono ora dead-code innocuo.

## Stampa in scala — Fase 1 implementata (2026-08-04)

**Stato: motore scritto (`core/print_scale.rb`) e misurato dal vivo su
19.3.253** (tabella in fondo alla sezione). Manca solo la prova finale col
metro su un foglio stampato davvero. Il resto della sezione è il riferimento
per le fasi successive.

### Vincolo di prodotto (richiesta esplicita dell'utente)

Deve restare una funzione **completamente separata** dall'export a serie:
finestra propria, impostazioni proprie, e agisce **solo sulle scene
selezionate**. Nessuna fusione con `ExportDialog`/`Exporter.export`. In comune
solo gli helper di basso livello (`imagerep_to_bgra`, `blend_stamp!`,
`draw_frame!`, `pad_white`, `TitleBlock.render_batch`), che sono già
`module_function` e quindi riusabili senza refactor.

⚠️ **Secondo vincolo, ribadito il 2026-08-05**: una scena **senza scala** (senza
l'icona in lista) deve comportarsi **esattamente come prima che la stampa in
scala esistesse**. Non "quasi": la funzione non deve avere alcun punto di
contatto con quelle scene se non l'icona che non viene disegnata. È la regola
che ha portato a riscrivere la rimozione delle bande (sotto) — la prima
versione del fix proteggeva le Match Photo perché hanno una forma
riconoscibile, non perché il plugin avesse smesso di intromettersi. Ogni
aggiunta futura alla stampa in scala va misurata contro questo vincolo: se
tocca il viewport o la pagina, deve essere gated su
`PrintScale.scene_config?`.

Output scelto: **file immagine alla misura fisica esatta** (DPI scritti nel
file, così stampa giusto ovunque). PDF e stampa diretta su stampante sono
rimandati — la stampa diretta è dove la scala si perde in silenzio (basta un
"adatta alla pagina" nel driver).

### Il principio

In proiezione parallela `camera.height` è **esattamente** l'estensione
verticale inquadrata (in pollici). Quindi:

1. foglio (es. A3 orizzontale) − margini = spazio disponibile, dentro il quale
   si iscrive l'area di stampa **con le proporzioni dell'export** (vedi
   "l'area di disegno ha la forma dell'export"): area di disegno 400 × 200 mm;
2. scala 1:50 → l'area deve coprire 20000 × 10000 mm di modello;
3. si impone `camera.height` = 10000 mm;
4. si esporta a DPI scelti: 400 mm @300 DPI = 4724 px, 200 mm = 2362 px.

1 mm su carta = 50 mm nel modello **per costruzione**. Il verso inverso
("questa inquadratura che scala è?") arrotonda alla scala normalizzata più
vicina.

### Fatti misurati in Fase 0 (19.3.253, dettagli e numeri in `docs/SU2019-LESSONS.md`)

| Domanda | Esito |
|---|---|
| `write_image` con aspect ≠ viewport: conserva altezza o larghezza? | **Altezza**, sempre. Pixel quadrati |
| La scala è esatta? | ✅ scarto 1 px **costante** al raddoppio di risoluzione = overdraw del bordo, non deriva |
| Serve toccare `camera.aspect_ratio`? | ❌ no → **zero rischio** di inquinare l'euristica `matchphoto?` |
| Tetto di `write_image` | Nessun clamp fino a 14043×9933 (A0@300DPI), 6.8s su scena vuota |
| Vero collo di bottiglia | La memoria del composite (A0@300 = ~560 MB di buffer BGRA), **non misurata su modello reale** |

### ⚠️ Lo spessore delle linee ribalta l'intuizione sui DPI

Gli spigoli ordinari sono **sempre 1 px** (non esiste una loro larghezza — vedi
sezione "Line scale multiplier"). Quindi **sono i DPI a decidere la linea più
sottile sulla carta**, e alzarli *peggiora* il tratto:

| DPI | linea ordinaria su carta |
|---|---|
| 150 | 0,17 mm (≈ rapidograph 0.18) |
| 200 | 0,13 mm |
| 300 | 0,085 mm — grigina |
| 600 | 0,04 mm — sparisce |

Conseguenze di progetto: la finestra deve mostrare **lo spessore in mm
risultante** accanto alla scelta DPI; la gerarchia del disegno va costruita sui
**profili** (`SilhouetteWidth`, che uno spessore ce l'ha), non sugli spigoli;
gli spessori si esprimono in mm e si convertono in px dai DPI.

### Altri limiti intrinseci da comunicare nella UI

- **Solo scene in proiezione parallela.** In prospettiva (two-point inclusa) la
  scala non esiste — la stampa nativa SU infatti forza "fit to page". Le scene
  prospettiche nella selezione vanno elencate e saltate, non "aggiustate".
- La scala è esatta per ciò che giace su un piano **parallelo allo schermo**:
  piante e prospetti sì, assonometrie solo nel piano frontale. Identico al
  nativo.
- **Testi e quote a dimensione-schermo escono microscopici**, perché SU li
  misura in pixel e qui si lavora a migliaia di pixel. Vanno messi in
  dimensione-modello. Si nota solo a stampa fatta → serve un avviso.

### Fasi previste

| Fase | Contenuto |
|---|---|
| 0 ✅ | Misure preliminari (sopra) |
| 1 ✅ | Motore: scala↔inquadratura↔pixel, A4→A0, margini, DPI con mm mostrati, spessori profili in mm. Singola scena, file a misura esatta. Verifica: A3 1:50, col metro sul foglio 20 cm = 10 m nel modello |
| 2a ✅ | La scala diventa **proprietà della scena**: memoria sulla pagina, riapplicazione all'attivazione, icona in lista, inquadratura del foglio nel viewport |
| 2b-1 ✅ | Sezione **Print to scale** nella scheda della scena (Properties), coi numeri live |
| 2b-2 | Finestra propria "Print to scale" (l'utente le vuole **entrambe**) |
| 3a ✅ | Cartiglio dentro la fascia della tavola in scala, con il box **SCALA / STAMPA** |
| 3b | Scaletta grafica da 200 mm che fa anche da righello di taratura + taratura stampante in percentuale (globale per macchina, applicata via il DPI scritto nel file) |
| 4 ✅ | **Un percorso solo**: l'export a serie produce la tavola in scala per ogni scena che ha una scala |
| 5 | Eventuali: PDF, stampa diretta, render a mattonelle per A1/A0 (possibile **solo** grazie alla proiezione parallela: spostando la vista di quantità esatte i pezzi combaciano al pixel) |

### Fase 1 — `Core::PrintScale`: le decisioni non ovvie

Motore in `core/print_scale.rb`, settings nel gruppo `print_scale`, accesso
via **Plugins → Print to scale...** (`UI::Command` con `menu_text`, così è
assegnabile a scorciatoia). L'harness a `UI.inputbox` in `run_interactive` è
**temporaneo**: la finestra vera è Fase 2 e leggerà lo stesso gruppo settings.

**L'altezza camera si ricava dai PIXEL arrotondati, non dai mm nominali.**
`camera.height = px_h / DPI × denominatore` (pollici). Partendo dai mm
nominali, l'arrotondamento a pixel del render sposterebbe la scala di ~0,01%:
poco, ma è una discrepanza gratuita e non misurabile dall'utente. Così invece
la scala è esatta **per l'immagine che esce davvero**. Verificato per costruzione
nei test: 20 cm sul foglio = 10.000,0000 mm nel modello a 1:50.

⚠️ **I DPI vanno scritti DENTRO il file, e né `write_image` né
`ImageRep#save_file` lo fanno.** Senza, ogni programma di stampa inventa la
propria risoluzione (di solito 96 DPI) e la scala salta silenziosamente —
l'immagine è giusta, la stampa no. `stamp_dpi!` scrive il chunk **pHYs** nel
PNG (inserito dopo IHDR, sostituendo un eventuale pHYs preesistente invece di
duplicarlo) e i campi densità dell'header **JFIF** nel JPG. Il CRC32 del chunk
PNG è calcolato con una tabella in Ruby puro (13 byte per chiamata): **non
dipendere da `Zlib`**, che non è verificato presente in SU 2019.

Altri punti che sembrano dettagli e non lo sono:

- **Gli spessori si scrivono DOPO `pages.selected_page = page`**, stessa
  trappola dell'`Exporter`: se la scena ha `PAGE_USE_RENDERING_OPTIONS`,
  attivarla ripristina i valori salvati e cancella quanto scritto prima.
  Si scrivono sia `SilhouetteWidth` sia `ProfileWidth` (regola di progetto),
  più `DrawSilhouettes = true` — senza profili accesi la loro larghezza non
  si vede. Tutto ripristinato nell'`ensure`, insieme all'altezza camera.
- **Ripristino della vista**: si rimette `camera.height` al valore precedente
  e si ri-attiva la scena solo se era diversa. Ri-attivare quella già attiva
  costerebbe un giro di varianti colore per niente.
- **Render su PNG temporaneo, poi composite sul path finale.** Su JPG evita la
  doppia ricompressione (renderizzare in JPG e ricomprimerlo dopo il composite).
- **`sheet_mode`**: `full_sheet` produce il foglio intero con i margini bianchi
  (si stampa "dimensione reale" e i margini tornano), `drawing_only` solo
  l'area di stampa. La cornice è disegnata attorno all'**area di stampa**
  (disegno + fascia cartiglio), non attorno al foglio: è il bordo tavola, e in
  Fase 3 il cartiglio ci si appoggia dentro.
- **Guardia prospettiva**: si legge `view.camera.perspective?` **dopo** aver
  attivato la scena (la camera della pagina potrebbe non essere quella
  ripristinata se `use_camera?` è false), e si esce con un messaggio che dice
  cosa fare, non con un errore.
- **A0@300 DPI = ~1043 MB di picco** (foglio + render vivi insieme): sopra
  `PEAK_MB_WARN`, quindi l'utente vede un avviso prima di lanciare. Il numero
  esce da `compute` — Fase 2 lo mostrerà live invece che in un messagebox.
- `parse_num` accetta la **virgola decimale** ("0,35") e la forma "1:50":
  l'utente scrive in italiano e le scale si dicono così.

**Collaudo senza SketchUp**: `compute`, `parse_num`, il CRC32, l'iniezione dei
DPI e `draw_rect_frame!` non toccano l'API SU, quindi il file si carica in un
Ruby normale (`C:\Ruby33-x64`) e si testa da riga di comando — stesso spirito
del trucco per il JS del Properties dialog. Il CRC in Ruby puro è stato
validato contro `Zlib.crc32`, e il PNG prodotto ri-parsato chunk per chunk.

### Fase 1 — misure sul campo (2026-08-04, 19.3.253)

Metodo: quadrato di **10 m** con spigoli nascosti (così si misura il colore,
non il tratto), vista dall'alto in proiezione parallela, render via
`PrintScale.render`, poi estensione in pixel letta sull'immagine prodotta con
`ImageRep` + `Exporter.imagerep_to_bgra`.

| Prova | Atteso | Misurato | Errore |
|---|---|---|---|
| A3 1:50 @200 DPI | 1574,80 px | 1574 | −0,80 px |
| A3 1:100 @200 DPI | 787,40 px | 788 | +0,60 px |
| A3 1:50 @**400** DPI | 3149,61 px | 3149 | −0,61 px |
| A4 portrait 1:200 @150 DPI | 295,28 px | 295 | −0,28 px |

⚠️ **La prova che conta è la terza riga, non le prime.** Raddoppiando la
risoluzione l'errore **non raddoppia** (−0,80 su 1574 px → −0,61 su 3149 px):
resta sotto il pixel in valore assoluto. Se ci fosse una deriva di scala
crescerebbe in proporzione. È lo stesso ragionamento con cui la Fase 0 aveva
scartato l'ipotesi di deriva (399→799 e non 398→797) — **una misura di errore
presa a una sola risoluzione non distingue un arrotondamento da una deriva.**

Corollario già inciampato una volta: **con gli spigoli visibili** la stessa
misura dà +1,72 px invece di −0,28, perché il tratto nero deborda oltre il
colore. Non è un errore di scala, è la larghezza della linea — ma misurando
solo quel caso si concluderebbe a torto che la scala sbaglia.

Verificato nello stesso giro, tutto con esito positivo:

- immagine delle dimensioni esatte previste su tutti i formati provati;
- **spessore profili esatto**: 0,5 mm → 4 px chiesti → **4 px di nero
  misurati**; 1,0 mm → 8 px → 8 px;
- `SilhouetteWidth`/`DrawSilhouettes`/`SectionCutWidth` e altezza camera
  **ripristinate** ai valori di partenza;
- foglio bianco, cornice nera di 2 px sul bordo dell'area di stampa, fascia
  cartiglio riservata e vuota, disegno centrato entro 1 px;
- DPI riletti dal file: 150,01 / 200,0 / 400,0, CRC dei chunk validi;
- guardia prospettiva: rifiuta e **non lascia file** dietro di sé.

Tempi su scena vuota: 2,6 s per A3@200 DPI, 9,7 s per A3@400 DPI.

### Fase 2a — la scala è una proprietà della scena (2026-08-04)

**Riorientamento chiesto dall'utente**, e sostituisce il piano originale
("finestra separata che agisce sulle scene selezionate, senza memoria"): una
pianta a 1:50 è a 1:50 sempre, non è un'impostazione di export. Quindi la
configurazione di stampa vive **sulla pagina** e la vista viene rimessa in
scala a ogni attivazione, esattamente come le varianti colore.

Decisioni dell'utente, prese esplicitamente (2026-08-04):

- **bande grigie attive di default** sulle scene in scala;
- **taratura della stampante globale per macchina**, non per file né per
  scena (è una proprietà della stampante — Fase 3);
- **icona** nella riga, non testo: il numero sta nel tooltip. Vive nello
  **stesso slot del badge variante colore**, e se una scena ha entrambi si
  affiancano (verificato nel DOM). È una **"S" grande a tinta piatta**
  (`img/scale.png`), nello stile pieno-colore del badge variante.

⚠️ **Lo stato "fuori scala" è una SECONDA immagine (`scale_warn.png`), non un
filtro CSS.** Su un glifo a tinta piatta un `sepia/saturate/hue-rotate` dà
risultati imprevedibili e non verificabili senza vederli renderizzati; due PNG
sono esattamente il colore voluto. Si generano con
`tools/`-style script in scratchpad (System.Drawing, font più pesante
disponibile, "S" come `GraphicsPath` scalato per riempire il riquadro — le
metriche del font non bastano). ⚠️ In quello script i parametri del colore si
chiamano `ColR/ColG/ColB`: **PowerShell non distingue maiuscole da minuscole**,
quindi un parametro `$G` collide con `$g` di Graphics e `$B` con `$b` dei
bounds — stessa famiglia della trappola `$w`/`$W` del cartiglio.

### ⚠️ "Le bande non corrispondono alla tavola": quasi sempre è un equivoco

Segnalato dall'utente il 2026-08-04, e **non era un bug**. Le bande grigie
mostrano l'area di disegno della **stampa in scala**; la tavola col cartiglio
che l'utente aveva sotto gli occhi veniva invece dall'**export a serie**, che
della scala non sa niente. Numeri misurati in quel caso:

| Origine | Proporzione |
|---|---|
| Scena in scala 1:1 su A4 orizzontale, margini 0, fascia 0 | 297×210 mm = **1,4143** |
| `view.camera.aspect_ratio` effettivamente impostato | **1,4141** ✓ |
| Export a serie: 3000×1500 px + 160 px di cartiglio | 3000×1660 = **1,807** |

Cioè le bande erano giuste e il confronto era con l'immagine sbagliata. Finché
la Fase 3 non porta il cartiglio dentro la stampa in scala, i due percorsi
producono fogli di forma diversa: **Print to scale** dà il foglio giusto con la
fascia vuota, **Export** dà il cartiglio ma con proporzioni fissate da
`export.width/height`. Prima di cercare un bug nelle bande, confrontare
`draw_w_mm/draw_h_mm` della scena con l'aspect del viewport: se coincidono, il
problema è quale immagine si sta guardando.

Punti non ovvi dell'implementazione:

- **Si salva la cfg INTERA, non solo il denominatore.** "1:200" da solo non
  vuol dire niente: la scala dipende dal foglio. E i DPI ci vanno pure,
  perché l'altezza camera si ricava dai pixel arrotondati. Un solo campo
  JSON su un page attribute (`SceneManagerPlus/print_scale`) invece di undici
  attributi: sui modelli con AttributeObserver di plugin terzi ogni write
  costa ~5s.
- **Impostare una scala forza `use_camera = true`**: una scena che non salva
  la propria inquadratura non può avere una scala.
- **`apply_to_view` tocca solo lo zoom** (`camera.height`): la panoramica
  fatta a mano dall'utente resta dov'è.
- **Il badge dice la verità sulla camera SALVATA**, non sul viewport: `ok`
  significa "riattivando questa scena sarà già in scala". Vira all'ambra
  quando non lo è, e il click rimette la scala **e la salva** nella scena.
- **Guardia in `update_from_view`**: se la pagina ha una scala e il bit
  CAMERA è nel mask, prima si rimette la scala e poi si salva — così una
  scena marcata 1:50 non può salvarsi uno zoom che 1:50 non è. E le bande
  vengono tolte **prima** di `page.update` (vedi sotto).
- ⚠️ **La trappola delle bande**, e la difesa: dettagli e misure in
  `docs/SU2019-LESSONS.md`, sezione "`camera.aspect_ratio` sul VIEWPORT è
  transitorio". In breve: il pulsante **Update del pannello Scene nativo**
  non passa dal plugin e salverebbe le bande nella pagina, facendola
  scambiare per una Match Photo. Per questo `SceneModel.matchphoto?` esclude
  a monte le pagine che hanno una configurazione di stampa in scala.
  Verificato che dopo un Update nativo simulato la scena resta non-MP.
- ⚠️ **Le bande si tolgono SOLO se le ha messe il plugin** (regola introdotta
  2026-08-05 dopo il bug della foto Match Photo sparita — storia completa in
  `docs/RESOLVED-BUGS.md`). `apply_bands` memorizza il ratio in `@bands_ratio`,
  `clear_bands` azzera solo se l'aspect corrente è ancora quello. Motivo: una
  scena **Match Photo ha un aspect proprio ed è quello che tiene visibile la
  foto** — azzerarlo la fa sparire, perché SU legge la scrittura come "camera
  mossa". `force_clear_bands` è la variante che azzera comunque, e va usata
  **solo** dove un aspect impostato romperebbe l'operazione in corso
  (`write_image`, `page.update` col bit CAMERA) e il chiamante ripristina
  subito dopo. Regola generale: `view.camera.aspect_ratio` è stato condiviso,
  non una proprietà del proprio codice.
- `render` **toglie le bande prima di `write_image`** e le rimette dopo:
  con un aspect impostato SU potrebbe aggiungere lettering all'immagine.

Collaudo (10 verifiche live su 19.3.253, tutte positive): cfg salvata e
riletta, badge ambra→verde, `camera.height` esatta a 496.0000 in, bande col
rapporto giusto, camera salvata pulita, Update nativo simulato che **non**
trasforma la scena in MP, via-e-ritorno che rimette la scala, zoom sballato
corretto dall'Update del plugin, i due payload allineati, clear pulito.

### Fase 3a — il cartiglio dentro la tavola in scala (2026-08-04)

`PrintScale.render_titleblock` riusa **lo stesso** `TitleBlock.render_batch`
dell'export a serie. La differenza che conta: larghezza e altezza vengono dal
**foglio** (`print_w_px` × `band_px`), non da `export.width/height` — è questo
che rende la tavola coerente con l'inquadratura mostrata nel viewport, e che
chiude l'equivoco descritto nella sezione precedente.

**La cella `SCALA` (versione definitiva, 2026-08-06).** Due righe —
`SCALA: 1:100` e sotto `se in A3 orizz. al 100%` — e **non un box in più a sé
stante**: vive nella **metà inferiore del box 1 (fase di progetto)**, cioè
sotto `PROGETTO: Preliminare`. Quella metà normalmente non esiste come cella —
è la prosecuzione della riga OGGETTO, che è unificata su box 0 + box 1. Quindi:

- con la scala: il divisore verticale fra box 0 e box 1 va a **tutta altezza**,
  OGGETTO si restringe al solo box 0, e sotto PROGETTO compare la cella SCALA;
- senza scala: divisore **parziale** (solo metà superiore) e OGGETTO che
  prosegue sotto il box fase — cioè **esattamente il cartiglio di sempre**.
  Verificato rigenerando le due varianti e confrontandole.

Il valore viaggia in `scala_value` (`PrintScale.format_scale`) e la condizione
in `scala_cond` (`PrintScale.scala_cond_for`). ⚠️ È il terzo assetto di questi
campi: prima `scala_value` + `stampa_value` su due righe etichettate, poi un
unico `scala_line` a frase, ora di nuovo due campi ma su due righe **senza**
seconda etichetta. Se trovi in giro `scala_line`, è vecchio.

⚠️ **La larghezza del box 1 la decide SOLO la riga superiore (`PROGETTO:`); è
la scala ad adattarsi al box, mai il contrario** (`Fit-Scala` nello script PS:
due righe, e shrink dei font solo se nemmeno così entrano). Il motivo è che il
box 0 (CLIENTE/OGGETTO) è il **remainder**: ogni pixel dato al box 1 lo perde
il nome scena, che con la scala non può nemmeno più sconfinare sotto il box
fase. Nella prima versione la frase lunga su una riga gonfiava il box 1 di
~+80% e il nome scena usciva illeggibile — è il difetto segnalato il
2026-08-06. Per la stessa ragione la condizione è **abbreviata**
(`orizz.`/`vert.`, non `orizzontale`/`verticale`).

⚠️ **Gli indici di `$widths` nello script PowerShell sono cambiati DUE volte.**
Adesso sono `0 cliente, 1 fase(+scala), 2 tavola, 3 progetto, 4 dati, 5 logo`
— cioè sono tornati a 6 voci come prima della Fase 3a, perché la colonna SCALA
non esiste più. Chi tocca quel layout guardi gli indici veri nel file, non
questa riga di un file che invecchia.

**`Naming.prefix_for(settings, skp_title)`** estratto da `Naming.format`: è la
regola del prefisso (che il cartiglio riusa come CLIENTE) in un posto solo.
`Core::Exporter` ne ha ancora una copia inline più vecchia — se si tocca la
regola vanno allineate. Era già uscito un bug da questa duplicazione.

**Collaudo senza SketchUp**: lo script del cartiglio non usa l'API SU, quindi
`TitleBlock.render_batch` si chiama da un Ruby normale (`C:\Ruby33-x64`) e si
guarda il PNG che esce. È il modo più veloce per verificare un cambio di
layout. Le quattro varianti che contano: **con e senza** `scala_value`, per
**nome scena corto e lungo** (il lungo è l'unico che mostra se il box 0 è
abbastanza largo). Utile anche un giro a foglio piccolo (A4 verticale @150 DPI
≈ 1240 px di larghezza), dove i font si rimpiccioliscono tutti insieme.

✅ Il blit del cartiglio nella fascia (`compose_sheet`) è stato **verificato dal
vivo il 2026-08-05**.

### RISOLTO (2026-08-05): un percorso solo — l'export produce le tavole in scala

**Cosa è verificato e regge** (non rimetterlo in discussione senza motivo):

- la scala è esatta — misurata a tre risoluzioni diverse, errore sotto il
  pixel che **non cresce** raddoppiando i DPI;
- spessore profili esatto (0,5 mm → 4 px chiesti → 4 px misurati);
- DPI scritti nel file e riletti corretti (150 / 200 / 400);
- la scala come proprietà della scena: salvata, riapplicata all'attivazione,
  badge, guardia sull'Update, esclusione Match Photo — 10 verifiche live;
- il cartiglio col box SCALA/STAMPA, provato fuori da SketchUp su 4 varianti;
- ✅ **`compose_sheet` (il blit BGRA del cartiglio nella fascia) verificato dal
  vivo il 2026-08-05** — era l'unico pezzo di Fase 3a mai eseguito in SketchUp.

**La decisione presa (2026-08-05), con le parole dell'utente**: *"il viewport
forza lo zoom in modo che le tavole in scala possano essere stampate solo a un
certo livello di zoom; quelle tavole, compreso il cartiglio, se stampate in A3
o A4 restituiranno i disegni alla scala selezionata. Che siano o meno in una
serie con anche tavole non in scala poco importa."*

Cioè: **un percorso solo, e serie miste vanno benissimo.** Nessuna separazione
fra i due comandi, nessun blocco incrociato — le due alternative che erano
state proposte sono state scartate entrambe.

#### Come è implementato (Fase 4, `Core::Exporter`)

`targets_meta` porta un quinto campo, la cfg di stampa della scena
(`PrintScale.scene_config`). Nel ciclo, se c'è, la scena prende il ramo
`PrintScale.render(page, ps_cfg, fpath)` e salta del tutto write_image +
composite. Punti non ovvi:

- **la scena è già attiva** quando `render` parte (lo fa il ciclo), quindi
  `render` non cambia pagina e non deve ripristinarla: `prev_page == page` e il
  ramo di restore che riattiva la scena non scatta. È la ragione per cui il
  riuso è pulito e non serve una variante di `render` per l'export;
- **le tavole in scala escono dal batch del cartiglio** dell'export: quel batch
  è a `export.width` × `titleblock.height_px`, mentre la tavola vuole la
  larghezza del SUO foglio e la sua fascia in mm, più il box SCALA/STAMPA. Se
  lo rende da sé (`PrintScale.render_titleblock`). Costo: una spawn PowerShell
  per tavola invece di una per lotto — irrilevante accanto ai secondi di render,
  ma se un domani pesa, raggruppare per `(print_w_px, band_px)` **richiede** di
  rendere `scala_value`/`stampa_value` per-item (oggi sono parametri globali
  del batch, quindi scale diverse non possono condividere una spawn);
- **niente logo watermark né filename label** sulle tavole in scala: il
  cartiglio è già l'etichetta del foglio. Se quelle opzioni sono attive, il
  riepilogo dell'export lo dice invece di ignorarle in silenzio;
- **il formato è quello della scena** (di default PNG: a quelle risoluzioni il
  JPG sporca il tratto), non quello della serie. Nella stessa cartella
  convivono estensioni diverse: è voluto;
- **note di pre-volo**: per ogni tavola in scala il riepilogo dice scala,
  foglio e *"print at 100%"*, più l'avviso di memoria sopra `PEAK_MB_WARN`.
  È l'unica cosa che non si vede guardando i file, e va detta;
- ⚠️ nel ramo in scala il `next` salta la coda del ciclo, quindi le due righe
  che avanzano al target successivo sono **duplicate**. C'è un commento su
  entrambe: se si cambia come si avanza, si cambia in due posti.

**Misure sul campo (2026-08-05, 19.3.253)**, serie mista di due scene, quadrato
di 10 m con spigoli nascosti (si misura il colore, non il tratto):

| | |
|---|---|
| Tavola A3 orizz. 1:100 @200 DPI | **3307 × 2339 px** = esattamente il previsto |
| DPI riletti dal file | **199,9996** (il pHYs è in pixel/metro interi) |
| Quadrato da 10 m, misurato **sul bordo sfumato** | **787,0 px** contro 787,40 attesi (**−0,40 px**) |
| Fascia cartiglio | popolata (blit verificato), box SCALA `1:100`, STAMPA `A3 orizz. al 100%` |
| Cornice / margine bianco | nero a x=79, bianco a x=40 ✓ |
| Scena senza scala, nella stessa serie | **3004 × 1664 px**, identica a prima ✓ |

⚠️ **Il conteggio grezzo dei pixel "rossi" dà 786 e sembra un errore di 1,4 px.**
Non lo è: l'antialias sfuma il bordo e una soglia secca scarta i pixel di
transizione. Il valore giusto si ricava dalla **frazione di copertura** del
pixel di bordo (qui G=102 su 204 → 50% → bordo a metà pixel). Stessa famiglia
della trappola già documentata in Fase 1 ("con gli spigoli visibili la misura dà
+1,72 invece di −0,28"): **la scala si misura sul colore, e col sub-pixel.**

#### Il problema che questo chiude

L'utente aveva stampato una tavola e il disegno era uscito al **68,3%**. Non era
un bug del motore: aveva stampato l'**export a serie**, non la stampa in scala.
Ricostruzione, che torna al decimo di millimetro:

| | |
|---|---|
| Scena 1:1 su A4 orizz. → la vista inquadra | 210 mm di modello |
| Export a serie: 3000×1500 px + 160 di cartiglio | 7,1429 px per mm di modello |
| Stampato "adatta alla pagina" su A4 orizz. (stampabile ~287×200) | 0,095667 mm/px |
| Lato da 100 mm → previsto | **68,33 mm** — misurato **68,30** |
| Lato da 140 mm → previsto | **95,67 mm** — misurato **95,35** |

⚠️ **L'immagine dell'export non ha dimensione fisica**, quindi da lì una scala
corretta non è ottenibile in nessun modo, nemmeno stampando al 100%.

**Perché ci era finito, ed era un difetto di prodotto non dell'utente**: la
fascia cartiglio partiva da **0**, quindi la stampa in scala produceva un foglio
*senza* cartiglio; per avere una tavola vera l'unica strada era l'export, che
la scala non ce l'aveva. Cane che si morde la coda — **è esattamente il cerchio
che la Fase 4 chiude**: adesso la tavola col cartiglio E la scala escono dallo
stesso comando.

⚠️ **L'equivoco sulle bande grigie resta possibile finché in giro ci sono
immagini vecchie.** Le bande mostrano il foglio (1,414:1 per un A4); un export
fatto *prima* di questa modifica ha la proporzione di `export.width/height`
(2:1, o 1,807:1 col cartiglio). Prima di cercare un bug nelle bande, guardare
la **data** dell'immagine che si ha sotto gli occhi.

### Scelte assunte, non ancora confermate dall'utente

- La scala **la impone l'utente** e il plugin ri-inquadra; la scala
  normalizzata più vicina è mostrata come suggerimento, non applicata da sola.

### Fase 2b-1 — la sezione "Print to scale" nella scheda della scena (2026-08-05)

L'utente le vuole **entrambe** (sezione nella scheda **e** finestra propria):
la sezione è quella fatta, la finestra resta da fare (Fase 2b-2).

`ui/html/js/props_print_scale.js` è un **file a parte** che si aggancia a
`SMP.setState` avvolgendola, invece di stare dentro `properties.js` (già lungo).
Va incluso DOPO di lui in `properties.html`, altrimenti `window.SMP` non esiste
ancora. Ruby: `print_scale_payload` / `print_scale_numbers` /
`apply_print_scale` / `clear_print_scale` / `print_one_sheet`, callback
`sm_props_ps_preview|apply|clear|print`.

Decisioni non ovvie:

- **I numeri li calcola Ruby, il JS li mostra e basta.** `compute` è matematica
  pura e non scrive niente sul modello, quindi un giro completo a ogni tocco dei
  controlli non costa nulla. Duplicare la matematica del foglio in JS sarebbe
  stato più veloce e sbagliato: in questo progetto una regola duplicata ha già
  prodotto un bug (il prefisso del cartiglio fra `Naming` ed `Exporter`).
- **Il commit NON è live**, unica eccezione nel Properties dialog: una
  `set_attribute` sulla pagina costa ~5s sui modelli con AttributeObserver di
  plugin terzi. Anteprima gratis, scrittura solo con **Apply**, che si accende
  (`.is-dirty`) quando i campi non corrispondono più a quanto salvato.
- **Il confronto "ci sono modifiche?" è numerico, non testuale**: i campi sono
  testo (`"50"`) e la cfg salvata ha numeri (`50.0`). Confrontando stringhe,
  Apply resterebbe acceso per sempre.
- **Togliere la spunta è immediato** (la scena torna a esportare come tutte le
  altre), rimetterla richiede Apply. Asimmetrico di proposito: una è una
  cancellazione a costo zero, l'altra è una scrittura.
- **Apply passa da `reapply_and_store`**: salva la cfg, rimette la vista in
  scala **e** salva l'inquadratura nella scena. Senza l'ultimo passo il badge
  resterebbe ambra e riaprendo la scena non sarebbe già giusta.
- `Core::PrintScale.coerce_field` normalizza i campi prima di scriverli sulla
  pagina (accetta `"1:50"` e la virgola decimale italiana). Serve perché la cfg
  finisce nel `.skp`: mezza stringa e mezza numero sarebbe una trappola per
  qualunque confronto numerico futuro.
- Lo **spessore del tratto più sottile in mm** è mostrato accanto al campo DPI,
  non solo nel riepilogo: è la conseguenza meno intuitiva dei DPI (alzarli
  *assottiglia* la linea, vedi la sezione sopra) e va vista dove si decide.

**Collaudo del JS senza SketchUp** (pattern già usato per il Properties
dialog): `properties.html` si apre in un browser normale, si rimpiazza
`window.sketchup` con un Proxy che registra i payload, si inietta uno state
finto con `SMP.setState({...})` e si simulano i `change`. Così dirty-state,
picker delle scale comuni, disabilitazione e payload di Apply sono stati
verificati **prima** di aprire SketchUp.

⚠️ **Il browser cachea i `.js` anche su `file://`**, e ricaricare la pagina non
basta: si finisce a collaudare la versione precedente credendo di provare la
nuova (successo davvero, con un readout a 8 righe invece di 9). Rimedio: usare
lo **stesso cache-bust del plugin** — rigenerare `properties.cb.html` con le
tre righe di `prepare_index` (gsub che appende `?v=<timestamp>` a `<script
src>` e `<link href>`) e aprire quello. È gitignorato.

### Fase 3b — taratura della stampante (2026-08-05)

Nessuna catena di stampa è esatta. Misura reale dell'utente: una tavola 1:1 su
A4, stampata a "dimensione reale / 100%", doveva dare 150 mm e ha dato
**143,84** → fattore `k = 143,84 / 150 = 0,9589` (−4,11%).

Si misura una volta per stampante e si riusa: `Core::PrintScale` tiene dei
**profili nominati**, globali per computer (`write_default`), non per file —
la taratura è una proprietà della stampante, non del progetto. UI in fondo
alla sezione Print to scale della scheda scena: dropdown dei profili, i due
campi "should be / came out", Save/Delete.

⚠️ **Il fattore si applica all'ALTEZZA CAMERA, non ai DPI scritti nel file.**
È la decisione centrale e non è intercambiabile:

| | foglio prodotto | esito |
|---|---|---|
| fattore sui DPI | dichiara 310 mm invece di 297 | il foglio **esce dall'A4**: o viene tagliato dai margini non stampabili, o il driver rimette "adatta alla pagina" — cioè **ricrea il problema che stiamo correggendo** |
| fattore sull'altezza camera | resta **esattamente** A4 | il disegno dentro è più grande di 1/k, la stampante lo rimpicciolisce di k, la scala atterra esatta |

E c'è una seconda ragione, più forte: la correzione sull'altezza camera
**funziona sia se la stampante onora i DPI sia se adatta alla pagina**, perché
`k` è per definizione il rapporto foglio→carta, qualunque ne sia la causa. È
per questo che la misura converge in un solo giro: stampi, misuri, inserisci,
ristampi.

Conti (verificati dal vivo): A3 1:100 @200 DPI, altezza camera nominale
1012,0000 in → tarata **970,4405 in** = esattamente ×0,958933; il canvas resta
**3307×2339 px**; `Covers` passa da 40,00×25,70 m a 38,36×24,65 m.

Altri punti non ovvi:

- **`Sketchup.write_default` perde le stringhe con le virgolette** (scoperto
  qui, dettagli e tabella in `docs/SU2019-LESSONS.md`): il JSON dei profili
  spariva in silenzio pur ritornando `true`. Ora è codificato con
  `pack('m0')`, e `write_calibration_data` **verifica rileggendo**.
- **Forbice di sicurezza 0,80–1,25** su un fattore in ingresso: fuori di lì è
  quasi certo un errore di battitura (cm al posto di mm), e falsare tutte le
  tavole in silenzio sarebbe peggio che rifiutare. Difensiva anche in lettura.
- **Cambiare taratura invalida l'inquadratura salvata** in tutte le scene in
  scala (il fattore entra nell'altezza camera). `after_calibration_change`
  offre di rimetterle tutte in quadro in un colpo solo, invece di lasciare N
  badge ambra da cliccare uno a uno.
- `scale_from_camera` **divide** per il fattore: deve restituire la scala
  nominale, quella che l'utente scrive e che finisce nel cartiglio.
- Il cartiglio continua a dire "al 100%": è l'istruzione giusta per l'utente,
  la correzione è già dentro il disegno.

### RISOLTO (2026-08-06): la taratura si COMPONE, non si sostituisce

**Sintomo**: "il fattore correttivo non sembra funzionare, eppure stampo
sempre dalla stessa stampante e senza adatta alla pagina".

**Diagnosi fatta sui file, non sui racconti**: le tavole di prova sono tutte
A4 orizzontale @200 DPI a 1:1 con lo stesso quadrato da 15 cm, quindi il
fattore applicato si legge misurando il disegno (nominale a 200 DPI:
1181 px = 15 cm).

| cartella | 15 cm disegnati | fattore che era attivo |
|---|---|---|
| 03–06 | 1232 px | 0,9587 |
| 07–08 | 1167 px | **1,0121** |
| ultima | 1246 px | **0,9480** |

Il fattore **rimbalzava invece di convergere**. Causa: `save_calibration`
salvava il rapporto `misurato/atteso` **sostituendo** il fattore precedente.
Ma il foglio che l'utente misura è stato stampato **con la taratura già
attiva**, quindi quel rapporto dice quanto quel foglio ha *ancora* sbagliato,
non quanto sbaglia la stampante da zero. Ogni giro buttava via il giro prima.

Componendo (`nuovo = vecchio × rapporto`) le stesse tre misure danno
0,9587 → 0,9705 → 0,9595: convergenti, e tutte attorno al valore vero della
stampante (≈0,96). Verificato anche con una simulazione: partendo da 1,0 con
una stampante che rimpicciolisce di 0,96, il primo giro trova 0,96 e i
successivi non lo muovono più.

Conseguenze nel codice e nella UI:

- `save_calibration` moltiplica per `calibration_factor` / `calibration_factor_y`
  **attivi al momento del salvataggio** (alla prima taratura sono 1.0 → identico
  a prima). La forbice di sicurezza vale ora sia sul rapporto sia sul totale.
- ⚠️ Il campo **"came out" non viene più riproposto** dal profilo: con la
  composizione, ri-salvare una misura già usata la applicherebbe due volte.
  Il "should be" invece resta (è la stessa lunghezza di riferimento).
- Il messaggio di conferma **mostra l'aritmetica** (`0,9587 × 1,0121 = 0,9705`):
  senza, il numero sembra uscire dal nulla o essersi perso.
- `save_calibration` ritorna un **hash** (`factor/base/ratio/...`), non più un
  float: se qualcuno aggiunge un chiamante, deve leggere `info['factor']`.

⚠️ Assunto su cui poggia tutto: **il foglio misurato è stato stampato con la
taratura attiva adesso**. Se si stampa, poi si cambia profilo, poi si misura,
il conto è sbagliato. La UI lo dice ("Measure the sheet you just printed").

**Metodo diagnostico riusabile**: su una tavola in scala il fattore applicato
si **rilegge dall'immagine**, senza SketchUp e senza sapere cosa c'era nei
campi. Basta un elemento di lunghezza nota nel modello: `px_misurati /
(mm_modello / denom / 25.4 × DPI)` = `1 / fattore`. Con System.Drawing da
PowerShell si contano i pixel scuri per colonna e si trovano gli spigoli
verticali. È così che è saltata fuori la sequenza qui sopra. ⚠️ Misurare
**sul colore**, non sul tratto (vedi la trappola dell'antialias in Fase 4).

⚠️ **Correzione 2026-09-25: i valori di `Sketchup.write_default` SONO su
disco**, in `%LOCALAPPDATA%\SketchUp\SketchUp 2019\SketchUp\PrivatePreferences.json`
(sezione `"SceneManagerPlus"`). La ricerca del 2026-08-06 aveva guardato solo il
registro e `SharedPreferences.json` (in `%APPDATA%`, dove invece stanno le
**scorciatoie da tastiera**, chiavi `Shortcut_N` = `"shift ctrl alt TASTO comando"`;
le scorciatoie di default di SU, es. PageDown → Next Scene, non sono lì ma si
leggono da Ruby con `Sketchup.get_shortcuts`).

### RISOLTO (2026-08-06): il cartiglio non cambia più proporzioni

**Sintomo**: il cartiglio della tavola in scala non somigliava a quello
dell'export a serie — font e caselle diversi.

**Causa**: la fascia era alta `titleblock_mm` (un numero scelto a mano, 20 mm)
mentre la larghezza veniva dal foglio. Misurato: export **3000×160 = 18,75:1**,
tavola A4 orizzontale **2181×156 = 13,98:1**. I font dello script PowerShell
sono frazioni dell'**altezza** (`$H * 0.18`…), quindi cambiare il rapporto
larghezza/altezza ridisegna tutto: più la fascia è "grassa", più i font sono
grandi rispetto alla larghezza e più l'auto-shrink li comprime in modo diverso.

**Fix**: l'altezza della fascia non si sceglie più. `titleblock_aspect` legge
il rapporto di riferimento da `export.width / titleblock.height_px` (così i due
percorsi restano allineati da soli se un domani cambia il formato dell'export)
e `compute` fa `band_px = (draw_w_px / aspect).round`, poi `band_mm` dai pixel.
Su A4 orizzontale la fascia passa da 20,0 a 14,7 mm e il rapporto torna 18,80:1.

- `band_px` si ricava dai **pixel** della larghezza, non dai mm nominali: è il
  rapporto in pixel quello che il renderer del cartiglio vede (stessa logica per
  cui l'altezza camera esce dai pixel arrotondati). Resta uno scarto di 0,3% per
  l'arrotondamento a pixel interi — invisibile.
- Fascia = 0 **se e solo se** il cartiglio è spento nei Settings.
- `titleblock_mm` resta nella cfg di scena (il JS la conserva in `readCfg`) ma
  è **ignorata** quando i Settings sono raggiungibili; serve solo come fallback
  nei collaudi fuori da SketchUp, dove `titleblock_aspect` ritorna `nil`.
- Nella scheda scena il campo è diventato un **valore in sola lettura**
  (`#ps-band-ro`, riempito da `nums.band`).

### L'area di disegno ha la forma dell'export (2026-08-06)

Scelta esplicita dell'utente, e chiude il filone aperto dalla fascia: la tavola
in scala deve essere **la stessa tavola di sempre**, non una tavola di forma
diversa che porta lo stesso cartiglio.

Prima l'area di disegno era "quello che avanza del foglio", quindi cambiava
forma a ogni formato (A4 orizzontale 1,58:1 contro il 2:1 dell'export) e con
essa cambiavano l'inquadratura e le bande del viewport. Ora `drawing_aspect`
legge `export.width / export.height` — stesso trucco di `titleblock_aspect`,
così i due percorsi restano allineati da soli — e `compute` **iscrive** nel
foglio un'area di stampa di proporzioni fisse:

```
area di stampa = disegno (2:1) + fascia (18,75:1)  →  1,8072:1  = l'export
larghezza = min(spazio_disponibile_w, spazio_disponibile_h × 1,8072)
```

Misurato rendendo i due cartigli e rileggendo i divisori sui PNG: cadono negli
stessi punti entro **0,1%** (33,7/46,4/56,9/74,7/90,0% contro
33,8/46,5/56,9/74,7/90,0%). L'unica differenza voluta resta la casella SCALA,
che porta il divisore box0/box1 a tutta altezza e confina l'OGGETTO nel box 0.

⚠️ **Il foglio non si riempie più tutto, ed è il prezzo dichiarato della
scelta.** Su A3 orizzontale con margini 10 mm restano 37,8 mm di bianco sopra e
sotto (il disegno perde ~21% di altezza rispetto a prima). `blank_x_mm` /
`blank_y_mm` sono nel risultato di `compute` e mostrati nel readout ("White"):
va **visto prima**, non scoperto a stampa fatta. Sui formati **verticali** la
resa è pessima (A4 verticale: 65% di foglio vuoto) — c'è una nota automatica
che lo dice, ma la strada giusta lì è il foglio orizzontale.

Nota collaterale: `apply_bands` deriva il ratio da `draw_w_px/draw_h_px`, quindi
le bande del viewport ora sono **sempre 2:1** invece di seguire il foglio.

⚠️ **`MIN_SAFE_MARGIN_MM` (5 mm)**: con `full_sheet` e margini a 0 l'area di
stampa arriva allo spigolo della carta, dove nessuna stampante comune stampa —
o taglia la cornice, o il driver passa da solo a "adatta alla pagina" e **la
scala se ne va in silenzio**. Era la configurazione dell'utente (misurata sul
file: A4 esatto con la cornice a riga 0 / colonna 0), e ora `compute` avvisa.
Se ricapita una taratura che non torna, controllare **prima** questo.

### Il percorso di stampa dell'utente: "Stampa immagini" di Windows (2026-08-06)

Non è un dettaglio di contorno: è **la** catena su cui la taratura è misurata.

- L'utente stampa dal dialog **"Stampa immagini" di Windows** (Kyocera TASKalfa
  2552ci, A4). ⚠️ **Quel dialog non ha il 100%**: la spunta "Adatta immagine al
  frame" non decide *se* scalare ma *come* — spenta = contieni senza tagli,
  accesa = riempi tagliando. Scala **sempre**, e i DPI scritti nel file li
  ignora **sempre** (come le voci "Foto a pagina intera", "13×18", …).
- **Funziona lo stesso, e non per caso**: ora che l'immagine **è** il foglio
  (A4 esatto), l'adattamento A4→A4 è un rimpicciolimento **costante** — l'area
  non stampabile della stampante — uguale tavola dopo tavola. E la taratura,
  che per definizione è "quanto è uscito / quanto doveva uscire", lo assorbe
  qualunque ne sia la causa. Prima, con l'immagine 1,81:1 adattata su un foglio
  1,41:1, il fattore dipendeva dalle proporzioni e non era recuperabile.
- ⚠️ **Regola operativa**: tarare e stampare dalla **stessa strada**. Passare a
  un programma che il 100% ce l'ha davvero (IrfanView "Original size (from
  DPI)", Acrobat "Dimensioni effettive", Photoshop/GIMP) cambia il fattore e la
  scala slitta di quei punti percentuali. Il cartiglio dice "al 100%" ed è
  l'istruzione giusta in generale, ma la correzione è già dentro il disegno.

### ⚠️ "A video le due tavole sono diverse": è un confronto fra ritagli diversi

Segnalato il 2026-08-06 — e le stampe erano già identiche. Stessa famiglia
dell'equivoco delle bande grigie, e stessa causa: **a schermo si confrontano
due immagini che contengono cose diverse.**

| | tavola in scala | export a serie |
|---|---|---|
| cosa c'è nel file | il **foglio intero**, bianco compreso | la **sola tavola** |
| pixel | 2339 × 1654 | 3004 × 1664 |
| misura fisica dichiarata | 297 × 210 mm @ 200 DPI | nessuna (risulta 96 DPI) |
| proporzione | 1,41:1 | 1,81:1 |

Nessun visualizzatore rispetta i DPI: adatta alla finestra. Con altezze in pixel
quasi uguali (1654 contro 1664) le due escono **grandi uguali a schermo**, ma in
una quell'altezza è tutto l'A4 e nell'altra la sola tavola — quindi il cartiglio
dell'export *sembra* più alto (9,6% dell'immagine contro 7%). Su carta
coincidono, perché il foglio è lo stesso.

Regola: **il cartiglio si confronta in millimetri, non in pixel.** Per un
confronto onesto a video serve un programma che rispetti la dimensione fisica
(un'anteprima di stampa), oppure si misurano i divisori in percentuale della
larghezza — vedi il metodo nella sezione sopra.

### Taratura sdoppiata X/Y (2026-08-06) — opt-in, e per una ragione

> ✅ **Confermata sul campo dall'utente (2026-08-06): "X e Y divise aiuta e
> funziona".** Resta opt-in — vale per la sua stampante e per la sua catena di
> stampa, non è detto valga per tutte (vedi i limiti in fondo alla sezione).
>
> ⚠️ **Perché funzioni non è ancora deciso, e la misura fatta non lo decide.**
> La correzione orizzontale agisce **scrivendo nel file una densità X diversa
> dalla Y** — ma l'utente stampa da "Stampa immagini" di Windows, che **le
> densità le ignora** e adatta il rettangolo di pixel alla pagina in modo
> uniforme (vedi la sezione sul percorso di stampa). Su quella strada `dpi_x`
> dovrebbe essere un **no-op**. Due letture, entrambe compatibili con
> "funziona":
>
> - **(A) `dpi_x` fa presa davvero** — il programma di stampa la densità la
>   legge, le due correzioni si sommano, ed è quanto scritto qui sopra sul
>   dialog di Windows a essere sbagliato.
> - **(B) `dpi_x` è un no-op e il merito è tutto di kY**, che sdoppiando viene
>   misurato su un segmento *verticale* invece che orizzontale, cioè sull'asse
>   che corregge davvero. ⚠️ In questo caso però l'orizzontale **non resta
>   fermo: peggiora**, perché l'altezza camera passa da kX a kY e senza `dpi_x`
>   nulla glielo restituisce. Peggiora esattamente di kX/kY — la stessa
>   "frazione di mm" di partenza, invisibile su 150 mm.
>
> **Il discriminante è un segmento orizzontale LUNGO**, misurato con la spunta
> accesa e spenta: se resta uguale siamo in (A), se cambia di kX/kY siamo in
> (B). Su 15 cm l'effetto si confonde col tratto, su 25 cm si vede, su un A0
> sono 3-4 mm. È la terza volta che in questo file la risposta è "misura corto
> **e** lungo": una misura presa a una sola lunghezza non distingue un errore
> di scala da un offset costante (vedi Fase 0 e Fase 1).
>
> Finché non è deciso: **non toccare il codice sulla base della teoria.** Sui
> formati in uso funziona in entrambe le letture, ed è misurato col righello.
> Diventa rilevante solo su tavole grandi o cambiando programma di stampa.

L'utente ha misurato uno scarto **diverso fra orizzontale e verticale**, "una
frazione di mm". Plausibile fisicamente (l'avanzamento della carta è meno
preciso della corsa della testina), quindi il fattore si può sdoppiare:
checkbox **Vertical** nella sezione taratura + una seconda coppia di campi
"should be / came out" misurata su un segmento **verticale** dello stesso
foglio. Profili vecchi (senza i campi `_y`) → spunta spenta → **comportamento
identico a prima**.

⚠️ **Le due direzioni NON si correggono allo stesso modo, e non è una scelta
di stile.** SketchUp renderizza a **pixel quadrati**: quanto modello sta in
orizzontale è vincolato dal rapporto dei pixel e non è regolabile dalla
camera. Quindi:

| direzione | dove entra la correzione |
|---|---|
| verticale (kY) | `camera.height × kY` — la taratura di sempre |
| orizzontale (kX) | **densità X scritta nel file** = `dpi × kX / kY` |

Ricavata imponendo modello/carta = `denom` in entrambe le direzioni. Con
`kX == kY` la densità X torna esattamente `dpi` e non cambia un byte.
`stamp_dpi!` scrive densità X e Y separate (il PNG le ha nel chunk **pHYs**,
il JPG nei campi **JFIF**).

⚠️ **La metà orizzontale funziona SOLO se il programma di stampa onora la
densità scritta nel file.** Se fa "adatta alla pagina" resta la sola
correzione verticale (= comportamento di prima); se legge la sola densità X,
l'errore in verticale **raddoppia**. È per questo che è dietro una spunta
spenta di default, e che il messaggio dopo il salvataggio dice esplicitamente
di ristampare, rimisurare, e spegnerla se è peggiorato.

⚠️ **Il JPG memorizza la risoluzione come DPI INTERI**: a 200 DPI il passo
minimo è lo 0,5%, quindi una correzione sotto quella soglia sparisce
nell'arrotondamento. Il PNG usa pixel/metro (7874 a 200 DPI) e ci arriva senza
problemi. `render` lo dice nelle note quando il formato non è PNG.

⚠️ **Prima di accendere la spunta, distinguere errore di scala da offset
fisso**: è la stessa lezione già inciampata due volte qui (Fase 0 e Fase 1 —
"una misura presa a una sola risoluzione non distingue un arrotondamento da
una deriva"). Si misura una lunghezza **corta e una lunga** per ogni
direzione: se lo scarto X−Y **cresce in proporzione** è anisotropia vera e la
spunta serve; se resta una frazione di mm costante è larghezza del tratto o
posizione del righello, e sdoppiare cementerebbe rumore in ogni tavola futura.

`calibration_factor` = **X**, `calibration_factor_y` = **Y** (= X se la spunta
è spenta), `calibration_split?` = i due differiscono davvero.
⚠️ Chi legge o scrive `camera.height` deve usare quello **Y** —
`scale_from_camera` è già stato corretto una volta per questo.

**Collaudato senza SketchUp** (`Sketchup.read_default` stubbato per iniettare
un profilo): scala che atterra esatta in **entrambe** le direzioni con
kX ≠ kY, `dpi_x` che torna `dpi` quando i fattori coincidono, profilo legacy
invariato, forbice di sicurezza, e pHYs riletto dal file con X ≠ Y. Il lato JS
verificato in browser col solito Proxy su `window.sketchup`.

### Da fare, in ordine

1. ~~**Verifica sul campo della taratura**~~ — ✅ **chiusa il 2026-08-06.** Le
   tavole stampate "vengono effettivamente giuste e identiche" fra percorso in
   scala ed export a serie, e la **taratura sdoppiata X/Y "aiuta e funziona"**
   (resta opt-in, e con un punto aperto sul *perché*: vedi il riquadro in cima
   a "Taratura sdoppiata X/Y").
   ⚠️ L'area di disegno è cambiata due volte lo stesso giorno (fascia legata
   all'export, poi disegno bloccato a 2:1), quindi **le scene già in scala
   mostrano il badge ambra** finché non si preme Apply una volta:
   l'area di disegno è diversa, quindi l'inquadratura salvata non è più quella
   giusta. È esattamente il caso per cui il badge esiste.
2. **Fase 2b-2** — finestra propria "Print to scale" (voce di menu già
   esistente, oggi apre l'harness a `UI.inputbox` in `run_interactive`).
   Deve leggere/scrivere lo stesso gruppo settings e le stesse cfg di scena.
3. **Scaletta grafica da 200 mm** (l'altra metà della vecchia Fase 3b): fa
   anche da righello di taratura stampato sulla tavola.
4. **Fase 5** — eventuali: PDF, stampa diretta, render a mattonelle.

## Trappola Edit tool → smart quotes nei file JS (2026-05)

Il tool Edit dell'assistente, quando il `new_string` contiene caratteri
non-ASCII (es. `→`, `—`, `↔`), a volte normalizza gli apostrofi ASCII
(`'`, U+0027) in smart quotes Unicode (`'`/`'`, U+2018/U+2019).

**JavaScript non riconosce smart quotes come delimitatori di stringa**.
Una sola riga corrotta del tipo:
```js
'To affect only one scene'  // ASCII OK
'To affect only one scene'  // U+2018/U+2019 → SyntaxError
```
manda in `SyntaxError` l'intera IIFE → `window.SMS` non viene mai
definito → niente nel mini Style Manager funziona (no setState,
nessun listener agganciato, footer resta a "—").

**Sintomo**: una finestra HtmlDialog si apre ma è completamente
"morta" — non aggiorna i campi, click non funzionano, ma non c'è
errore visibile (CEF console non è esposta in SU 2019).

**Diagnosi rapida** (PowerShell):
```powershell
$f = "path\to\file.js"
$c = [System.IO.File]::ReadAllText($f)
([regex]::Matches($c, "[‘’“”]")).Count
```

**Fix bulk**:
```powershell
$c = $c -replace [char]0x2018, "'"
$c = $c -replace [char]0x2019, "'"
[System.IO.File]::WriteAllText($f, $c, [System.Text.UTF8Encoding]::new($false))
```

Quando devi editare un file JS con caratteri Unicode (frecce, em-dash,
ecc.), verifica sempre dopo l'edit con il check sopra. Pattern alternativo:
fai l'edit con `Write` invece di `Edit` quando puoi.

## Debugging mode (checkbox Settings → Interface + bottone "MCP") — 2026-06-01

Checkbox "Debugging mode on startup (Ruby Console + MCP server)" in Settings →
Interface. A ogni avvio di SketchUp apre la Ruby Console e avvia il server MCP,
così le verifiche live via `eval_ruby` sono disponibili senza riaprire nulla
(comodo nei tanti riavvii dovuti a modifiche `.rb`).

**Bottone "MCP" in toolbar** (dal 2026-10-24, richiesta dell'utente: lo usa
spesso). Ha preso il posto del vecchio "Select all" (☑, ciclo
tutte/nessuna/inverti), superato da Shift+click. È una scritta e non un'icona
di proposito ("più chiara a tutti": la prima versione era un 🐞).
**Simile alla checkbox ma non identico, per scelta dell'utente**: la checkbox
apre console + MCP all'avvio; il bottone accende/spegne **solo il server**,
subito (la console a Claude non serve: parla col server via socket, la
console mostra solo i log). Dettagli:
- **Verde = server acceso adesso**, letto dal server vero
  (`SettingsDialog.mcp_running?` = `@running` di `SU_MCP@server`), non da un
  flag. Il polling a 250ms (`Dialog.poll_mcp_running`, sola lettura, gira
  anche in defer mode) lo riallinea se il server si accende/spegne da fuori
  (Extensions → MCP Server, checkbox, porta occupata). Disabilitato se `su_mcp`
  manca (`state.mcp_available`).
- **Si ricorda com'era** (scelta dell'utente): flag per-macchina
  `mcp_on_open`, scritto al clic **e** alla chiusura di SketchUp
  (`McpQuitObserver#onQuit`, salva `mcp_running?` comunque sia stato acceso).
  All'avvio `main.rb`: se `debug_mode_on_open` → console + MCP, altrimenti se
  `mcp_on_open` → solo MCP. ⚠️ Non verificato che una `write_default` dentro
  `onQuit` arrivi su disco: se non arrivasse resta valida quella del clic.
- **Spegnere il bottone toglie anche la spunta** (`debug_mode_on_open = false`):
  la checkbox all'avvio riaccende MCP, quindi lasciarla accesa contraddiceva
  "grigio = resta spento" — era il "i due bottoni non sono sincronizzati"
  segnalato. Accenderlo invece non la tocca (la spunta vuol dire "anche la
  console"). Verificato dal vivo via MCP: spento → porta 9876 chiusa, entrambi
  i flag a false; riacceso → tutto come prima.
- In `settings.js` le due checkbox per-macchina (debug, thumbnails) si
  assegnano direttamente, **non** con `setIfNotFocused`: nel CEF il focus resta
  sulla checkbox anche dopo un clic in un'altra finestra, e il refresh mandato
  dal bottone veniva scartato. Stessa trappola del selettore stili (vedi
  "Mini Style Manager — header").
- Codice: `set_mcp_on` / `start_mcp` / `stop_mcp` / `mcp_server` in
  `ui/settings_dialog.rb` (`activate_debug_mode` riusa `start_mcp`), callback
  `sm_mcp_toggle` in `ui/dialog.rb`, `SM.setMcpRunning` / `SM.showStatus` in
  `app.js`. `start_mcp` controlla `@running` dopo `start`: con la porta
  occupata `su_mcp` si rispegne da solo e il bottone lo dice.
- Collaudato il JS nel browser e il lato Ruby dal vivo via MCP (19.0.685).

**Toolbar stretta** (stesso giorno): la finestra dell'utente sta a ~370 px e i
bottoni con le emoji, nel CEF di SketchUp, vengono più larghi che in un browser.
Padding 3px 4px e `white-space: nowrap` in `.toolbar button`: prima, a spazio
insufficiente, i bottoni si restringevano e il "+" di 📷+ / 📁+ andava a capo.
Tolto il `gap` della toolbar, che SketchUp ignora (Chrome 64, vedi
`SU2019-LESSONS.md`): in SketchUp i bottoni sono sempre stati attaccati.
Misurata in un browser normale: ci stanno tutti fino a ~290 px di larghezza;
nel CEF le emoji vengono più larghe, quindi lì il margine è minore.

Checkbox: `SettingsDialog.set_debug_on_open(enabled)` scrive il flag, se acceso
apre subito console + MCP, e rimanda lo state anche alla finestra principale
(il bottone diventa verde). Spegnerla non chiude la console né ferma il
server: vale dal prossimo avvio.

**Logica** in `SettingsDialog.activate_debug_mode` (riusata da `main.rb` allo
startup e dal callback della checkbox):
- Console: `::SKETCHUP_CONSOLE.show` (fallback `Sketchup.send_action('showRubyPanel:')`).
- MCP: il plugin MCP `su_mcp` espone il server come **ivar del modulo**
  `SU_MCP` → si avvia con `::SU_MCP.instance_variable_get(:@server).start`
  (idempotente, `return if @running`). Porta letta da `srv.instance_variable_get(:@port)`
  (default 9876). Tutto guardato con `defined?(::SU_MCP)`: su macchine senza MCP
  apre solo la console e lo segnala nello status.

**Persistenza = flag GLOBALE per-macchina** via `Sketchup.write_default(
'SceneManagerPlus', 'debug_mode_on_open', bool)`, **NON** il gruppo settings
`ui` (che è per-file model attribute). Motivo: è una preferenza di sviluppo che
deve valere su qualsiasi `.skp` apri, non solo su quello dove hai spuntato.
Stesso pattern di `main_dialog_open`. Quindi nel `push_state` del Settings
dialog `debug_mode_on_open` è un campo **top-level** dello state (non dentro
`settings.ui`), e in `settings.js` la checkbox `#ui-debug-on-open` si setta da
`state.debug_mode_on_open` (non da `writeUi`). Avvio in `main.rb`: timer 0.7s
(dopo l'auto-open del dialog, per dar tempo a `su_mcp` di registrarsi).

**Nota diagnostica**: una vecchia versione del plugin MCP (`su_mcp/main.rb`)
faceva `SKETCHUP_CONSOLE.show` al load e in `Server#initialize`, quindi la
console si apriva a ogni avvio anche senza Scene Manager+. La versione
installata su questa postazione il 2026-10-24 non lo fa più (scrive in console
con `SKETCHUP_CONSOLE.write`, che non la apre). Se la console torna ad aprirsi
da sola con la checkbox spenta, guardare prima `su_mcp`.

## Update from view parziale (tasto destro)

Right-click su `btn-update` (toolbar) e su `btn-update-view` (Properties dialog)
mostra un menu "Update only…" con le property attive per la scena selezionata.
Click su una voce aggiorna **solo quella property** invece di tutte.

**API Ruby**: `SceneModel.update_from_view(id, only_keys: nil)`:
- `only_keys: nil` → comportamento standard (gated su `p.use_*?`).
- `only_keys: ['use_camera', ...]` → bitmask costruita solo da quelle chiavi,
  ignora lo stato corrente della pagina. La lista può contenere qualsiasi
  sottoinsieme di `FLAG_KEYS`.

**Dirty-style guard**: in modalità parziale scatta se `'use_style'` è in
`only_keys` (intent esplicito), non se `p.use_style?`. Stesso dialog
YES/NO/CANCEL.

**Bridge**: `SMBridge.updateFromView(id, flags)` — `flags` array opzionale
propagato nel payload `{ id, flags }` e letto come `data['flags']` in Ruby.

**Menu JS**: `UPDATE_FLAG_UI` in `app.js` (stesso ordine di `FLAG_UI` in
`properties.js`); `showUpdatePartialMenu` ricicla `hideContextMenu` /
`onDocMouseDownCloseMenu` già esistenti. In Properties usa helper locali
(`showPartialMenu` / `hidePartialMenu`) per non interferire col main dialog.

## Badge color per-stile

Colore associato a uno stile, mostrato come background del letter badge
nella main window e nel picker right-click.

**Storage**: dict `'SMP_style_colors'` su `Sketchup.active_model` (separato
da `SMP_style_nicks`). API: `Core::Styles.get_color / set_color / clear_color /
remove_color_attr`. `purge_unused_styles` pulisce anche colori orfani.

**Push**: `styles_map` include `:color`; `StyleDialog.push_state` include
`badge_color`; callback `sm_style_set_color { color: '#rrggbb'|'' }`.

**UI Style Manager**: riga "Badge color" sotto il Nickname nell'header —
swatch + hex input + bottone ✕. Swatch apre il selettore condiviso, in
`commitOnEnd` + None (dal 2026-10-24: prima scriveva l'attributo a ogni
movimento). Swatch "vuoto" = pattern CSS a quadretti (`.swatch-empty`).

**Contrasto automatico** (`readableTextColor` in `app.js`): dato un colore
hex calcola luminanza e sceglie testo `#1a1a1a` (scuro) o `#ffffff` (chiaro).

**Picker**: inline color sul `.ctx-letter` applicato **solo** se lo stile
NON è `.current` (per non sovrascrivere il giallo che segnala lo stile attivo).

## Selettore colore condiviso (`SMColorPopup`) + per-scene color

**Dal 2026-10-24 è lo stesso selettore dei Componenti parametrici** (richiesta
dell'utente; originale in `C:\Claude\Sketchup Plugins\Componenti dinamici\...
\su_componenti_parametrici\selettore_colore.js` + `colore.rb`), coi colori di
SM+ e i testi in inglese: menu Color wheel / HLS / HSB / RGB (l'ultimo scelto
resta, `localStorage` `sm_color_popup_mode`), campione, **due pipette**
(oggetto del modello, pixel dello schermo), cursori coi numeri, colori
recenti, anteprima, codice, None (se chiesto) e OK. Riquadro al centro della
finestra con fondo scurito (non più ancorato allo swatch). Usato da: Mini
Style Manager (Background, Sky, Horizon, Badge), colore scena (`app.js`),
colore layer (`properties.js`), colore materiale nelle varianti (`variant.js`).

`ui/html/js/color_popup.js` **costruisce da solo il markup** alla prima
apertura (id/classi `smcp*`): le pagine includono solo `color_popup.js` +
`css/color_popup.css`, niente più blocco `#sm-color-popup` duplicato in ogni
HTML. Per usarlo in un dialog nuovo: i due include + `Core::ColorPick.register(dlg)`
nel suo `register_callbacks` (senza, le pipette dicono "only work inside
SketchUp").

**API** (invariata, i chiamanti non sono cambiati):
`SMColorPopup.show(triggerEl, currentHex, onApply, opts)` con:
- `opts.title` → testo in testa (es. "Sky color", "Layer color: <nome>").
- `opts.allowNone = true` → mostra bottone **None** (commit string vuota).
- `opts.commitOnEnd = true` → NON chiama `onApply` durante drag/typing; lo
  chiama una sola volta alla chiusura con il colore finale (solo se toccato).
- `opts.onPreview(hex)` → con `commitOnEnd`, a ogni ritocco.
- `hide()` = conferma (OK, Invio nel codice, Esc, clic sul fondo — solo se
  anche il mousedown era sul fondo, così un cursore lasciato fuori non chiude);
  `cancel()` = chiude senza confermare né rimandare niente; `isOpen()`;
  `picked(hex, done, notice)` = risposta delle pipette da Ruby.
- `triggerEl` non serve più (resta nella firma).

**Pipette** (`Core::ColorPick`, `core/color_pick.rb`, porting di `colore.rb`):
callback `sm_cp_model` / `sm_cp_screen` / `sm_cp_cancel`, risposta con
`SMColorPopup.picked(hex, done, notice)` — anteprima a ogni movimento
(`done=false`), poi la presa (`done=true`, `''` = annullata, e il selettore
torna al colore di prima, anche nel viewport). Modello = `push_tool` di uno
strumento col cursore `assets/eyedropper.png` (raytest: materiale della
faccia dal lato visto → gruppo/componente → colore default dello stile);
schermo = timer 40ms con `GetCursorPos/GetDC/GetPixel` via fiddle, conferma
clic/Invio/Spazio, Esc annulla. ⚠️ Il clic di conferma dello schermo arriva
anche alla finestra sotto (non intercettabile senza hook globale): sulla lista
scene cambierebbe scena — la nota nel selettore lo dice. Se la pagina non c'è
più (finestra chiusa) la pipetta si ferma da sola in `deliver`.

**Mentre è aperto i tasti non escono dal riquadro** (`stopPropagation` sul
fondo, fuoco sul pannello): nella finestra principale le frecce
cambierebbero scena sotto il selettore. Il fuoco va sul pannello, non sul
bottone pipetta, anche perché Spazio/Invio confermano la pipetta dallo schermo
e sul bottone la farebbero ripartire.

**Mini Style Manager, colori dal vivo**: `sendLive` in `style_dialog.js` manda
al più un `sm_style_apply` ogni 100ms (e l'ultimo sempre): cursori, ruota e
pipetta che scorre lo schermo ne produrrebbero decine al secondo, ognuno una
modifica dello stile con la sua voce di Undo. Misurato: 21 movimenti → 5
invii. Se la finestra passa a un altro stile (cambio scena) col selettore
aperto: `cancel()` + `dropLive()` — i ritocchi in coda andrebbero sullo stile
nuovo (Ruby usa `@style_name`). Resta sullo stile vecchio solo quanto già
applicato.

⚠️ **CEF di SU 2019 = Chrome 64**: niente `gap` nei flex (Chrome 84) — nel
CSS del selettore gli spazi sono margini. Vedi `docs/SU2019-LESSONS.md`.

Collaudato: tutto il lato JS in browser (finto `window.sketchup`), il parsing
dei cinque JS nel CEF vero di SketchUp, `color_at`/`color_under_cursor` dal
vivo. **Non visto**: il selettore disegnato nel CEF di SketchUp, i clic veri
sulle pipette. ⚠️ Il codice Ruby è quello di Componenti parametrici, ma
nemmeno lì le pipette sono mai state provate dal vivo (lo dice il suo
CLAUDE.md, 15/10/2026): è codice non collaudato in due plugin, non collaudato
in uno.

**Modalità `commitOnEnd`**: introdotta per il colore per-scena. Senza, ogni
movimento nel SB square / hue slider triggera un write `set_attribute` su
`Sketchup.active_model`, che su modelli con AttributeObserver di plugin terzi
costa ~5s/write → picker inutilizzabile. Regola da estendere ad ogni futuro
picker dove il colore NON ha effetto live nel viewport (es. cosmetico,
tag/etichetta). Per i picker dove il colore SI vede live nel viewport
(Background/Sky color del Mini Style Manager), live mode è quello giusto.

**Recenti**: gli ultimi 8 colori confermati (una riga) su `localStorage`
chiave `sm_color_popup_recent`, fallback in-memory se CEF non lo supporta.
Condivisi tra TUTTI i selettori di tutte le finestre. Il vecchio popup aveva
anche 24 preset fissi: non ci sono più (come nel selettore dei Componenti
parametrici, dove i preset li passa chi apre).

**Enter nel campo codice, Esc e OK** chiudono = conferma (OK richiesto
dall'utente il 2026-09-23). Con una pipetta in corso Esc annulla la pipetta,
non chiude.

**Per-scene color** (`Core::SceneModel`):
- Storage in dict `'SMP_scene_colors'` su `Sketchup.active_model`, key = uid
  scena, value = `'#rrggbb'`. Separato da `SMP_style_colors` (stesso pattern
  ma per scene invece che per stili). API `get_scene_color(uid)` /
  `set_scene_color(uid, hex)`. Empty/nil = clear.
- Esposto in `scene_hash` come `color` (overlay buffer NON applica color edits:
  niente staging defer per il colore, è write diretto immediato — è
  un'operazione cosmetica e usare il commit-on-end del picker basta a
  contenere i write).
- Callback Ruby: `sm_scene_set_color { id, color }`.
- Bridge JS: `SMBridge.setSceneColor(id, hex)`.

**UX**: solo lo swatch a destra del nome scena prende il colore (la row NON
viene tintata). Vuoto = pattern a quadretti CSS, pieno = `background` inline.
Click sx swatch → popup `allowNone:true, commitOnEnd:true`. Click dx swatch
→ `setSceneColor(id, '')` immediato (clear shortcut).


## Shortcut globali → `UI::Command`, non keydown JS

CEF HtmlDialog `STYLE_UTILITY` in SU 2019 **non riceve keydown** in modo
affidabile, neanche col focus dentro al dialog: l'OS instrada quasi sempre
i tasti a SketchUp. Quindi un listener `document.addEventListener('keydown')`
nel JS può servire SOLO per shortcut interni che funzionano dopo un click
nel dialog (tipo Arrow/PageUp/PageDown già esistenti) — **non per shortcut
globali**.

Per shortcut "veri" (utente preme tasto col viewport in focus): registrare
una `UI::Command` con menu item visibile, e lasciare che l'utente assegni
lo shortcut da **Window → Preferences → Shortcuts** (SU 2019 espone lì
solo i comandi che hanno una voce di menu — se rimuovi `menu_text` o non
fai `add_item`, la voce sparisce anche dal dialog Shortcuts).

Esempio in `main.rb` (Plugins → "Scene Manager+: Jump to active scene"):
riassegnare `model.pages.selected_page = model.pages.selected_page`
ri-applica camera/stile/layers (= clic sul nome scena).

`cmd.set_shortcut("J")` non è stato testato; per ora si assegna a mano.

## Mini Style Manager — header: selettore stile + purge (2026-08-01)

Due controlli nell'header, richiesti dall'utente per non dover tornare alla
finestra principale.

**Selettore stile** (`<select id="style-pick">` + `sm_style_pick`). Scelta UX
esplicita dell'utente: **assegna** lo stile alla scena di contesto e ci passa
sopra in edit — non si limita a sfogliare. Cioè fa in un gesto quello che
prima richiedeva il tasto destro sul badge lettera nella finestra principale.
Senza scena di contesto degrada a semplice cambio dello stile in edit.
`assign_style` gestisce da sé la conferma Match Photo: se l'utente annulla
ritorna `false`, `@style_name` non cambia e il `push_state` rimette il select
sul valore vero. Le lettere vengono da `SceneModel.styles_map`, la stessa
fonte della finestra principale, così A resta A ovunque. In fondo al select
c'è il gruppo dei preset di stile (vedi "Preset di stile"): le loro voci hanno
`data-preset` e vanno a `sm_style_pick_preset`, e il select torna subito sullo
stile attuale finché Ruby non risponde (può chiedere conferme).

**Purge** (`sm_style_purge`). È la risposta al fatto che SU 2019 **non espone
un delete per-stile**: il modo di cancellare uno stile è smettere di usarlo e
poi purgare. Averlo qui rende l'operazione praticabile senza aprire i Settings.

⚠️ **La logica di purge vive in `Core::Styles.purge_unused_interactive`**
(elenco + conferma + report), condivisa da questo bottone e da quello dei
Settings: erano due copie da tenere allineate a mano, ora è una sola. Ritorna
`nil` se non c'era nulla o se l'utente ha annullato.

⚠️ **Dopo un purge lo stile aperto può non esistere più.** `StyleDialog`
controlla se `@style_name` è tra i rimossi e ripiega con `fallback_style_name`
(stile della scena di contesto → stile attivo nel viewport). Senza, la finestra
resterebbe puntata a un nome inesistente e ogni edit successivo cadrebbe nel
vuoto.

`renderStylePicker` **ricostruisce le voci solo se l'elenco è cambiato** (un
`push_state` a tendina aperta la chiuderebbe in faccia all'utente), ma **la voce
scelta la riallinea sempre**. ⚠️ Prima la regola era "se il select ha il focus
non toccarlo", ed era un bug (corretto 2026-10-24): dopo una scelta il select
tiene il focus anche quando si clicca nella finestra principale (in CEF il blur
non arriva), quindi a ogni cambio scena il selettore restava sullo stile della
scena precedente mentre il campo Name seguiva. Non reintrodurre una guardia sul
solo focus. Dopo la scelta il select fa anche `blur()`: con il focus addosso,
una freccia premuta pensando di cambiare scena assegnerebbe lo stile
successivo. Verificato nel CEF di SketchUp (19.0.685) col focus forzato sul
select. Se lo stile corrente non è
nell'elenco (scena MP con stile interno, o nessuno stile) inserisce una voce
segnaposto: senza, il select mostrerebbe il primo della lista facendo credere
che sia quello in uso.

## Mini Style Manager — extra buttons + Fog spostata fuori (2026-05)

Tre estensioni allo Style dialog (`ui/style_dialog.rb` + `ui/html/style.*`):

1. **Bottone "⧉" header → apre Window → Styles nativo**. Usa
   `::UI.show_inspector('Styles')` — API Trimble cross-platform, niente
   command ID Windows da indovinare via `dump-su-menu.ps1`. Stesso pattern
   già usato in `dialog.rb` per il right-click su badge stile di scene MP
   e in `properties_dialog.rb` (`sm_props_open_scenes_panel`). **Regola futura**:
   per qualsiasi necessità di aprire un pannello nativo SU dal plugin,
   provare PRIMA `UI.show_inspector('<NomePanel>')`, e solo se non esiste
   quel panel (raro) ricadere su `Sketchup.send_action` con numeric ID.

2. **Bottone "→ 1" in sezione Edges**: setta atomicamente
   `DrawSilhouettes=true` + `ProfileWidth=1` in un'unica `start_operation`.
   Stato feedback visivo: classe CSS `.is-active` (sfondo blu) quando lo
   stile è già nel target.

3. **`ProfileWidth` è alias non-ufficiale di `SilhouetteWidth`** in SU 2019.
   La chiave canonica RenderingOption per la larghezza dei profili è
   `SilhouetteWidth`; `ProfileWidth` viene accettata in scrittura senza
   errore ma è ignorata silenziosamente dal viewport. L'exporter del
   plugin la usava da sempre (vedi `Core::Exporter`, `Core::Previews`)
   senza che ce ne accorgessimo perché il line scale multiplier comunque
   "sembrava" funzionare via altri side-effect. **Fix in
   `StyleDialog.apply_changes`**: quando si scrive ProfileWidth, scriviamo
   anche SilhouetteWidth nella stessa operazione. **In lettura** (`read_ro`)
   preferiamo SilhouetteWidth con fallback su ProfileWidth.

   **Regola futura**: ogni volta che si tocca la profile width (export,
   preview, qualsiasi flusso), scrivere ENTRAMBE le chiavi. Se serve mai
   solo leggere lo stato, leggere SilhouetteWidth.

**Fog rimossa dallo Style Manager**: inizialmente messa lì (perché vive
in `rendering_options`), poi spostata nel Properties dialog (= per-scena)
perché concettualmente la fog è una proprietà di scena anche se
tecnicamente cattura via `use_rendering_options`. Vedi sezione "Fog
control nel Properties dialog" sotto.

## Fog control nel Properties dialog (2026-05)

Nuova sezione "Fog" nel Properties dialog (`ui/properties_dialog.rb` +
`ui/html/properties.*`) che replica `Window → Fog` nativo con un'interfaccia
più precisa.

### Semantica del dual-handle slider (gotcha forte)

Le label **"0%" e "100%" sotto i thumb sono FISSE — si riferiscono alla
DENSITÀ della nebbia**, non alla posizione del thumb sull'asse.

- L'asse rappresenta DISTANZA dalla camera (in unità modello, da 0 a "∞").
- Thumb "0%" (blu) = punto dove la nebbia INIZIA (densità 0%, ancora
  trasparente).
- Thumb "100%" (arancione) = punto dove la nebbia è OPACA (densità 100%).
- Tra i due thumb la densità interpola linearmente.

**Errore facile** ed effettivamente commesso durante lo sviluppo:
interpretare "0%" e "100%" come posizione percentuale sull'asse. Il nativo
non funziona così — lo sliderr stesso scorre tra 0 e una distanza max,
e i thumb sono valori di distanza, le label "0%" e "100%" sono nomi-densità
fissi.

### Unità di `FogStartDist` / `FogEndDist`

Sono float in **inches** (unità interna SU), NON 0..1 normalizzati come
si potrebbe pensare leggendo la doc Trimble. Empiricamente: su un modello
con bbox diagonal ~83000 inches, valori tipici per fog sono nell'ordine
di centinaia o migliaia di inches.

UI Properties converte:
- inches ↔ unità modello via `INCHES_PER_UNIT[length_unit]` dove
  `length_unit = model.options['UnitsOptions']['LengthUnit']` (0=in,
  1=ft, 2=mm, 3=cm, 4=m).
- Range slider dinamico: `fog_max_user_units = bbox.diagonal_user * 2`
  (clamp min 1.0). Così su modelli da 100m o da 10mm lo slider ha sempre
  proporzioni utili.

Label dell'unità (es. "m", "mm") accanto a ogni input numerico, presa da
`user_unit_label`.

### Pattern apply (replica nativo Window → Fog)

`PropertiesDialog.fog_apply`:
1. Scrive `model.rendering_options['DisplayFog'/'FogStartDist'/'FogEndDist']`.
2. **Se la scena del Properties è quella attiva nel viewport**, fa
   `page.update(PAGE_USE_RENDERING_OPTIONS)` per snapshottarsi le RO
   correnti nella scena. Altrimenti il modello cambia ma la scena non
   lo cattura.
3. **MAI `update_selected_style`**: lo stile diventa "dirty" come fa il
   native Fog dialog, ma le altre scene mantengono il loro fog. Se
   committassimo nello style, tutte le scene che lo usano cambierebbero
   fog.

PAGE_USE_RENDERING_OPTIONS lookup difensivo via `ro_use_bit_safe` (prova
`Sketchup::PAGE_USE_RENDERING_OPTIONS`, poi `Sketchup::Page::...`,
fallback `2`).

### Vincolo "scena attiva"

La fog si può leggere/editare solo sulla scena attualmente attiva nel
viewport (è una RO del modello → riflette il viewport, non la scena
arbitraria che l'utente ha aperto in Properties). Se Properties è
aperto su scena non-attiva: controlli `disabled` + banner con bottone
"Activate this scene" → callback `sm_props_activate_scene`.

`scene_payload` include `is_active = active_page_id == id` per il flag.

### Vincolo `start < end`

Applicato lato JS in tutti i punti di modifica utente (drag thumb,
click track, bottoni +/-, input numerico). Helpers `constrainStart` /
`constrainEnd` con epsilon adattivo `max/10000`. Il thumb in movimento
si ferma al limite, l'altro non viene spinto via (= comportamento
nativo SU).

Negli input numerici il clamp scatta **al commit** (change/blur/Enter),
NON durante typing — così l'utente può digitare "1500" un digit alla
volta senza che il campo si auto-corregga.

### Dual-handle slider custom (pattern)

HTML5 non offre nativamente un range con due thumb. Costruito con:
- `<div id="fog-dual">` container con width fluida.
- `<div class="fog-track">` linea di sfondo.
- `<div id="fog-fill">` riempimento gradient tra i due thumb (densità).
- Due `<div class="fog-thumb">` posizionati con `style.left = '%'`,
  draggabili via `mousedown` + `mousemove`/`mouseup` su document.
- Click sulla track sposta il thumb PIÙ VICINO alla posizione del click
  (decide via `Math.abs(v - fogValues.start) <= Math.abs(v - end)`).
- Le label "0%" / "100%" dentro ai thumb (`.fog-thumb-lbl`) sono assolute
  e centrate, non draggabili (pointer-events: none).

Commit a Ruby solo al rilascio del drag (`onFogUp`), non durante:
mantiene il pattern "no write-spam su modelli con AttributeObserver
terzo a 5s/write".

### Number input spinner in CEF SU 2019: sono inutilizzabili

I `<input type="number">` in CEF di SU 2019 hanno spinner microscopici
(2-3 px wide) e a volte i click non vengono registrati. Soluzione
standard adottata per la fog (replicabile altrove):

1. Nasconderli via CSS:
   ```css
   input[type="number"] { -webkit-appearance: textfield; appearance: textfield; }
   input[type="number"]::-webkit-inner-spin-button,
   input[type="number"]::-webkit-outer-spin-button {
     -webkit-appearance: none; margin: 0;
   }
   ```
2. Fornire bottoni custom `−` / `+` 22×22px ai lati dell'input.
3. **Auto-repeat**: dopo 350ms di hold parte un `setInterval` ogni 60ms,
   stoppato su mouseup/mouseleave/blur. Un solo commit Ruby alla fine.
4. **Modificatori**: Shift = step×10 (passo largo), Ctrl = step÷10
   (passo fine). Cattura `e.shiftKey` / `e.ctrlKey` al mousedown,
   NON al click successivo (perdita stato modificatore).
5. **Step adattivo alla scala**: `baseStep = max / 200` arrotondato a
   "step rotondo" (1/2/5 × 10ⁿ) — su modello 100m → 0.5m, su modello
   10mm → 0.05mm.

## Layers nel Properties dialog (`Core::Layers`) — 2026-07-30

Sezione "Layers in this scene" sopra Display Fog: mini pannello Layers dentro
la scheda della singola scena.

### I due assi sono separati (decisione esplicita dell'utente)

- **Filtro della lista = PER-SCENA**: `model.layers − page.layers` (`page.layers`
  e' la hidden-list della pagina — semantica controintuitiva, vedi
  `docs/SU2019-LESSONS.md`). Se `use_hidden_layers?` e' false la scena non
  ripristina override: in quel caso si elencano TUTTI i layer e il payload
  espone `scene_tracks=false` perche' la UI lo spieghi.
- **Tutte le operazioni = SUL MODELLO**, come il pannello Layers nativo:
  visibilita', rename, layer corrente, colore, line style, add/delete/purge.
  La scena le cattura solo con "Update from view".

Conseguenza importante e non ovvia: **togliere la spunta NON fa sparire la riga**,
perche' il filtro dipende da `page.layers` e la spunta da `layer.visible?`. Le
righe con `visible? == false` si mostrano grigie/corsivo (`.is-hiddenmodel`):
e' il "drift" scena↔modello reso visibile. I layer nascosti *dalla scena* non
sono raggiungibili da qui — la nota in fondo li elenca per nome, e per
riaccenderli serve il pannello nativo + Update from view. Era chiaro all'utente
quando ha scelto il filtro: NON "correggerlo" in futuro senza chiedere.

### Bottone `+👁` — layer visibile solo in QUESTA scena

Variante di "Add Visible Tag" del plugin Layers Manager (repo di fianco,
`C:\Claude\Sketchup Plugins\Layers (add visible tag)`, vedi
`layers/layers_loader.rb` ~riga 178). L'originale fa:

```ruby
active = model.pages.selected_page
model.pages.each { |p| p.set_visibility(layer, p == active) }
```

cioe' e' ancorato alla scena **attiva**. Qui il target e' la scena aperta nel
Properties dialog, che puo' NON essere quella attiva — per questo
`Core::Layers.add_layer_visible_only_in(page)` e' una funzione separata e non
un riuso di quel comando. Aggiunge un passo che l'originale non ha:

```ruby
want_now = (active == page)
l.visible = want_now if l.visible? != want_now
```

**Serve per via dell'asimmetria di `set_visibility`** (verificata su SU 19.3.253,
vedi `SU2019-LESSONS.md`): su pagina NON attiva non tocca `layer.visible?`, su
pagina ATTIVA lo sincronizza. Quindi senza quella riga, con target ≠ attiva o
con `selected_page == nil`, il layer nascerebbe `visible? == true` e comparirebbe
subito nel viewport della scena sbagliata.

Come l'originale, setta `page_behavior = LAYER_IS_HIDDEN_ON_NEW_PAGES` (= 32 in
SU 2019) cosi' le scene future lo nascondono. Nota: `SceneModel.add_from_view`
snapshotta comunque `layer.visible?` PRE-add e lo applica alla nuova scena, quindi
creando una scena *dalla vista del target* il layer resta visibile anche li' —
coerente con la filosofia "scatta foto completa" del plugin, non un bug.

Ritorna anche `unconstrained`: le scene con "Visible Layers" spento non possono
nascondere nulla, quindi mostrerebbero il layer comunque → messagebox che le
elenca invece di promettere un'esclusivita' inesistente.

### Dettagli implementativi

- **Chiave di identita' = il NOME**, non `persistent_id` (su `Layer` non e'
  affidabile in SU 2019, stesso sospetto gia' confermato per `Material`, che
  ritorna 0). Il rename passa `{name, value}` e subito dopo si ri-pusha lo state.
- **Layer0 protetto** da rename e delete. Cancellare il layer **corrente**
  richiede di riportare prima `model.active_layer` sul default, altrimenti SU
  rifiuta.
- Delete: `UI.messagebox` YES/NO/CANCEL = mantieni geometria (va su Layer0) /
  cancella anche la geometria / annulla. `layers.remove` ha arity -1 e accetta
  `(layer, remove_geometry)`; c'e' comunque un `rescue ArgumentError` sul
  fallback a 1 argomento.
- Colore in `commitOnEnd` (vedi sez. `SMColorPopup`): si vede nel viewport solo
  con "Color by layer" attivo, quindi niente live update e una sola write.
  L'hex viaggia in `data-hex` sullo swatch: rileggere `style.background`
  darebbe `rgb(r, g, b)`, che `SMColorPopup` non accetta.
- `PropertiesDialog.push_state` ha ora il kwarg **`focus_layer:`**: il layer
  appena creato entra in rename inline, come il "+" nativo. Se aggiungi altri
  campi top-level allo state ricordati della trappola dei tre posti (vedi sez.
  "Trappola push_state").
- `renderLayers` **salta il re-render se l'input di rename ha il focus**
  (stesso principio del `setIfNotFocused`), e `finish()` fa `input.blur()`
  PRIMA di chiamare Ruby: sul path Enter l'input non perderebbe mai il focus
  da solo e il push_state di risposta verrebbe scartato.
- **Niente scroll interno alla lista** (richiesta esplicita): `.lay-list` non
  ha ne' `max-height` ne' `overflow`. Attenzione, basta impostare `overflow` su
  UN asse per creare un contenitore di scroll anche sull'altro. A scrollare e'
  `.body` dell'intero dialog.
- Il selettore colore e' quello condiviso (`SMColorPopup`, costruisce da se'
  il suo markup: in `properties.html` bastano i due include).

## Azioni sui layer + finestra contenuto (2026-07-31)

Estensione della sezione Layers del Properties dialog. Tre controlli nuovi:
`i` e `→` per-riga (stessa dimensione dello swatch colore, alla sinistra di
quest'ultimo) e `C` in toolbar.

| Controllo | Cosa fa |
|---|---|
| `→` per riga | Sposta la selezione del viewport su quel layer, **senza conferma** (dal 2026-11-09) |
| `i` per riga | Apre `UI::LayerInfoDialog` col contenuto del layer |
| `C` in toolbar | Toggle `DisplayColorByLayer` (checkbox "Color by layer" nativa) |

**Freccia senza conferma (scelta dell'utente, 2026-11-09)**: fino a quel giorno
apriva un messagebox OK/Cancel col riepilogo ("la conferma non è negoziabile"),
tolto perché era un clic in più a ogni spostamento. Il riscontro adesso è
doppio: la freccia si accende **blu al clic** (comando ricevuto) e resta blu
1,5 s dopo la risposta di Ruby se qualcosa si è spostato (`setMoveFlash` in
`properties.js`; il nome del layer vive in una variabile perché un
`push_state` che ridisegna le righe cancellerebbe la classe); l'esito va nella
barra in basso, in **ambra** e con la freccia subito spenta se non si è
spostato niente (selezione vuota, già su quel layer — campo `status_warn` dello
state). Quello che il messagebox avvisava resta nel testo: layer spento = "they
are no longer visible", più "(Ctrl+Z to undo)". Collaudato dal vivo
(19.0.685) pilotando la finestra vera: selezione vuota, spostamento e ritorno,
"già lì". Non provato il ramo col layer spento (solo testo). Semantica = Entity
Info nativo: agisce sulle entità **selezionate**, senza scendere dentro
gruppi/componenti.

**La scheda scena aperta non rallenta SketchUp** (misurato 2026-11-09 su
"Saccani Esecutivo", 25 scene, 33 layer): non ha timer né observer, si
aggiorna solo al cambio scena e dopo un comando, e un aggiornamento costa
~0,5 ms di Ruby. A/B aperta/chiusa: ridisegno del viewport identico (16,7 ms,
il limite dello schermo), nessun blocco a riposo. Se l'utente segnala lag con
la scheda aperta, la causa è altrove.

⚠️ **Sonde nel CEF via MCP**: un `add_action_callback` aggiunto a finestra già
aperta **non** diventa chiamabile dal JS, nemmeno ricaricando la pagina con
`set_file`. Per leggere il DOM si ridefinisce un callback esistente (qui
`sm_props_log`) e lo si rimette com'era alla fine.

**`Core::Layers` ora ha un walker unico** `each_entity_on_layer(l)` che yielda
`(entity, 'root'|'nested', owner_definition_name)`. Ci passano `stats_for`
(conteggi) e `select_on_layer` (selezione): devono classificare allo stesso
modo, altrimenti la finestra promette N e la selezione ne prende un altro
numero. La classificazione sta in `category_of` — unica.

### `UI::LayerInfoDialog` — dialog senza asset HTML

Unico dialog del plugin che **non** ha file in `ui/html/`: il report è generato
in Ruby e iniettato con `set_html`, e i refresh sostituiscono il body via
`execute_script`. Conseguenze da rispettare se lo si tocca:

- tutti i listener JS sono in **delegation su `document`**, definiti nell'
  `<head>`: un listener agganciato alle righe morirebbe al primo refresh;
- lo stato che il JS deve conoscere (isolamento attivo) viaggia come
  **data-attribute nel body** (`data-iso`), non come variabile JS globale, per
  lo stesso motivo;
- `swap_body` confronta col body precedente e **non tocca il DOM se nulla è
  cambiato** — vedi la regola sul click mangiato in `SU2019-LESSONS.md`.

Il riquadro di stato è `position: sticky; bottom: 0`. Non è cosmetica: era in
coda al report e su un layer con 250 definition finiva a schermate di distanza,
quindi l'utente cliccava una riga e concludeva che non funzionasse nulla —
segnalato come bug, era solo feedback fuori vista.

### Selezione per categoria e vicolo cieco dei gruppi

Click su una riga = seleziona quelle entità. Ma la selezione di SU vive nel
contesto di editing aperto (dettagli e verifiche in `SU2019-LESSONS.md`,
sezione "Selezione"), quindi su un layer come Layer0 — 300k entità di cui 2 al
primo livello — la risposta onesta è "0 selezionate".

Per non lasciare un vicolo cieco, il messaggio elenca **i contenitori** con i
rispettivi conteggi (primi 12 + coda aggregata), e ogni riga dell'elenco è
cliccabile: `select_containers_of` seleziona le istanze di quel gruppo/
componente, risalendo la catena se anche quelle sono annidate.

Tasto destro su una riga: **Select all** / **Select all and isolate the layer**
/ **Restore layer visibility** (quest'ultima solo se un isolamento è ancora in
piedi davvero — vedi la nota su `isolation_active?` in `SU2019-LESSONS.md`).

### Il Properties dialog segue sempre la scena attiva

`PropertiesDialog.follow_active(uid)`, chiamato da `Dialog#poll_active_scene`
(tab nativi) e dal callback `sm_select_page` (click nella lista, che non deve
aspettare i 250ms del polling). Mostrare le proprietà di una scena diversa da
quella nel viewport è ambiguo, e rendeva la sezione Fog perennemente
disabilitata. In defer mode resta ferma, coerentemente col resto.

`push_state` ha ora anche il kwarg **`status:`** per l'esito di operazioni che
non meritano un messagebox (es. quante entità sono finite sul layer): il JS lo
mostra nella status bar per 4s. Ricorda la trappola dei campi top-level (vedi
"Trappola push_state").

## Selezione multipla dei layer + propagazione (2026-07-31)

Shift+click (intervallo), Ctrl+click (aggiungi/togli), tasto destro sulla lista
→ Select all / Invert selection / Clear selection. `laySel` in `properties.js`
è passato da stringa singola ad **array**.

**Il punto non ovvio è il mousedown della riga.** Se un click su un controllo
(spunta, swatch, dash, radio Cur, `i`, `→`) collassasse sempre la selezione
alla riga cliccata, la propagazione non avrebbe MAI più di un bersaglio: la
selezione verrebbe distrutta un istante prima che parta il `change`. Regola
implementata in `bindLayerRows`: click semplice su un controllo di una riga
**già selezionata** → la selezione resta com'è; su una riga fuori selezione →
collassa a quella riga (comportamento classico). Stessa logica per il tasto
destro, altrimenti il menu contestuale lavorerebbe su una selezione appena
distrutta dal click che lo ha aperto.

Altri vincoli emersi, da rispettare se si tocca la sezione:

- **La selezione non passa da Ruby**: `paintLaySel` tocca la sola classe
  `.is-sel`, nessun `push_state`, nessun re-render. È l'unico modo perché
  shift-click su 20 righe resti istantaneo sui modelli con AttributeObserver
  di plugin terzi.
- **Prune a ogni render**: `renderLayers` filtra `laySel` contro le righe del
  payload. Senza, dopo un delete/rename (o quando la scena nasconde un layer)
  restano nomi fantasma e i bottoni di gruppo agiscono su layer inesistenti.
  Il rename inline aggiorna `laySel[i]` e `layAnchor` col nuovo nome per lo
  stesso motivo.
- **`user-select: none` su `.lay-row`** (shift+click su una lista trascina una
  selezione di testo), con `user-select: text` rimesso su `.lay-name-input`
  perché il campo di rename parte con `.select()`.
- Restano **single-target** per natura: `Cur` (radio), `i`, `→` (spostare la
  selezione del viewport su N layer non significa niente).

**Lato Ruby i setter accettano nome O array** (`Core::Layers.layers_for`), e
il batch gira in **una sola `op`** → un solo Ctrl+Z anche cambiando 20 layer
insieme. Vale anche per `delete_layers`, che fa **una sola** domanda
YES/NO/CANCEL per l'intera selezione (N messagebox in fila sono solo un modo
per farle confermare senza leggere) e non fa fallire il gruppo per un layer
non cancellabile: Layer0/spariti finiscono in `errors` e vengono riportati a
fine operazione. `delete_layer` singolo è rimasto come wrapper.

**Bottone 🎨 (colori casuali)**: le tinte sono **distribuite sul cerchio
cromatico** (`offset casuale + i × 360/n`, slot mescolati), non estratte a caso
una per una — con 5-6 layer il random puro produce quasi sempre due tinte
gemelle, che è esattamente ciò che la feature deve evitare. Saturazione 0.45-0.80
e valore 0.70-0.95: i colori si vedono con "Color by layer" acceso, e un giallo
fluo o un blu notte rendono la geometria illeggibile. `Core::Layers.hsv_color`
è l'unico convertitore HSV→`Sketchup::Color` del progetto (verificato live:
h=0 rosso, 120 verde, 300 magenta).

**`showCtxMenu(x, y, header, entries)`** in `properties.js` è ora il costruttore
generico di menu contestuali del dialog (`entries = [{label, onPick}]`);
`showPartialMenu` (update parziale) gli delega. Ne vive uno solo alla volta
(`#smp-ctx-menu`).

### Verificare il JS di un dialog senza SketchUp

`properties.html` si apre in un browser normale (file://) e il JS gira: le
chiamate a Ruby passano da `window.sketchup`, che basta rimpiazzare con un
Proxy che registra i payload. Poi si inietta uno state finto con
`SMP.setState({...})` e si simulano i click con `dispatchEvent(new MouseEvent(...))`.
Così shift/ctrl/invert e i payload di propagazione si verificano **prima** di
aprire SketchUp, senza toccare il modello dell'utente. Nota: `.click()` su una
checkbox NON genera il `mousedown` — vanno dispatchati entrambi, o la logica di
selezione non viene esercitata.

## Copia/incolla scene cross-file (Fase A+B implementate — 2026-05-31)

> ✅ **Fase A (Copy) + Fase B (Paste base) IMPLEMENTATE.** Fase C (layer
> match-by-name) e D (rifiniture) ancora da fare — il design sotto resta il
> riferimento per quelle.
>
> **Variante UX rispetto al design originale**: NON due bottoni toolbar
> Copy/Paste (no spazio in larghezza). Invece il vecchio bottone **refresh**
> (`btn-refresh`, ridondante: ri-pushava lo stato già pushato a ogni mutazione,
> non era nel manuale) è stato **riusato** come bottone 📋 (`btn-clipboard`)
> che apre una **finestra separata** `UI::ClipboardDialog` con Copy/Paste
> (e spazio per futuri bottoni).
>
> File implementati:
> - `core/clipboard.rb` — `copy(uids)` / `read` / `peek` / `paste`. Clipboard
>   su `~/.scene_manager_plus/clipboard.json` (schema `smp-scene-clipboard/1`).
> - `ui/clipboard_dialog.rb` + `html/clipboard.{html,css}` + `js/clipboard.js`
>   (mirror leggero di ExportDialog, `STYLE_DIALOG`, callback `sm_clip_*`).
> - `Core::Styles.allocate_new_slot_from_ro_hash(ro_hash, nickname:)` — variante
>   di `allocate_new_slot_from_viewport` che applica uno snapshot RO arbitrario
>   (hex→Color via `hex_to_color`/`color_to_hex`, helper riusabili). Scrive
>   sempre `SilhouetteWidth`+`ProfileWidth`.
> - Wiring: `sm_open_clipboard` in `dialog.rb`, `openClipboard` in `bridge.js`,
>   handler `btn-clipboard` in `app.js` (passa `selection` corrente).
>
> Cosa viaggia: camera (eye/target/up in inches, persp/fov o ortho/height),
> name, description, flag `use_*` (diff `current != v` in paste — regola
> anti-crash MP), stile (snapshot delle **61** rendering_options → slot pool,
> con nickname+badge color), fog (dentro le RO), colore scena. Match Photo
> escluse con report. Layer/section planes/hidden geometry NO (Fase C+).
>
> Copy agisce sulla **selezione della main window** (come Export). Ri-cliccare
> 📋 con la finestra aperta aggiorna la selezione (bring_to_front + push_state).
>
> **Verifica live via MCP `eval_ruby` (2026-05-31)**: moduli caricati, color
> hex↔Color round-trip esatto, `Sketchup::Camera.new` OK persp/ortho, **61 RO
> serializzate / 0 scartate**. Round-trip copy→paste reale su 2 file validato
> dall'utente (con i fix sotto).
>
> **Fix di rifinitura applicati (2026-05-31, dopo test utente)** — vedi anche
> `docs/SU2019-LESSONS.md`:
> - **Alpha-preserving transfer**: `Core::Styles.color_to_hex` ora emette
>   `#rrggbbaa` e `hex_to_color` accetta 6 o 8 cifre (sono usati SOLO dal
>   clipboard; badge/scene color/mini style manager hanno percorsi 6-hex
>   separati). Senza, il `HorizonColor` nativo "non impostato" `(0,0,0,a=0)`
>   diventava nero opaco e non si trasferiva: il colore nativo si trasferiva
>   solo se modificato almeno una volta. **`normalize_horizon!` RIMOSSO dal
>   paste** (`allocate_new_slot_from_ro_hash`): col transfer fedele il paste deve
>   riprodurre l'orizzonte sorgente esatto; `normalize_horizon!` resta solo in
>   `allocate_new_slot_from_viewport` ("+ New style", default bianco).
> - **HorizonColor risolto**: controllo "Horizon color" aggiunto al Mini Style
>   Manager (Background) — espone una RO che SU non mostra da nessuna UI nativa.
>   `serialize_value` mostra `#ffffff` come display quando il valore è il sentinel
>   cattivo (nero/alpha-0), coerente con `normalize_horizon!`. Nuovi slot ("+ New
>   style") nascono con orizzonte bianco.
> - **Viewport invisibile a copy/paste**: copy (`read_styles_snapshot`) e paste
>   salvano la vista attiva e la ripristinano a fine operazione. Ripristino via
>   `selected_page = prev_page` (ricarica la camera salvata COMPLETA, two-point +
>   pan inclusi); `Camera.new(eye,target,up,persp)` è solo fallback per camera
>   libera ed è **lossy** (perde il two-point). In copy guard MP: la pagina
>   attiva è la stessa → ri-selezionarla se MP rischia BugSplat, quindi per MP
>   non ri-seleziono (lo snap ha già ripristinato la camera).
> - **Color popup**: aprire lo swatch non committa più il colore corrente
>   (`color_popup.js`: `onApply` annullato durante il `setFromHex` iniziale di
>   `show()`). Prima, aprire il popup riscriveva subito il colore mostrato.
>
> **LIMITE INVALICABILE — Two Point Perspective non trasferibile**: le scene
> "raddrizzate" (`camera.is_2d? == true`) NON sono ricreabili da dati
> serializzati. SU 2019 NON espone `center_2d=`/`scale_2d=`/`is_2d=`
> (tutti NoMethodError) e `Camera#copy` AZZERA lo stato 2d (verificato via MCP
> anche su pan reale). L'unico modo di ottenere il 2d è `selected_page = page`
> su una scena che lo ha GIÀ salvato. Quindi la scena incollata mantiene
> eye/target corretti ma in **prospettiva normale** (non raddrizzata). `camera_of`
> serializza comunque `is_2d`/`center_2d`/`scale_2d` (record/detection) e la copy
> **avvisa** nel report quando ci sono scene two-point. Workaround imperfetto non
> implementato (scelta utente): `send_action` Two-Point in paste raddrizzerebbe
> le verticali ma con pan centrato (≠ sorgente).
>
> **Limiti noti / TODO aperti ancora veri**:
> - Fase B alloca uno slot per ogni stile sorgente distinto (no riuso di stili
>   equivalenti già in destinazione — è Fase D). Possibile esaurimento pool su
>   incolli ripetuti.
> - `color_to_hex` 8-hex preserva l'alpha; le scene incollate two-point restano
>   prospettiva normale (vedi sopra).

### Obiettivo

Selezione scene nel file A → "Copy scenes" → apertura file B → "Paste
scenes" → ricreazione delle scene con camera, stile, fog, flag, naming.

### Vincoli architetturali che obbligano il design

1. **No oggetto `Style` trasferibile**: `Styles#add_style` accetta solo
   `.style` da disco; niente clone/rename via API (vedi sez. "Style pool").
   → Lo stile viaggia come **snapshot del dict `rendering_options`** (colori
   serializzati hex) e in destinazione viene iniettato in uno **slot del
   pool** riusando `allocate_new_slot_from_viewport` (o una sua variante che
   prende un hash RO invece del viewport corrente).
2. **Cross-processo**: SU 2019 Windows può aprire file in istanze separate →
   una var Ruby module-level NON è condivisa. → Clipboard su **file su disco**:
   `~/.scene_manager_plus/clipboard.json`.
3. **No keydown globali in CEF** + Ctrl+C/Ctrl+V riservati da SU per la
   geometria → **bottoni toolbar** "Copy scenes"/"Paste scenes" (+ opz.
   `UI::Command` con voce menu per shortcut assegnabile da Preferences).
4. **Layer = oggetti diversi nei due file** → match **solo by-name**.
5. **Match Photo non trasferibile** (foto/path non leggibili) → escludere
   con avviso, come già in `add_from_view`.

### Tabella trasferibilità

| Campo scena | Trasferibile | Note |
|---|---|---|
| Camera (eye/target/up/perspective/fov/aspect_ratio) | ✅ pieno | API completa R/W |
| Nome | ✅ | dedup nomi in destinazione |
| Descrizione | ✅ | |
| Flag `use_*` (8) | ✅ | riscrivere con diff `current != v` |
| Stile (rendering_options) | ✅ via slot pool | snapshot RO → slot; dedup per stile sorgente |
| Fog (DisplayFog/FogStartDist/FogEndDist) | ✅ | dentro le RO |
| Nickname stile / badge color / colore scena | ✅ | metadata plugin, riapplicabili |
| Visibilità tag/layer | ⚠️ parziale | match by-name; mancanti ignorati o creati su opzione |
| Section planes | ❌ | legati a geometria del file sorgente |
| Hidden geometry | ❌ | idem |
| Scene Match Photo | ❌ | API non espone foto/path → escludere con avviso |

### Schema `clipboard.json` (v1)

```jsonc
{
  "schema": "smp-scene-clipboard/1",
  "created_at": "2026-05-30T12:00:00",          // ISO8601 local
  "source_model": "Pedrazzoli.skp",             // basename, solo per UI/debug
  "source_model_guid": "abc-123",               // sanity check (paste su stesso file = warn)
  "styles": [                                    // dedup: 1 entry per stile sorgente usato
    {
      "key": "src-style-0",                      // id locale referenziato dalle scene
      "native_name": "SM+ Slot 03",             // info, NON usato in destinazione
      "nickname": "Vista normale",              // riapplicato come nickname in dest (se libero)
      "badge_color": "#4ea1ff",                 // "" se assente
      "rendering_options": {                     // snapshot completo, colori → "#rrggbb"
        "EdgeColorMode": 1,
        "SilhouetteWidth": 1.0,                  // scrivere ANCHE ProfileWidth in dest
        "BackgroundColor": "#ffffff",
        "DisplayFog": false,
        "FogStartDist": 0.0,
        "FogEndDist": 0.0
        // ... tutte le chiavi di model.rendering_options.each_pair
      }
    }
  ],
  "scenes": [
    {
      "name": "Sezione AA",
      "description": "",
      "scene_color": "#ffcc00",                  // "" se assente (metadata plugin per-scena)
      "style_key": "src-style-0",                // ref in styles[]; null se scena senza stile
      "flags": {                                 // gli 8 use_*
        "use_camera": true, "use_style": true, "use_shadow_info": true,
        "use_hidden": true, "use_layer_visibility": true,
        "use_section_planes": true, "use_axes": true,
        "use_rendering_options": true
      },
      "camera": {
        "perspective": true,
        "eye": [x, y, z], "target": [x, y, z], "up": [x, y, z],
        "fov": 35.0,                             // se perspective
        "height": null,                          // se ortho (camera.height)
        "aspect_ratio": 0.0,                     // 0.0 = usa viewport; !=0 → probabile MP, escludere a monte
        "image_width": null
      },
      "layer_visibility": [                       // by-name; SOLO override significativi
        { "name": "Quote", "visible": false },
        { "name": "Arredi", "visible": true }
      ],
      "is_matchphoto": false                      // se true → NON serializzare (avviso in Copy)
    }
  ]
}
```

**Note di serializzazione:**
- Colori: `Sketchup::Color` → `"#rrggbb"` (drop alpha). In lettura hex → `Sketchup::Color`.
- Lunghezze camera in **inches** (unità interna SU), nessuna conversione: il
  paste le riapplica raw.
- `layer_visibility`: salvare la visibilità **effettiva** della scena
  (`page.layers` è la hidden-list, semantica controintuitiva — vedi
  `SU2019-LESSONS.md` "Sketchup::Page#layers"). Da decidere in Fase C se
  salvare tutti i layer o solo i diff dal default; propendere per "tutti i
  layer non-visibili" per minimizzare il payload.

### Regole di paste (destinazione)

1. **Tutto in 1 `start_operation`** (1 Ctrl+Z), con `disable_ui=true`.
2. **Stili: dedup + riuso.** Per ogni `styles[].key` allocare **uno** slot
   (non uno per scena). Prima di allocare, cercare in destinazione uno stile
   con stesso nickname/RO equivalenti → riusarlo. Pool esaurito → messagebox
   come già in `allocate_new_slot`. Scrivere SEMPRE sia `SilhouetteWidth` che
   `ProfileWidth` (alias non-ufficiale, vedi sez. Mini Style Manager).
3. **Scene**: `pages.add`, poi forzare i flag dallo schema con diff
   `current != v` (regola anti-crash MP), set camera, assegnare lo stile via
   `assign_style` (riusa il workaround esistente), applicare fog se la scena
   diventa attiva (`page.update(PAGE_USE_RENDERING_OPTIONS)`).
4. **Layer (Fase C)**: per ogni `layer_visibility[]` se esiste layer omonimo
   → `page.set_visibility(layer, visible)`; mancanti → report (opzione "crea").
5. **Nomi**: dedup con suffisso incrementale se collisione.
6. **Metadata**: applicare nickname (se libero, validazione unicità esistente),
   badge color, colore scena.
7. **Ordine logico**: appendere le nuove scene in coda all'ordine logico
   corrente (o opz. dentro una cartella "Pasted").
8. **Report finale**: messagebox con conteggio scene create / stili
   riusati vs allocati / layer mancanti / scene MP saltate.

### Fasi di sviluppo

- **Fase A — Copy**: serializzazione selezione → `clipboard.json`, esclusione
  MP con avviso, bottone toolbar.
- **Fase B — Paste base**: camera + flag + nome + stile (slot+dedup) + fog,
  report. (Niente layer ancora.)
- **Fase C — Layer match-by-name**: override visibilità + opzione "crea
  mancanti".
- **Fase D — Rifiniture**: dedup/riuso stili intelligente, metadata completi,
  ordine logico/cartella "Pasted", gestione pool esaurito.

### Primitive esistenti da riusare

- `Core::Styles.allocate_new_slot_from_viewport` → serve una variante
  `allocate_new_slot_from_ro_hash(ro_hash, nickname:)` che applichi uno
  snapshot arbitrario invece del viewport corrente.
- `Core::SceneModel.assign_style`, `matchphoto?`, `page_id`, `set_scene_color`.
- `Core::Styles.set_nickname` (validazione unicità), `set_color`.
- Pattern hidden-spawn non serve (niente PowerShell qui).

## Varianti colore per-scena (`Core::Variants`) — 2026-07-19

Le scene native SU NON catturano i materiali. La feature emula "varianti
colore" per-scena: override materiale registrati dall'utente via schermata
"Color variant" e applicati/ripristinati a ogni attivazione scena.

### Architettura

- **Storage**: page attribute `SceneManagerPlus/color_variant` (JSON
  `{v:1, overrides:[{pid, mat, base}]}`). Vive sulla *pagina* (non
  sull'uid) → viaggia col file gratis, zero dipendenza dal sistema uid.
- **Chiave = `Entity#persistent_id`**, materiali **by-name** (vedi fatti
  verificati sotto). `mat: null` = rimuovi materiale.
- **Motore diff-apply** (`on_scene_activated`): ripristina lo snapshot RAM
  della variante precedente + applica la nuova, in UNA transparent op.
  Il **restore runtime usa lo snapshot RAM** catturato all'apply (ciò che
  il modello aveva un istante prima), NON il `base` persistito (che è solo
  riferimento/recovery): robusto se l'utente cambia i materiali base dopo
  la registrazione. Guard no-op su ri-attivazione stessa scena (evita
  snapshot pollution).
- **Editing SOLO dalla schermata** (`ui/variant_dialog.rb`): selezione
  viewport → picker materiale → record+apply. Il secchiello nativo usato
  con variante attiva NON entra nella variante (niente observer sul paint
  nativo — scelta di design). Il dialog attiva la scena di contesto
  all'apertura, così `@applied` è sempre coerente (nil o la scena stessa).
- **Copy/paste** (context menu): clipboard RAM di sessione, **solo stesso
  modello** (i pid non significano nulla altrove). Paste sovrascrive e
  ri-applica se la scena target è attiva.
- **Igiene**: `prune_missing` (bottone "Clean missing" nel dialog) rimuove
  override con pid orfani; materiali mancanti → option disabilitata
  "missing: X" nel dropdown + skip con report all'apply.

### Hook (tutti i punti che attivano una scena)

| Punto | Nota |
|---|---|
| `SceneModel.select_page` | dopo `selected_page=` |
| Polling 250ms (`poll_active_scene`) | **deroga documentata** alla regola "il polling non scrive": `on_scene_activated` è zero-write a regime (stesso uid → return; niente varianti → sola lettura attributo); scrive materiali SOLO nella transizione con variante coinvolta. In defer mode il polling è no-op → tab nativi non applicano varianti in defer. |
| `Exporter` / `Previews` loop | dopo `pages.selected_page = page` nello step; in `finish` riallinea alla scena ripristinata |
| Save (`SaveObserver`) | `onPreSaveModel` → restore base (il **.skp su disco è sempre stato base**); `onPostSaveModel` → re-apply. Attach via `install_observers!` in main.rb + `AppObserver` per file aperti dopo. |

### Fatti verificati via MCP su SU 2019 (19.3.253), 2026-07-19

- `Entity#persistent_id` valido su Face/Group/ComponentInstance anche
  annidati; **sopravvive a salva/riapri**. `find_entity_by_persistent_id`
  accetta array (nil per i mancanti). MAI lookup con pid ≤ 0 (ritorna
  entità arbitrarie, es. un Layer).
- **`Material#persistent_id` è uno stub: ritorna 0** in SU 2019 →
  materiali referenziabili solo by-name (rename nativo = riferimento
  rotto, gestito con report).
- **`onPreSaveModel` esiste, è sincrono, e le mutazioni fatte lì dentro
  ENTRANO nel file salvato** (verificato con reopen). In pre-save niente
  `start_operation` (mutazione diretta).
- **Transparent op: sporca comunque `model.modified?`** e si aggancia
  all'op precedente nell'undo stack → un Ctrl+Z utente può portarsi via
  anche l'apply della variante (si risistema alla prossima attivazione).
  Caveat accettato e non mitigato (onTransactionUndo possibile ma rischia
  di combattere l'undo dell'utente).
- ⚠️ **`abort_operation` su una transparent op annulla anche l'operazione
  PRECEDENTE** (verificato 2026-10-10 su 19.0.685: op A chiusa che aggiunge
  un materiale, op B transparent abortita → sparisce anche A). Cioè un
  errore dentro un apply si porta via l'ultima cosa fatta dall'utente. Nella
  stessa sessione di prove il modello (mai salvato) è finito in "Save
  Problem: File Corrupt": l'abort di una transparent op è il primo
  indiziato. **Nei `rescue` delle transparent op: `commit_operation`, mai
  abort**, rimettendo a mano quello che serve (un flag `began` azzerato
  dopo il commit riuscito evita il doppio commit). Corretto il 2026-10-10
  in `settings.rb` (flush), `clipboard.rb` (read styles, che rimette lo
  stile di prima), `scene_model.rb` (persist uids e `finalize_native_page`,
  che si aggancia al comando nativo "Add Scene"): solo controllo di
  sintassi, i rami d'errore non sono stati provati dal vivo. In
  `variants.rb` le tre transparent op (`on_scene_activated`,
  `restore_applied!`, `reapply!`) chiudono in `ensure` con commit.
  ⚠️ Per trovarle tutte: il nome può contenere parentesi
  (`'SM+ New scene (finalize)'`), un grep con `[^)]*` le salta.

### Override di MATERIALE (2026-10-10)

Secondo tipo di override nella stessa variante, nato perché quello per pezzo
non regge sui componenti parametrici (repo `Componenti dinamici`): a ogni
"Applica" svuotano e ricostruiscono la definizione, i `persistent_id` dei
pezzi interni cambiano e gli override restano orfani (visto sul modello di
Nicola: 13 su 14; si salva solo l'id dell'istanza).

- **Cosa dice**: "in questa scena il materiale X appare con questo colore".
  Cambia `color`/`alpha` del materiale entrando nella scena e li rimette
  uscendo; i pezzi non si toccano. Chiave = nome del materiale.
- **Storage**: stesso page attribute, `{v:2, overrides:[...], materials:
  [{name, color:'#RRGGBB', alpha|null}]}`. `alpha: null` = non toccare. Senza
  `materials` si scrive ancora `v:1`. Una build precedente legge una v2 come
  "nessun materiale" e, se riscrive la variante, li perde.
- **API** (`Core::Variants`): `record_material(page, name, color, alpha)`
  (dal vivo se la scena è quella nel viewport, altrimenti solo salvataggio),
  `remove_material_override`, `material_overrides_for`, `read_variant`,
  `set_variant`, `reapply!`. `copy/paste`, `clear_and_restore`,
  `has_variant?` coprono tutti e due i tipi; `prune_missing` solo i pezzi.
- **Snapshot RAM** `@applied[:mat_snapshot]`: solo quello che è stato
  toccato (`alpha` c'è solo se l'override la cambia).
- **`reapply!`**: ri-afferma gli override di materiale della variante
  applicata, zero-write se sono a posto; quello che trova diverso lo prende
  come nuovo base. Lo chiamano (a) `on_scene_activated` sul ri-clic della
  scena già attiva e (b) **Componenti parametrici** dopo ogni callback del
  pannello (`GG::Componenti.ricolora` in `dispatch`), perché i generatori a
  ogni rigenerazione fanno `m.color = <base>`. Niente controllo nel polling:
  combatterebbe chi cambia il colore a mano.
- **Solo colori pieni**: `color=` su un materiale con texture lo TINGE
  (`materialType` 2), quindi quelli con texture si saltano con report.
  Togliere/rimettere la texture si può (`texture = nil`, poi `texture =
  image_rep` + `texture.size=`, pixel identici) ma si perde
  `texture.filename`: non fatto.
- **Limiti**: due componenti dello stesso colore condividono il materiale e
  cambiano insieme; i generatori mettono il colore nel NOME ("... Struttura
  #383E42"), quindi cambiando il colore base nasce un materiale nuovo e
  l'override resta su quello vecchio (tornando al colore di prima riprende);
  annullare (Ctrl+Z) la rimozione dal vivo di un override lascia il
  materiale col colore della variante senza snapshot per rimetterlo.
- **`variants.rb` regge il `load` a caldo**: lo stato del modulo è
  `@x = ... unless defined?(@x)`. Prima un reload con una variante applicata
  perdeva lo snapshot (e al salvataggio i colori della variante finivano nel
  .skp come base).
- **Verificato dal vivo** (19.0.685, file di prova con una Alba Butterfly e
  due scene): registrazione dal vivo e non, modifica, alpha, rimozione,
  cambio scena, ri-clic, variante mista pezzo+materiale, copia/incolla,
  clear, prune, formato v1; salvataggio con variante attiva (una sonda in
  `onPreSaveModel` vede i colori base, in `onPostSaveModel` quelli della
  variante; dopo il save `modified?` è false); rigenerazione con misura
  cambiata + `ricolora`. Il file si è salvato senza errori dopo ogni giro.
  **Non provati**: export/anteprime, linguette native (stesso
  `on_scene_activated`), riapertura del file.
- `find_entity_by_persistent_id([])` solleva `ArgumentError`: una variante
  di soli materiali ha la lista dei pid vuota (`apply_pairs!` esce prima).
- **Finestra** (`ui/variant_dialog.rb`, `variant.html/js/css`): sezione
  "Materials" sopra quella dei pezzi ("Single entities" + "Entity
  overrides", invariata). Una riga per materiale: `[base] nome → [in questa
  scena] [▾ copia colore da] [✕]`. Le righe sono i materiali che la scena
  già cambia **più quelli usati dalla selezione nel viewport**, quindi la
  finestra segue la selezione: `SelObserver` attaccato solo a finestra
  aperta, eventi raccolti con `UI.start_timer(0)`. Scena non attiva = righe
  bloccate (c'è già il banner "Activate"). Etichette: `missing` (materiale
  sparito), `texture` (non supportato), `not in use` (niente nel modello lo
  usa più: compare "move to", che sposta l'override su un materiale della
  selezione).
- **Scelta del colore**: selettore condiviso `SMColorPopup` in
  `commitOnEnd` con la nuova opzione **`onPreview`** (chiamata a ogni
  cambio; le altre finestre non la passano e non cambiano). Mentre lo si
  muove → `sm_variant_mat_preview` (al più una ogni 120 ms): cambia il
  materiale, **non** scrive la scena (`Variants.preview_material`). Alla
  chiusura → `sm_variant_mat_set` (`record_material`). La prima anteprima è
  un'operazione normale, le altre e la conferma sono `merge: true`
  (transparent): tutta la scelta è 1 Ctrl+Z. Finestra chiusa col selettore
  aperto → `resync_materials!` rimette il materiale a quello che la scena
  salva. Altri callback: `sm_variant_mat_copy {name, from}`,
  `sm_variant_mat_remove {name}`, `sm_variant_mat_move {from, to}`.
- **"Not in use"** costa una scansione del modello (`used_material_names`):
  se è svelta (< 50 ms) si rifà quando serve, al più una al secondo; se è
  lenta resta quella dell'apertura. Oltre `MODEL_BUDGET` entità non si
  calcola; oltre `SEL_BUDGET` la lista della selezione può essere incompleta
  (c'è l'avviso).
- **Diagnosi da remoto**: `window.onerror` manda gli errori JS a
  `sm_variant_log`, e l'ultimo messaggio resta in `VariantDialog@last_log`
  (leggibile dal bridge: si può interrogare il DOM con `execute_script` →
  `sketchup.sm_variant_log(...)` e rileggerlo al giro dopo).
- **Verificato**: nel browser (disegno, clic, anteprima/conferma, copia,
  sposta, togli, scena non attiva) e dentro SketchUp pilotando la finestra
  dal bridge sul file di prova (apertura, righe che seguono la selezione,
  anteprima che non scrive, conferma, copia, sposta, togli, chiusura con
  anteprima pendente, salvataggio). **Non visto**: l'aspetto nel CEF di
  SketchUp, i clic veri sul selettore, il Ctrl+Z di una scelta.

#### Cosa manca (nota del 2026-10-10 — Nicola: "per ora può andare")

- **Trasparenza nella finestra.** Il motore la regge (`alpha` nell'override,
  `record_material(page, name, color, alpha)`, provata dal bridge); manca il
  campo nella riga. Oggi la finestra, cambiando colore, tiene l'alpha che
  l'override ha già (`stored_alpha`), quindi un'alpha si può mettere solo
  dal bridge.
- **Texture.** I materiali con texture sono bloccati (etichetta `texture`).
  La strada è verificata a metà: `texture = nil` poi `texture = image_rep` +
  `texture.size=` ridà pixel identici ma perde `texture.filename` (si
  aggira ripassando da un file temporaneo con lo stesso nome); le texture
  già tinte (`materialType` 2) non sono mai state provate.
- **Fra file.** Gli override di materiale vanno per nome, quindi si possono
  portare in un altro file (clipboard scene): non fatto.
- **Da guardare a occhio, mai visto**: l'aspetto della finestra nel CEF di
  SketchUp, i clic veri sul selettore colore, il Ctrl+Z di una scelta
  (atteso: un passo solo).
- **Mai provati**: export e anteprime con una variante di materiale, cambio
  scena dalle linguette native, riapertura del file salvato (la sonda dice
  che al salvataggio i colori sono quelli base).
- **Colore base cambiato nel componente**: l'override resta sul materiale
  vecchio; oggi si sistema a mano ("not in use" + "move to"). Componenti
  parametrici potrebbe avvisare Scene Manager+ a fine "Applica" e spostarlo
  da solo.
- **Idea**: le pastiglie RAL dei generatori (`STRUCT_COLORS` nei loro
  `specs.rb`) fra i colori pronti del selettore.
- **Versione**: `PLUGIN_VERSION` è rimasta 1.1.1. Va alzata prima di
  distribuire ai colleghi: una build precedente che riscrive una variante
  ne perde gli override di materiale.

### Conseguenze UX accettate

- Navigare scene con varianti = modello dirty (SU chiede "Save changes?"
  anche solo per aver navigato). Dopo un save il modello torna dirty
  subito (re-apply post-save).
- Due scene possono differire solo per COME sono colorati i materiali
  delle stesse entità; "in variante B questo pannello usa un altro
  materiale" sì, ma la geometria è condivisa.
- Varianti NON trasferibili cross-file (❌ anche nella clipboard scene).

### Trappola collegata: debounce attivazione scena (app.js)

Il primo click su una row NON chiama più Ruby subito: `scheduleSelectPage`
rimanda `selectPageLocal` di `DBLCLICK_MS` (400ms). Motivo: select_page ora
può costare (variante: restore+apply materiali; modelli con observer terzi)
e se SU congela tra i due click del doppio click, la detection manuale
(lastClickId/lastClickTs) scadeva e Properties non si apriva mai. Col
debounce la detection è indipendente dai tempi Ruby; al dblclick il timer
viene cancellato e la scena attivata esplicitamente prima di openProperties.
Chiamate dirette a `selectPageLocal` (keynav) cancellano il timer pending.
Click rapidi su più scene = si attiva solo l'ultima (bonus sui modelli lenti).

### Trappola push_state: i campi top-level vanno aggiunti in TRE posti

`Dialog.push_state` costruisce lo state con field-list esplicita: un campo
nuovo in `ui_payload` NON arriva al JS finché non viene aggiunto anche lì.
Già successo con `variant_clipboard` (la voce "Paste color variant" non
compariva mai). Regola: campo per-scena → `scene_hash` + `list_ordered`
(trappola due-payload esistente); campo top-level → `ui_payload` + la
field-list in `Dialog.push_state`.

## Controllo rilievo (3D Disto) — `Core::SurveyCheck` (2026-09-24)

Controllo di fine esecutivo: il DWG del Leica 3D Disto viene reimportato,
ripulito, e messo su layer + scena dedicati; l'utente lo sovrappone a mano al
modello per vedere se qualche punto è stato spostato. Bottone 📍
(`btn-survey-check` → `sm_survey_check` → `SurveyCheck.run`). Riferimento del
risultato atteso: `Esempi per controllo rilievo/Modello Pulito.skp` (non
versionato) e la scena "Controllo Rilievo" del file Cenciarini.

Sequenza: picker DWG (cartella ricordata in `survey_check_dir`) → import →
pulizia → componente all'origine, dipinto `[Color A04]` (255,50,50), sul layer
**`LEICA_Controllo Rilievo`** (visibile solo nelle scene `Controllo Rilievo( N)?`,
`page_behavior` hidden-on-new-pages) → stile **`Controllo Rilievo`** (dalla vista
+ `EdgeColorMode = 0` By material; riusato se esiste) → scena **`Controllo
Rilievo`** in coda. Se esiste già un controllo: Replace (via il vecchio rilievo,
la scena resta com'è) / Add ("Controllo Rilievo 2") / Cancel.

Fatti misurati (SU 19.0.685) che spiegano il codice:

- **Unità**: `model.import(dwg, units: 'cm')` è l'UNICA forma che funziona.
  `'centimeters'`, `'centimeter'` sono ignorate **in silenzio** e l'importer usa
  l'ultima unità scelta a mano nel dialog (qui: metri → rilievo 100× più
  grande); un numero (3) dà un'altra scala ancora.
- L'import è **sincrono**, non attacca nulla al cursore, crea UN componente al
  primo livello con trasformazione identità (`preserve_origin: true`).
- ⚠️ **L'import DWG non si annulla con Ctrl+Z e chiude l'operazione aperta dal
  chiamante.** Quindi si importa PRIMA, fuori operazione, e tutta la pulizia
  vive in una `start_operation` separata (un Ctrl+Z la annulla, l'import resta).
  Per questo `build_style_from_viewport!` (Styles) e `build_page_from_view!`
  (SceneModel) sono estratti SENZA operazione dai rispettivi `create_*`/
  `add_from_view`: servono dentro l'operazione unica.
- Struttura del DWG 3D Disto: spigoli su `LEICA_3DDISTO_3D` /
  `_SURFACESCAN`, punti di costruzione su `_POINT_ENTITY`, e le **X** sono
  componenti `point` / `single_point` di 2 spigoli (su `_POINT_ENTITY` /
  `_POINT`). La pulizia (`clean!`): immagini e layer `*PHOTO*` → via; blocchi
  di soli spigoli (≤ 8) → via (marker); altri blocchi → esplosi; poi tutto
  Layer0 e materiali nil. Materiali/layer/definizioni **nuovi** creati
  dall'import vengono rimossi; quelli preesistenti (vecchi import del rilievo
  nel file) non si toccano.
- La scena nasce senza aspect ratio sulla camera (azzerato prima di
  `pages.add`, via `PrintScale.force_clear_bands`): partendo da una scena
  Match Photo o in scala verrebbe salvato e la scena scambiata per MP.
- `run(path:, mode:, show_report: false)` bypassa i dialog modali: serve al
  collaudo via MCP, dove un messagebox bloccherebbe l'`eval_ruby`.

Collaudato via MCP su Modello Pulito: risultato identico al file di
riferimento (344 punti, 335 spigoli, bounds al centesimo), Replace e Add
compresi. Non ancora provato su un DWG con foto (quello d'esempio non ne ha).

**Trucco MCP con due istanze SketchUp aperte**: il server ascolta sempre sulla
9876, quindi risponde una sola istanza. Per passare all'altra: fermarlo dalla
prima via eval (`UI.start_timer(1.0,false){ ::SU_MCP.instance_variable_get(:@server).stop }`),
poi Extensions → MCP Server → Start Server nella seconda.

## Generazione manuale utente (docx/pdf) — toolchain su questa postazione

Manuale utente in `Scene Manager+ - Manuale utente.docx` + `.pdf` (root repo),
generato da `tools/gen-manual.py`. Da rigenerare quando si aggiungono feature.

Trappole ambiente (dev machine):
- **Niente Node/npm**: la skill `docx` di Anthropic usa `docx-js` (Node) →
  non funziona qui. Usare **`python-docx`** (`py -m pip install python-docx`).
  `tools/gen-manual.py` è già in python-docx, idempotente, riscrive entrambi
  i file.
- **Niente LibreOffice**: `soffice` non installato → lo script `soffice.py`
  della skill fallisce. Per il PDF usare **Word via COM** (Office 2013 in
  `C:\Program Files\Microsoft Office\Office15\WINWORD.EXE`):
  `Word.Application` → `Documents.Open` → `Fields.Update()` +
  `TablesOfContents.Update()` (aggiorna l'indice TOC) → `SaveAs(pdf, 17)`
  (17 = `wdFormatPDF`) → `Quit()`. L'indice è un vero campo `TOC` inserito via
  OOXML in gen-manual.py, quindi va aggiornato prima del SaveAs.

## Note per future sessioni

- Lavoro condiviso tra postazioni → utente continuerà da un'altra macchina.
- Lingua di interazione con l'utente: **italiano**.
- **Stile dei report all'utente** (richiesta esplicita, 2026-08-01): l'utente è
  un esperto di grafica 3D e conosce SketchUp a fondo, ma non è un
  programmatore (zero Ruby). Quando gli si riporta cosa è stato fatto o gli si
  propone un piano, spiegare in termini del SUO mondo: scene, stili, pannelli,
  file .skp, componenti — con analogie da SketchUp/3D dove aiutano. Niente
  gergo da codice (API, hash, callback, refactor...) senza una traduzione
  immediata in linguaggio comune. I dettagli tecnici (nomi di funzioni, file,
  costanti) vanno in coda o omessi, non nel corpo della spiegazione. Questo
  vale per i riepiloghi, non per i commenti nel codice o per questo file.
- L'utente preferisce sviluppo **per fasi con verifica intermedia**, non big-bang.
- Niente preview scene nel pannello (esplicita richiesta per performance —
  ma esistono thumbnails inline come opt-in, da Settings → Interface).
- **Non committare** se non esplicitamente richiesto.
- Quando affronti bug/feature toccando un'area "delicata" (composite watermark,
  CEF/HtmlDialog, predicate API, settings UI), apri prima `docs/SU2019-LESSONS.md`
  per evitare di re-scoprire gotcha già documentati.
