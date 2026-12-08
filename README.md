# OpennessLLM

OpennessLLM — консольный инструмент Windows для инженерной работы с TIA Portal
Openness с помощью LLM. Он инвентаризирует и выгружает инженерные объекты, ведёт
просматриваемый клон исходников ПЛК/HMI в файловой системе и применяет
согласованные изменения через явные шлюзы безопасности.

Текущая версия: `0.12.9`. Автор: `Zibitpnz`.

## Что делает

- инвентаризирует объекты ПЛК и HMI через TIA Portal Openness;
- выгружает исходники ПЛК и XML-представления для анализа;
- ведёт diff-совместимое рабочее пространство `CLONE_PROJECT` и guarded apply;
- выгружает и правит выбранные тексты HMI и геометрию экранов;
- импортирует HMI-таблицы тегов, текст-листы и экраны из XML, компилирует HMI-таргет;
- создаёт PLC-теги и импортирует таблицы PLC-тегов из XML;
- строит карты runtime-смещений для классических неоптимизированных Global и Instance DB;
- выполняет guarded чтение, снимки и явные opt-in записи PLC runtime;
- формирует машиночитаемые отчёты для LLM и автоматизации.

## Требования

- 64-битная Windows с Windows PowerShell;
- .NET Framework 4.x, включая 64-битный компилятор C# для `build.ps1`;
- локально установленный и лицензированный TIA Portal для команд Openness;
- членство в локальной группе Windows `Siemens TIA Openness`;
- доступ к соответствующей установке TIA Portal PublicAPI.

Репозиторий не содержит и не распространяет DLL Siemens, TIA Portal или
TIA-проект. Сборки PublicAPI находятся в локальной установке во время
выполнения. Инструмент в первую очередь развивается под TIA Portal V21, также
распознаёт раскладки V20 PublicAPI и проверен end-to-end на TIA Portal V18
Update 5 в реальном многодневном производственном проекте; также проверен на
TIA Portal V16. V18 и V16 работают через существующий legacy-путь PublicAPI без
дополнительной настройки.

## Безопасность

Команды чтения и инспекции отделены от команд записи. Потенциально опасные
действия используют dry-run, preflight-отчёты, явные флаги `--apply` и
дополнительные подтверждения. Перед подключением к production-проекту прочитайте
[`SAFETY_GATES_RU.md`](SAFETY_GATES_RU.md).

Автоматизация ПЛК и HMI может влиять на реальные механизмы. Проверяйте изменения
в офлайн-копии, делайте резервные копии, компилируйте в TIA Portal и соблюдайте
процедуры пусконаладки и функциональной безопасности площадки.

## Статус проекта

Инструмент активно развивается. Интерфейсы и генерируемые метаданные могут
меняться между версиями. Перед работой с новой сборкой запускайте self-test:

```powershell
.\OpennessLLM\run.cmd self-test --out .\OpennessLLM\out\self-test-current
```

Проверка версии:

```powershell
.\OpennessLLM\run.cmd version
.\OpennessLLM\run.cmd --version
```

## Документация

- [`LLM_START_HERE_RU.md`](LLM_START_HERE_RU.md) — стартовый протокол работы;
- [`COMMAND_REFERENCE_RU.md`](COMMAND_REFERENCE_RU.md) — подробный справочник CLI;
- [`WORKFLOWS_RU.md`](WORKFLOWS_RU.md) — практические сценарии;
- [`SAFETY_GATES_RU.md`](SAFETY_GATES_RU.md) — правила безопасности записи;
- [`INTERNALS_RU.md`](INTERNALS_RU.md) — архитектура и логика валидации;
- [`TROUBLESHOOTING_RU.md`](TROUBLESHOOTING_RU.md) — типовые сбои и восстановление;
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — как контрибьютить и тестировать;
- [`SECURITY.md`](SECURITY.md) — приватное сообщение об уязвимостях;
- [`CHANGELOG.md`](CHANGELOG.md) — история версий.

## Отказ от ответственности

Независимый проект, не связанный с Siemens, не одобренный и не спонсируемый ею.
Siemens, TIA Portal и связанные названия — товарные знаки соответствующих
владельцев; используются только для описания совместимости.

## Лицензия

OpennessLLM распространяется по [лицензии MIT](LICENSE).

## Сборка

Примеры предполагают, что текущий каталог — рабочее пространство, содержащее
клон репозитория в `OpennessLLM`. Обёртки `.cmd` работают и при блокировке
политики выполнения PowerShell.

```powershell
.\OpennessLLM\build.cmd
```

### Готовый бинарник

В [GitHub Releases](https://github.com/DMelnev/OpennessLLM/releases) публикуется
собранный `OpennessLLM.exe`. Он собран из этих исходников (`build.cmd`,
.NET Framework 4.x) и **не содержит** DLL Siemens. Для работы нужен локально
установленный TIA Portal с Openness PublicAPI: PublicAPI берётся из установки
TIA Portal, например `C:\Program Files\Siemens\Automation\Portal V18\PublicAPI\V18`,
и находится инструментом при запуске (или через `--api-dir`). TIA Portal,
лицензия и проект в поставку не входят; нужна Windows-группа
`Siemens TIA Openness`.

## Запуск

```powershell
.\OpennessLLM\run.cmd
```

Полезные опции:

```powershell
.\OpennessLLM\run.cmd tree --headless --max 1000
.\OpennessLLM\run.cmd inventory --headless
.\OpennessLLM\run.cmd export-xml --headless
.\OpennessLLM\run.cmd inspect --headless
```

Инициализация клона и работа с ним:

```cmd
.\OpennessLLM\run.cmd init-clone --attach --out .\CLONE_PROJECT
.\OpennessLLM\run.cmd check-clone --attach --out .\CLONE_PROJECT
.\OpennessLLM\run.cmd sync-clone --out .\CLONE_PROJECT
.\OpennessLLM\run.cmd apply-clone --attach --out .\CLONE_PROJECT --apply
```

Компиляция:

```cmd
.\OpennessLLM\run.cmd compile-block --attach --name FB_Openness_Test --apply
.\OpennessLLM\run.cmd compile-all --attach --apply
.\OpennessLLM\run.cmd hmi-compile --attach --hmi-target-path "HMI_1/HMI_RT_1" --apply
```

PLC-теги:

```cmd
.\OpennessLLM\run.cmd set-attribute --attach --target tag --name TagName --attribute LogicalAddress --value "%M10.0"
.\OpennessLLM\run.cmd plc-tag-create --attach --table "Default tag table" --name MyTag --data-type Bool --address "%M100.0"
.\OpennessLLM\run.cmd plc-tagtable-import --attach --in .\tagtables\Default_tag_table.xml --force --apply
```

HMI (теги, текст-листы, экраны, компиляция):

```cmd
.\OpennessLLM\run.cmd hmi-inventory --attach --hmi-target-path "HMI_1/HMI_RT_1" --out .\OpennessLLM\out\hmi-inventory
.\OpennessLLM\run.cmd hmi-export-xml --attach --hmi-target-path "HMI_1/HMI_RT_1" --out .\OpennessLLM\out\hmi-export --force
.\OpennessLLM\run.cmd hmi-screen-import --attach --hmi-target-path "HMI_1/HMI_RT_1" --in .\screen.xml --force --apply
.\OpennessLLM\run.cmd hmi-tagtable-import --attach --hmi-target-path "HMI_1/HMI_RT_1" --in .\tag-table.xml --force --apply
.\OpennessLLM\run.cmd hmi-textlist-import --attach --hmi-target-path "HMI_1/HMI_RT_1" --in .\text-list.xml --force --apply
```

PLC runtime (адрес `192.0.2.10` — только пример):

```cmd
.\OpennessLLM\run.cmd plc-runtime-map --in .\CLONE_PROJECT --out .\OpennessLLM\out\plc-runtime-map-current
.\OpennessLLM\run.cmd plc-runtime-read --host 192.0.2.10 --db DB_Test_Outputs --var Online --map .\CLONE_PROJECT\_runtime_maps
.\OpennessLLM\run.cmd plc-runtime-snapshot --host 192.0.2.10 --db DB_Test_Inputs --map .\CLONE_PROJECT\_runtime_maps --out .\CLONE_PROJECT\_runtime_snapshots
.\OpennessLLM\run.cmd plc-runtime-write --host 192.0.2.10 --db DB_Test_Outputs --var Output_1 --value true --map .\CLONE_PROJECT\_runtime_maps
```

`plc-runtime-write` — dry-run без `--apply` и `--i-know-this-writes-plc`; отвергает
read-only строки карты и небезопасные маски выходов выше 24 бит.

## Остальные подробности

Полные требования, ограничения, правила guarded apply, работа с clone sidecar,
экспорт документов, `block-info`, `plc-runtime-*` и другие сценарии описаны в
английской версии ниже и в [`COMMAND_REFERENCE_RU.md`](COMMAND_REFERENCE_RU.md).

---

# OpennessLLM (English)

OpennessLLM is a Windows command-line tool for LLM-assisted engineering with
TIA Portal Openness. It inventories and exports engineering objects, maintains a
reviewable filesystem clone of PLC/HMI sources, and applies approved changes
through explicit safety gates.

Current version: `0.12.9`. Created by `Zibitpnz`.

## What It Does

- inventories PLC and HMI objects through TIA Portal Openness;
- exports PLC source and XML representations for inspection;
- maintains a diffable `CLONE_PROJECT` workspace and guarded apply workflow;
- extracts and patches selected HMI texts and screen geometry;
- imports HMI tag tables, text lists and screens from XML and compiles the HMI target;
- creates PLC tags and imports PLC tag tables from XML;
- builds runtime offset maps for classic non-optimized Global and Instance DBs;
- provides guarded PLC runtime reads, snapshots, and explicit opt-in writes;
- produces machine-readable reports suitable for LLM and automation workflows.

## Requirements

- 64-bit Windows with Windows PowerShell;
- .NET Framework 4.x, including the 64-bit C# compiler used by `build.ps1`;
- a locally installed and licensed TIA Portal for commands that use Openness;
- membership in the local `Siemens TIA Openness` Windows group;
- access to the matching TIA Portal PublicAPI installation.

The repository does not contain or redistribute Siemens DLLs, TIA Portal, or a
TIA project. PublicAPI assemblies are discovered from the local installation at
runtime. The tool is primarily developed against TIA Portal V21 and also
recognizes the V20 PublicAPI layouts described in the changelog. It has also
been field-validated end-to-end against TIA Portal V18 Update 5 on a real
multi-week production engineering project (see the changelog's Unreleased
entry), and also validated on TIA Portal V16. V18 and V16 resolve via the
existing legacy PublicAPI paths with no extra configuration.

## Safety

Read and inspect commands are separated from write commands. Potentially
destructive actions use dry-run behavior, preflight reports, explicit `--apply`
flags, and additional confirmation flags where appropriate. Review
[`SAFETY_GATES_RU.md`](SAFETY_GATES_RU.md) before connecting the tool to a
production engineering project or controller.

PLC and HMI automation can affect real machinery. Validate generated changes in
an offline copy, keep project backups, compile in TIA Portal, and follow the
site's commissioning and functional-safety procedures.

## Project Status

The tool is under active development. Interfaces and generated metadata may
change between versions. Use the offline self-test before working with a new
build:

```powershell
.\OpennessLLM\run.cmd self-test --out .\OpennessLLM\out\self-test-current
```

Version commands:

```powershell
.\OpennessLLM\run.cmd version
.\OpennessLLM\run.cmd --version
```

## Documentation

- [`LLM_START_HERE_RU.md`](LLM_START_HERE_RU.md): model-neutral startup protocol;
- [`COMMAND_REFERENCE_RU.md`](COMMAND_REFERENCE_RU.md): detailed CLI reference;
- [`WORKFLOWS_RU.md`](WORKFLOWS_RU.md): practical operating workflows;
- [`SAFETY_GATES_RU.md`](SAFETY_GATES_RU.md): write-safety rules and gates;
- [`INTERNALS_RU.md`](INTERNALS_RU.md): architecture and validation logic;
- [`TROUBLESHOOTING_RU.md`](TROUBLESHOOTING_RU.md): common failures and recovery;
- [`CONTRIBUTING.md`](CONTRIBUTING.md): contribution and test workflow;
- [`SECURITY.md`](SECURITY.md): private vulnerability reporting guidance;
- [`CHANGELOG.md`](CHANGELOG.md): version history.

## Disclaimer

This independent project is not affiliated with, endorsed by, or sponsored by
Siemens. Siemens, TIA Portal, and related product names are trademarks of their
respective owners and are used only to describe compatibility.

## License

OpennessLLM is available under the [MIT License](LICENSE).

## Build

The examples below assume that the current directory is a workspace containing
the cloned repository in `OpennessLLM`. The `.cmd` wrappers also work when local
PowerShell execution policy blocks direct `.ps1` execution.

```powershell
.\OpennessLLM\build.cmd
```

### Prebuilt binary

A compiled `OpennessLLM.exe` is published in
[GitHub Releases](https://github.com/DMelnev/OpennessLLM/releases). It is built
from these sources (`build.cmd`, .NET Framework 4.x) and **does not include**
Siemens DLLs. It requires a locally installed TIA Portal with Openness
PublicAPI: PublicAPI is taken from the TIA Portal installation, for example
`C:\Program Files\Siemens\Automation\Portal V18\PublicAPI\V18`, and is discovered
at startup (or passed via `--api-dir`). TIA Portal, its license and the project
are not shipped; membership in the Windows `Siemens TIA Openness` group is
required.

## Run

```powershell
.\OpennessLLM\run.cmd
```

Useful options:

```powershell
.\OpennessLLM\run.cmd tree --headless --max 1000
.\OpennessLLM\run.cmd inventory --headless
.\OpennessLLM\run.cmd export-xml --headless
.\OpennessLLM\run.cmd inspect --headless
```

Initialize a filesystem clone under `CLONE_PROJECT`:

```cmd
.\OpennessLLM\run.cmd init-clone --attach --out .\CLONE_PROJECT
```

Check whether the current TIA project differs from `CLONE_PROJECT`:

```cmd
.\OpennessLLM\run.cmd check-clone --attach --out .\CLONE_PROJECT
```

For large projects, PLC clone/status commands can be focused on one software
path/name, and combined PLC/HMI status commands can be focused on one HMI
target:

```cmd
.\OpennessLLM\run.cmd init-clone --attach --out .\CLONE_PROJECT --software-path "PLC_1"
.\OpennessLLM\run.cmd status --attach --out .\CLONE_PROJECT --software-path "PLC_1" --hmi-target-path "HMI_1"
```

Accept the latest `check-clone` result into `CLONE_PROJECT`:

```cmd
.\OpennessLLM\run.cmd sync-clone --out .\CLONE_PROJECT
```

When `check-clone` reports blocks added directly in TIA Portal, `sync-clone`
accepts them into both the human CSV view and machine metadata, including
`SoftwarePath` in `plc-blocks.csv` and `_metadata\blocks.jsonl`.

Apply changed clone source files back into TIA Portal through External Sources:

```cmd
.\OpennessLLM\run.cmd apply-clone --attach --out .\CLONE_PROJECT
.\OpennessLLM\run.cmd apply-clone --attach --out .\CLONE_PROJECT --apply --save
```

`apply-clone` supports changed existing blocks, clone-only source files,
clone-side deletes, and renames inside the same block group. If a clone-only
block is placed in a new nested folder, the missing TIA block-group path is
created before the block is generated. Clone-side moves between block groups are
intentionally rejected: TIA Openness does not expose a safe public block move
API, and delete/recreate can break hidden links. Move blocks manually in TIA
Portal, then run `check-clone` and `sync-clone` to accept the project-side move
into the clone.

Instance DB metadata is tracked through the `InstanceOfName` column in
`plc-blocks.csv` and `clone-check-blocks.csv`. New `.db` files are classified as
`GlobalDB` or `InstanceDB` from their source text. `apply-clone` keeps Instance
DB handling conservative: the referenced FB must exist, changing
`InstanceOfName` is forbidden, and Instance DB blocks are applied after FB/FC/OB
sources.

Clone metadata also tracks `AutoNumber`, `NumberMode`, `NumberSpace`, selected
SDK attributes, and SHA-256 hashes of source files. `apply-clone` refuses to
write if a clone source file changed after the latest `check-clone`; run
`check-clone` again before applying.

`init-clone` and `sync-clone` also write machine-readable metadata under
`CLONE_PROJECT\_metadata`: `clone-manifest.json`, `blocks.jsonl`,
`groups.jsonl`, and `schema-version.txt`. The CSV files remain the convenient
human-readable view; `_metadata` is the versioned machine view for future
automation.

Fast PLC block lookup from the local clone metadata:

```cmd
.\OpennessLLM\run.cmd block-info --name 5_HM --out .\CLONE_PROJECT
.\OpennessLLM\run.cmd block-info --number 5 --number-space DB --out .\CLONE_PROJECT --json
```

`block-info` is local-only: it does not attach to TIA Portal and does not open a
project. It reads `CLONE_PROJECT\_metadata\blocks.jsonl`, `plc-blocks.csv`, and
`clone-check-blocks.csv`, so an LLM can resolve block names, numbers, groups,
clone filenames, and check status without searching through source files.

PLC runtime read/write from the live controller:

The address `192.0.2.10` and the DB/field names below are documentation-only
examples. Replace them with values from your own PLC project before running a
runtime command.

```cmd
.\OpennessLLM\run.cmd plc-runtime-map --in .\CLONE_PROJECT --out .\OpennessLLM\out\plc-runtime-map-current
.\OpennessLLM\run.cmd plc-runtime-read --host 192.0.2.10 --db DB_Test_Outputs --var Online --map .\CLONE_PROJECT\_runtime_maps
.\OpennessLLM\run.cmd plc-runtime-snapshot --host 192.0.2.10 --db DB_Test_Inputs --map .\CLONE_PROJECT\_runtime_maps --out .\CLONE_PROJECT\_runtime_snapshots
.\OpennessLLM\run.cmd plc-runtime-write --host 192.0.2.10 --db DB_Test_Outputs --var Output_1 --value true --map .\CLONE_PROJECT\_runtime_maps
```

`plc-runtime-map` mirrors CSV and Markdown maps into
`CLONE_PROJECT\_runtime_maps`. It maps classic non-optimized Global DB data
fields directly from `.db` sources found recursively under `CLONE_PROJECT\_root`
and Instance DB fields through their referenced FB declarations.
`plc-runtime-snapshot` writes read-only captures
under `CLONE_PROJECT\_runtime_snapshots\YYYYMMDD-HHMMSS` and records the actual
S7 read ranges used. `plc-runtime-write` is a dry-run unless both `--apply` and
`--i-know-this-writes-plc` are present. It refuses read-only map rows and rejects
unsafe output masks above 24 bits for the supported output modules.

`apply-clone` always runs a strict preflight first, including dry-runs. It writes
`apply-clone-preflight-summary.txt`, `apply-clone-preflight-plan.csv`,
`apply-clone-preflight-issues.csv`, and JSONL projections under `_metadata`.
If any preflight issue has severity `error`, `--apply` stops before the first
TIA write. On real `--apply`, the preflight also exports the live TIA source for
existing blocks that will be changed/renamed/deleted and compares it with
`CurrentSourceSha256` from the latest `check-clone`; if TIA changed after the
check, apply is refused.

For new clone-only blocks, an optional sidecar file can be placed next to the
source file:

```text
MyNewBlock.scl
MyNewBlock.scl.meta.json
```

Supported flat sidecar fields are `blockKind`, `numberMode`, `number`,
`autoNumber`, `programmingLanguage`, `name`, and `instanceOfName`. When a
sidecar exists, it wins over the filename numeric prefix. Without a sidecar,
the old shorthand still works: a numeric prefix on a clone-only filename means
"request this manual block number".

When the project is already open in TIA Portal, use `--attach`:

```cmd
.\OpennessLLM\run.cmd inventory --attach --out .\OpennessLLM\out\inventory-current
.\OpennessLLM\run.cmd export-xml --attach --out .\OpennessLLM\out\export-current --force
.\OpennessLLM\run.cmd inspect --attach
```

Generate readable PLC source files for selected blocks:

```cmd
.\OpennessLLM\run.cmd export-source --attach --name FB_Openness_Test --extension scl --out .\CLONE_PROJECT\source
.\OpennessLLM\run.cmd export-source --attach --name OB1 --extension awl --out .\CLONE_PROJECT\source
.\OpennessLLM\run.cmd export-source --attach --name DB_Main --extension db --out .\CLONE_PROJECT\source
```

Probe the SDK document export API for a selected block:

```cmd
.\OpennessLLM\run.cmd export-documents --attach --name FB_Openness_Test --out .\CLONE_PROJECT\documents
```

Create a filesystem copy of the PLC block group structure under
`CLONE_PROJECT\_root`:

```cmd
.\OpennessLLM\run.cmd clone-folders --attach --out .\CLONE_PROJECT
```

Writes are guarded. Without `--apply`, `set-attribute` is a dry-run:

```cmd
.\OpennessLLM\run.cmd set-attribute --attach --target block --name OB1 --attribute HeaderAuthor --value Codex
```

PLC source edits should go through the guarded clone workflow:

```cmd
.\OpennessLLM\run.cmd check-clone --attach --out .\CLONE_PROJECT
.\OpennessLLM\run.cmd apply-clone --attach --out .\CLONE_PROJECT --apply
```

Compile one PLC block and print recursive TIA compiler diagnostics:

```cmd
.\OpennessLLM\run.cmd compile-block --attach --name FB_Openness_Test --apply
```

Compile the broadest SDK-supported project/software scope:

```cmd
.\OpennessLLM\run.cmd compile-all --attach
.\OpennessLLM\run.cmd compile-all --attach --apply
.\OpennessLLM\run.cmd compile-all --attach --apply --save
```

Without `--apply`, `compile-all` is a dry-run and lists the compile targets. With
`--apply`, it first tries the broadest available compile target. If the TIA
Openness SDK does not expose a project-level compile provider, it falls back to
all compile-capable software targets, such as PLC software and HMI runtime
software. Compiler output includes nested message descriptions and paths, and
the command exits with an error when TIA reports compile errors.

Delete a PLC block:

```cmd
.\OpennessLLM\run.cmd delete-block --attach --name Openness --apply --save
```

If `--project` is omitted, the tool searches for a single `*.apXX` project file
near the current project folder. The Windows user that runs the tool must be a member of the local
`Siemens TIA Openness` group.

If needed, run this from an elevated PowerShell window:

```powershell
.\OpennessLLM\enable-openness-admin.ps1
```

Then sign out of Windows and sign back in.

If PowerShell script execution is disabled, use the `.cmd` wrappers instead:

```cmd
.\OpennessLLM\enable-openness-admin.cmd
.\OpennessLLM\run.cmd inventory --headless
```
