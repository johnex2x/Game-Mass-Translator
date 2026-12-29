# Game Mass Translator User Guide

This guide is written for players and first-time translators. Complete section 2 once using manual web-based AI translation before trying CLI, API, Agent, glossary, or Player Package features.

## 1. Before you begin

### 1.1 How the tool works

Game Mass Translator collects game text and the required source snapshot in a `.rpytrans` project. You translate and review entries in the project, then choose whether to install the result in your own game or export a Player Package.

Project creation, editing, preview, and diagnostics are read-only with respect to the game source. The tool writes to a selected target only after you explicitly choose **Install Translation to Game** or an export action.

### 1.2 Four terms to know

- **Entry**: one source string and its translation.
- **`.rpytrans` project**: local SQLite user data containing the source snapshot, translations, marks, language direction, and install state. Back it up yourself; do not upload private projects to an Issue.
- **V/X/I**: V means confirmed for output, X means translate or review again, and I means intentionally ignored. Only V entries are written to a game or export.
- **Player Package**: a finished translation folder for other players; it does not include the game.

### 1.3 Privacy before sending text

Manual web translation means that you personally paste source text into a web AI service. CLI, API, and Agent automation send text through the selected tool and the provider behind it. Confirm that you have permission to process the game content and that this complies with the service terms and any confidentiality requirements. See the [Privacy and Network Notice](../PRIVACY.md).

## 2. Complete your first translation

This section is the full beginner path: create a project, translate batches manually, review them, and install the result. The screenshots use the Traditional Chinese interface; switch languages from **Tools → Language / 語言** if needed. Use **View → Dark Mode** for the Slate night theme.

### Step 1: Start and create a project

1. Extract the official ZIP and run the versioned EXE.
2. Click the create-project toolbar button, or open **File → Create Project from Game…**.
3. Choose the project type first: MTool (`ManualTransFile.json`), Translator++ (`.trans`), Flash SWF (the game's `.exe` or `.swf`), Unity, or Ren'Py. For Unity and Ren'Py, select the game root — not a save-game subfolder.
4. After a matching file or folder is chosen, the tool starts that type's create flow immediately.
5. After confirming the translation direction, choose where to save the project file. The default is next to the game folder; a different folder is remembered. Existing files are never overwritten, and the project cannot be saved inside the game folder.

Appearance and interface language are separate settings. Use **View → Dark Mode** (檢視 → 深色模式) to switch to the Slate dark appearance. It applies to the main window, currently open text editors, and dialogs opened afterward. The settings `appearance` value is saved independently of interface language, so it is restored on later launches.

![「從遊戲建立專案」(Create Project from Game): choose a project type first](../assets/01-create-project.jpg)

### Step 2: Confirm the project and language direction

When the `.rpytrans` opens, inspect the left file tree, entry count, and source/target language. A Unity project can show evidence for more than one locale; confirm the direction before using an AI batch. An older project whose direction is not confirmed can still be browsed, edited, and exported manually, but AI preview, copy, and batch actions stay disabled.

### Step 3: Read the main table

The **Source** column is the game snapshot; **Translation** is what you may write back. Select a row and edit it in the **Full Source / Full Translation** panes. Short text can also be edited by double-clicking a translation cell. Enter saves, Escape cancels, and clicking elsewhere saves a changed value.

![主表格 (Main table): review source, translation, and current V/X/I marks](../assets/02-project-review.jpg)

### Step 4: Generate a manual batch

1. Click **Web Batch Translation** on the toolbar.
2. Set **Maximum characters**. An entry is never split; the batch follows the current tree, filter, and status range.
3. For the first batch, leave **Append prompt** and **Append glossary** enabled. The prompt describes the direction and format rules; the glossary adds matching terminology.
4. Click **Copy** and paste the complete batch into the web AI service you use (for example, Gemini).

![「網頁批次翻譯」(Web Batch Translation): copy the source batch on the left and paste the reply on the right](../assets/03-web-batch.jpg)

The output must preserve entry order, keep one source line paired with one translation line, and contain no explanation, Markdown heading, or extra blank line. Preserve `{tag}`, `[variable]`, `%s`, backslashes, and Ren'Py or RPG Maker control codes exactly.

### Step 5: Paste and analyze

1. Paste the complete AI reply into the right pane. Keeping a surrounding code block is acceptable.
2. Click **Analyze Result and Next Batch**. The tool removes an outer code block and checks row count, numbering, and control codes.
3. A successful check writes translations to the project as **unconfirmed**. A row-count or control-code mismatch writes nothing from that batch; correct the reply and try again.
4. If the AI returns an `===Glossary===` section, review it in the glossary dialog. New terms are saved only after you click **Add Selected Items**.

Continue with **Next Batch** until the current range is complete. Use **Regenerate Batch** when you need a new selection. **Undo Previous Batch** restores only the most recent translation write; it does not remove glossary terms that you already approved.

### Step 6: Review and mark V

Newly pasted or manually saved translations return to the translated-but-unconfirmed state. Check meaning, tone, control codes, variables, and line breaks. Mark a row **V** when it is safe to write to the game. Use **X** when it needs another translation and **I** when the original should intentionally remain.

![標記 V/X/I (V/X/I marks): green V is output, orange X needs another pass, and red I is ignored](../assets/04-review-marks.jpg)

Use Shift to select a range, Ctrl-click to add or remove rows, and Ctrl+A to select every row in the current filtered range. Applying V to multiple rows skips rows already marked I; select one row by itself when changing I directly to V. Before installation, filter for unconfirmed or X entries to focus the remaining review.

### Step 7: Install and verify in the game

1. Confirm that at least one row is V and save the project.
2. Click **Install Translation to Game**.
3. Choose the correct game folder and read the language direction, target files, file count, and warnings.
4. Enable only options you understand. Unity routes that change `*_Data`, or Ren'Py routes that replace an existing locale, require explicit confirmation.
5. Click **Install Translation to Game** and wait for a success summary. If **Launch game after installation** is checked, the tool attempts to start the game; otherwise launch it yourself and switch to the target language.

![「安裝到遊戲」(Install Translation to Game): confirm the target folder, language code, and write options](../assets/05-install-to-game.jpg)

The basic success condition is a successful summary, the correct in-game language, and at least one V-marked entry visible as a translation in the game.

## 3. Main window, editing, and marks

### 3.1 The current range

The left file tree, context/source/translation filters, and status dropdown form one **current range**. The table, Ctrl+A, search and replace, and web batches all use it. Check the count and range shown in the pager before applying a bulk action.

When the status dropdown is set to anything other than **All**, the left tree shows how many entries match next to each file and folder that contains that status; the rest turn grey. The background matches the main table: blue for Translated, Unconfirmed; green for Confirmed V; orange for Unsure X; red for Ignored I. **Translated** has no colour of its own, and **Untranslated** and **Pending** are white in light mode.

### 3.2 Editing rules

- The Source column is a snapshot and cannot be edited directly. When the source changes, create a new project and use **Tools → Import Translations → Import Translations from Another Project…** to bring back translations for review.
- The full translation pane supports right-click copy, cut, and paste. Select one line and use **Add Glossary Term** to create a term.
- Embedded newlines and backslashes are data. In a batch, `\n` is a reversible representation; the tool restores it when the result is pasted back. Do not merge or split entries yourself.
- Saving a new translation clears V and X so you review it again. I remains because it represents an intentional decision not to output.

### 3.3 What V/X/I do

| Mark | Meaning | Install/export | Next batch |
|---|---|---|---|
| V | Confirmed | Written | Skipped |
| X | Translate again | Not written | Selected again |
| I | Ignore | Not written; game keeps original | Skipped |
| No mark with translation | Translated but unconfirmed | Not written | Waiting for review |

## 4. Four translation methods

| Method | Best for | How text leaves the machine | Main benefit |
|---|---|---|---|
| Manual web batch | First-time users and careful review | You copy text to a web AI | Easiest to understand and fully user-controlled |
| CLI automatic translation | Users already signed into an official CLI | The tool invokes your selected CLI | Repeats batching, writing, and retries automatically |
| API automatic translation | Users with an API key from an OpenAI-compatible service such as DeepSeek | The tool sends each batch over HTTPS (or http to a local server) to the endpoint you set | No CLI to install; pay per use |
| Agent automatic translation | Users of Claude Code, Codex CLI, or another coding agent | The agent claims batches through a local endpoint | The agent can resume while the GUI keeps review and install authority |

All four methods share batch validation, glossary accumulation, and the rule that translations remain unconfirmed until you mark V. A project can have only one unfinished automatic job at a time.

### 4.1 CLI automatic translation (optional)

Click **Auto-translate (CLI/API)** on the main toolbar, or **Auto-translate (CLI/API)…** in the web batch window. Refresh detection, choose an official CLI that you installed and signed into yourself (Claude Code, Codex CLI, Grok Build, OpenCode, or Google Antigravity), then choose the current range or whole project, per-batch entry and character limits, and retry count.

CLI and API jobs allow 0–10 format retries after the first attempt (default 2). Under **After retries**, choose **Pause** (default), **Ask to reduce batch size**, or **Reduce automatically**. The limit drops to 80% of the entries actually sent. It halves if both latest replies returned at most half the entries and missing IDs were the only error. Explicit API truncation triggers the selected action immediately, with a 50% reduction if enabled. Smaller batches restart at the first unsaved entry and may cost more. The lower limit stays with this job across resumes. If the batch cannot shrink further, the job pauses with all remaining entries pending.

To retranslate flagged lines, select issues with Ctrl or Shift in Diagnostics and confirm **Mark for retranslation (X)**. Keep the resulting view open and choose **X in current view** in CLI, API, or Agent translation. Alternatively, select rows in the main table (Ctrl+A spans pages) and choose **Selected entries only**. Check the V count before confirming. Successful translation replaces the old text and clears V/X. Both modes exclude I.

API reconnect attempts are off by default. Set 0–10 attempts with a delay of 1–600 seconds (default 30). Resending after a disconnect or timeout may incur duplicate charges. You can pause or stop during the countdown. Resuming uses the job’s saved settings.

![「CLI 自動翻譯」(CLI Automatic Translation): confirm the backend, range, batch limits, and retries](../assets/06-cli-automatic.jpg)

Detection reads versions only; it does not send a translation request. The consent message lists the source text, prompt, and matching terms that will be sent, not the complete `.rpytrans` database. The project is temporarily read-only while running. A failed batch is never partially written. Sign-in, allowance, timeout, and network failures pause without pretending to skip entries. Progress is stored in `.rpytrans` and can resume; automatic translations still require manual review and V marks.

### 4.2 API automatic translation (optional)

Use the **Auto-translate (CLI/API)** window. DeepSeek is built in, and you can add other OpenAI-compatible services. You need an API key from that service. Your API account pays for usage.

1. Click **API endpoints…** at the top of the window and select DeepSeek on the left.
2. Paste your key and click **Save key**. The model is `deepseek-flash` by default.
3. For another service, click **Add endpoint**, enter the Base URL under **▶ Advanced settings**, then paste its key. Only https is allowed; http is allowed only for local addresses (127.0.0.1, [::1], localhost).
4. Go back to the **Auto-translate (CLI/API)** window, select the API row in the detection table, and click **Test connection**. It fetches the model list, then sends one tiny request that spends a few tokens.
5. Choose the range, batch limits, and retries, then click **Start auto-translation**.

You enter the key, and the tool stores it encrypted with Windows DPAPI for the current Windows user. The key is never written into the `.rpytrans` project. Another Windows account cannot decrypt it, and on another PC you will usually need to enter it again.

A confirmation window appears before every job. It shows the destination host, the model, and a token estimate. The estimate is only an estimate; the provider's bill is final. The **Spend cap for this job:** field below it is in tokens and is prefilled with 100000. The tool checks the cap before each batch is sent, so the last batch can push the total past the cap.

The tool shows tokens only, not money. Convert them with the provider's pricing page. A reasoning effort other than `none` turns on thinking mode. Thinking is billed as output tokens, cannot be estimated in advance, and can push usage far above the estimate.

**Pause** waits for the current batch to finish. When you resume, the tool asks for a new cap that is higher than the amount used. **Stop now** cancels the batch in progress; the provider may still bill that batch.

The other rules match the CLI route: a batch that fails validation is never partially written, the project is read-only while the job runs, and generated translations stay unconfirmed until you review them and mark V. The API route sends source text straight to the address you set. See the [Privacy and Network Notice](../PRIVACY.md).

### 4.3 Agent automatic translation (optional)

On first use, click **Install Agent Skill…** in the Agent window and approve installation into the Claude Code, Codex CLI, or OpenCode skill directory. Then click **Agent Auto-translate** on the main toolbar (or **Agent Auto-translate…** in the web batch window), confirm the project's source and target languages, choose the range, limits, and retries, and click **Create and Wait for Agent**. **Copy Task Prompt** uses the project's confirmed language direction.

![「Agent 自動翻譯」(Agent Automatic Translation): create a job and wait for the external agent to claim batches](../assets/07-agent-automatic.jpg)

The tool exposes pending batches, validates submissions, and reports progress through a local loopback endpoint. The agent cannot choose a game, change the range, mark V, or install a translation. Return to the GUI and review all results when the job finishes. Stopping a job invalidates unclaimed tokens; completed and validated translations remain.

## 5. Prompts, glossary, and diagnostics

### 5.1 Edit the prompt

Click **Edit Prompt** on the main toolbar (or **Edit Prompt…** in the web batch window) to choose the target language, inspect available variables, preview the rendered prompt, and save a project prompt. Common variables include `${source_language_name}`, `${source_language_code}`, `${target_language_name}`, `${target_language_code}`, `${target_style}`, and `${engine_format_rules}`.

![「編輯提示詞」(Edit Prompt): inspect variables, style instructions, and fixed format rules](../assets/08-edit-prompt.jpg)

**Save** changes only the current project. **Set as My Default** saves a per-language default on this computer. The fixed format section is required by the batch parser; keep the instructions about preserving control codes and one-to-one lines. Unknown variables prevent saving and batch generation.

### 5.2 Glossary and Mismatch

Open **Glossary…** from the toolbar to add, edit, delete, import, or export a UTF-8 TSV glossary. Glossary terms are embedded in `.rpytrans` and are not automatically shared between projects. Select one line in the full source or translation pane and use **Add Glossary Term** to prefill a pair.

![「術語」(Glossary): manage source terms, translations, and Mismatch results](../assets/09-glossary.jpg)

**Mismatch** finds entries whose source contains a glossary term but whose translation does not contain its required translation. It is a review warning: it does not rewrite text or block installation. Correct the translation, analyze again, and mark the reviewed row V.

### 5.3 Search, replace, and diagnostics

Use the context/source/translation filters at the top to narrow the current range. **Tools → Translation Diagnostics** checks format, untranslated coverage, and other warnings. Diagnostics are read-only; they do not change translations, marks, or game files.

## 6. Engine routing and input preparation

Use this table to choose a route, then pick that type in the create dialog: MTool, Translator++, and Flash SWF take a file; Unity/Ren'Py take the game root. A mismatched type is rejected.

| Source | Create project from | Basic output/install | Important boundary |
|---|---|---|---|
| Ren'Py | A folder containing `game/`, `.rpa`, or `.rpy` | Locale overlay, `.rpy`/`.rpa`, or Player Package | Source or built-in baseline changes create explicit conflicts |
| Unity/XUnity.AutoTranslator | A Unity folder containing `<Game>_Data` | XUAT dictionary and config | `*_Data` is read-only by default; missing runtime downloads require consent |
| Unity/Naninovel | A Unity IL2CPP x64 game whose text map is verified | `*_Data/StreamingAssets/aa` and required bridges | Direct mode is offered only after verification; first launch may build a cache |
| Unity Mono static patch | A folder with a verified Mono target | Protected target resource files | Advanced, writes `*_Data`, and requires consent plus a pristine backup |
| Translator++ `.trans` | A chosen `.trans` project file | A new `_translated.trans` file | Translator++ writes the game; the source `.trans` stays unchanged |
| MTool JSON | A chosen `ManualTransFile.json` | `<Game>_translated.json` | Only JSON values are changed; the source JSON stays unchanged |
| Flash SWF | The game's `.exe` or `.swf` | A translated copy with a name you choose | ActionScript 3 only; the original file stays unchanged |

### 6.1 Ren'Py

When creating a new locale, the selection list shows the detected languages of the original script and built-in translations before you choose. To use built-in English as the source text, choose the built-in English source option. Entries without an unambiguous, non-empty English match are omitted and counted in the creation summary. Installation still uses the original script's identifiers and string keys.

The tool can read loose or RPA sources and preserves an immutable built-in baseline. Installation creates a locale overlay and does not repack the original RPA. Replacing an existing loose locale requires explicit consent and a verified backup. If the source or identifier changes, create a new project with **File → Create Project from Game…**, then use **Tools → Import Translations → Import Translations from Another Project…** to bring back translations for review.

### 6.2 Unity/XUnity.AutoTranslator

The standard route writes a sidecar dictionary and the required `AutoTranslatorConfig.ini` changes, with a `.bak` backup. If BepInEx or XUnity is missing, the tool downloads pinned versions only after you confirm, and verifies their SHA-256. After the game produces an XUAT untranslated-text list, review it through **Tools → Import Translations → Import Untranslated Runtime Text (XUAT)…**. For missing Chinese glyphs, use the installation summary to choose the TTFLoader, MoeFont, or yozai route. A font failure does not erase a completed dictionary installation.

### 6.3 Naninovel and Unity Mono

Naninovel direct mode is used only for IL2CPP x64 games; other Naninovel games, such as Mono builds, get a general Unity/XUnity project and install as in 6.2. Direct mode validates bundles, catalogs, bridges, and fonts in staging before writing `*_Data/StreamingAssets/aa`. The first IL2CPP launch may take one or two minutes to build interop caches. Mono static patching rebuilds from a `.gmt-pristine` backup and verifies each replacement; unexpected content stops the operation.

### 6.4 Translator++ and MTool

For RPG Maker, Translator++ `.trans` is usually preferred because it preserves complete `data/*.json` fields. Consider MTool when a game heavily relies on runtime name replacement. Translator++ flow: create and save a `.trans` in Translator++ → translate here → export `_translated.trans` → in Translator++, use **Export Project → Export to Folder** to write the game. MTool flow: create a project → translate and mark V → use the toolbar export action. The source file is not overwritten by this tool in either route.

### 6.5 Flash SWF

Supported: ActionScript 3 `.swf` files and projector `.exe` files, which bundle the game with Flash Player. Not supported: ActionScript 1/2, encrypted or obfuscated files, and games whose `.exe` only loads other SWF files.

1. When you create the project, choose **Flash SWF** and then the game's `.exe` or `.swf`.
2. Translate, review, and mark the confirmed rows V.
3. Click **Export Translated SWF** on the toolbar, choose a file name, and save.
4. Open the exported copy and test it.

The export needs the original file, so keep it and do not change it. The tool never modifies it. Before you start, note that:

- Text drawn as images or shapes, and some fixed menu text, cannot be extracted and stays in the original language.
- Text that the game's code compares is marked I automatically. Translating it can break the game's logic; clear the mark only when you are sure.
- When the game's fonts lack characters, the tool adds glyphs from the bundled jf open 粉圓 (jf-openhuninn) font to the copy. Korean and some Simplified Chinese text uses Windows system fonts instead; rotated text is then not shown, and narrow text boxes may cut text off.
- Flash saves can depend on the file's path and name, so the translated copy may not find your old saves.

## 7. Install to your own game

Close the game before installing, back up saves and important settings, and read the installation summary. Only V entries are output; unconfirmed, X, and I entries keep the original text.

- Ren'Py writes the selected locale overlay and does not repack the original RPA.
- Standard Unity/XUAT normally writes only sidecars, configuration, and confirmed runtime dependencies, not `*_Data`.
- Naninovel direct mode and Mono static patching explicitly list `*_Data` writes and require confirmation each time.
- MTool shows **Export MTool JSON** rather than writing the game; Translator++ exports a new `.trans` and performs the game write itself.
- Flash SWF shows **Export Translated SWF** and saves a separate translated copy; the original file is not written.

Read the success summary and backup location before launching a short test. If a game update causes a baseline or hash mismatch, do not force an overwrite; recreate the project for the new version and import only translations you can re-confirm.

## 8. Create a Player Package

A Player Package is an output for other players and does not include the game. Test the translation in your own copy first:

1. Mark every entry you intend to share as V and test it in-game.
2. For a Ren'Py `.rpa` package, install first and launch once so Ren'Py compiles the generated `.rpy` files into `.rpyc`.
3. Use **Create Ren'Py Player Package** in the advanced installation area, or choose the full-runtime or dictionary-only package for the Unity route.
4. Share the output folder together with its notices and instructions. Existing output is never overwritten; duplicate names become `(2)`, `(3)`, and so on.

Confirm that you have the right to distribute the translation and support files. Do not put the game, a private `.rpytrans`, or the tool ZIP in the package.

## 9. Troubleshooting, privacy, and safety

**Updating to a new version.** The top right of the main window normally shows the current version. When there is a new one, a small exclamation mark appears next to it, and pointing at it shows the new version number. Click it to download, verify, and install the new version; the program then asks whether to close and open it. Before restarting, save your edits and let automatic translation finish. The program does not restart while an installation, packaging, or project creation is running; click the version number again when it is done. The new EXE is placed next to the old one, which is kept. Existing shortcuts still open the old version, so use the new EXE from now on. On first start the program asks whether to check automatically; change this under **Tools → Check for New Version at Startup**, or click the version number at any time to check manually.

**Windows shows Unknown Publisher.** The public EXE is unsigned. Download from the official Release again and verify the ZIP SHA-256; do not disable security features.

**The game has no translation.** Confirm that entries are V, the language direction and engine route are correct, then inspect the installation summary and BepInEx/game logs.

**The AI reply has the wrong number of lines.** Regenerate the same batch and ask for one translation line per source line. Do not combine multiple batches or remove the line breaks after the entry numbers.

**The font shows squares.** Follow the Unity installation summary for the root TTF, loader/AssetBundle, and 7-Zip. You can verify the dictionary installation first and then retry another font route.

**Installation is refused after a game update.** This is usually drift or a baseline mismatch. Keep the old project and backup, create a project for the new version, and import only translations you can review again.

There is no telemetry or account system. Checking for a new version at startup requires your consent; new versions, Unity runtime files, and fonts are downloaded only after explicit confirmation and are hash-verified. Whether text is sent through a web AI, CLI, API, or Agent depends on the service you choose. Use [GitHub Issues](https://github.com/johnex2x/Game-Mass-Translator/issues) for public reports after removing game content, private paths, and secrets; use the [private security channel](../SECURITY.md) for vulnerabilities.
