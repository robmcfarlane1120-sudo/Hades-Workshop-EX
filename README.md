# Hades Workshop EX

I started making these changes to Hades Workshop while developing The Lost Chapters. I wanted the editor to remember my folders, let me jump through lists with two-key prefix search, and make field scripts easier to read and navigate. Most of all, I wanted a dark interface that was easier on the eyes. Those small quality-of-life changes grew into Hades Workshop EX, and I’m sharing it in case it makes other FFIX modders’ work a little easier.

An unofficial Windows x64 edition of [Hades Workshop 0.53 by Tirlititi](https://github.com/Tirlititi/Hades-Workshop/tree/f428246), with additions by Cheddarbung. Distributed under [GNU GPL v3](LICENSE).

[Windows build guide](docs/BUILD-WINDOWS.md) · [Changelog](CHANGELOG.md) · [Earlier feature inventory](docs/FEATURES-2026-11-15.md)

## Latest development build — 5 December 2026

These additions were checked against the current local development build. Some are still awaiting publication in the repository source or a downloadable release.

- **Go straight to a change.** Review Changes now has **Go to Change**, **Previous** and **Next**, plus a **Change N of M** indicator. Selecting a file jumps to its first changed section.
- **Correct dialogue IDs.** Fixed local Text ID / Universal ID handling so custom dialogue lines display, edit and export under their actual IDs instead of being looked up twice through language mappings.
- **Import item metadata.** Import supported explicit-ID `Items.csv` data, optional adjacent `ItemEffects.csv`, and names/help from `ItemMetadata.tsv`. Review additions and updates before applying selected items and their linked effects.
- **Reliable custom-item loading.** Item values and localized text stay attached to the file’s serialized IDs before sorting and merging, preventing mismatches when custom IDs are stored out of order.
- **Clearer enemy immunities.** The available-status list excludes immunities already selected and restores removed ones. Filtered rows retain their actual status IDs.
- **Browse for attack sequences.** The enemy attack **Animation Seq** field gains a `.seq` file picker that stores a normalized path relative to `FF9_Data`.
- **Import sequence links.** Import explicit battle/attack `SequenceFile` assignments from a BattlePatch file, with an old/new preview, duplicate handling and warnings for unmatched references or missing files.

## Interface and everyday use

- **Dark interface** with larger fonts, controls and lists. The field-dialogue list shows roughly twenty rows at once.
- **Two-key list search:** hold the first letter and tap the second to jump to a matching name in supported lists and dropdowns. Repeat to cycle through matches; numeric ID prefixes are ignored.
- Updated splash screen, application icon and HWEX branding, plus a transparent, click-through **Vivi mascot** that follows the active editor viewport outside the Enemies tab.
- Resizable export dialogs and a randomizer window that fits its largest tab.
- The title bar shows the active project filename and an asterisk when it has unsaved changes.
- Remembered game, project, import and export folders. Startup can reopen the remembered game and prefill the project picker; the project import remains visible for confirmation.
- Import another HWS project without replacing the current project’s save identity. Save Mod prefills the active path.
- Correct open/save picker modes, progress updates and default confirmation buttons.
- Preferences and session settings resolve consistently beside the executable.

### Automatic project backups

Successful **Save Mod** operations create timestamped copies under `Backups/Project Saves/<project name>` beside HWS EX. The latest ten matching copies are retained, numbered `v1.0`, `v1.1` and onward. Backup failures are reported separately from project-save success.

Backups capture the newly saved version; they are not an autosave of unsaved edits. Projects with the same filename share the same backup-history folder.

## Script editor

- Styled code editing with **syntax highlighting, line numbers, folding, indentation guides and automatic indentation**.
- Matching-brace, enclosing-block and recognized-variable highlighting.
- **Ctrl+F** to search the current function, **F3** for the next match and **Shift+F3** for the previous match, with wrapping and case matching.
- **Saved function labels:** right-click a function and choose **Rename Function**. The prompt starts with its current name or alias; the saved display label leaves the runtime function identity unchanged.
- A larger, independent **opcode reference window** with named commands sorted alphabetically before unknown numeric opcodes.
- Copy a complete call template with argument placeholders using **Ctrl+C** or the context menu. Double-click to insert it at the remembered caret on a suitable indented line.
- Function changes keep editor text aligned with its entries. Loading unchanged code into the styled editor does not make it require Parse.

Search covers the displayed function, and undo does not span function switches. Opcode templates provide a starting point; their placeholder arguments still need values appropriate to the script.

## Project workspaces and Review Changes

Use **Open Workspace** in Modifications Manager to access editable field scripts, battle scripts and localized field dialogue. Each saved Steam project gets its own workspace, separated by project/game path and language mode.

- **Add to Workspace** sends the selected field and linked dialogue, or a selected text block, directly from the editor.
- Generated instructions, opcode references and variable-allocation metadata help external editing.
- Pending external edits survive ordinary project synchronization instead of being silently overwritten.
- Review shows a coloured diff and detects competing changes made inside HWS.
- Selected edits are validated before application. Text additions are staged before scripts that refer to them, and newly introduced literal dialogue references are checked.
- Main-window shortcuts provide **Add to Workspace**, **Review Changes**, **Import Batch** and **Open Import Folder**.
- Mixed batch imports recognize supported `#HW` field, enemy, world and text formats. Import lists start unchecked and remember the last valid folder.

The review actions have separate purposes:

| Action | Result |
| --- | --- |
| **Parse** | Validate and apply the checked external changes to the open project. |
| **Export** | Export the current open project without applying pending external changes. |
| **Parse and Export** | Apply the checked valid changes, then export to the selected destination. |

**Save Mod is still required to save the HWS project.** Workspace script editing preserves existing entry/function structure; variable allocation and structural changes remain HWS authoring operations. Metadata describes the open project, not proof that changes have been saved or exported to the game.

## Dialogue and custom text blocks

- Create named custom Steam/Memoria dialogue blocks with explicit IDs and assign them to fields.
- Save custom blocks in HWS projects and export localized `.mes` files with their Memoria registrations.
- Prevent removal of a text block while a field still references it.
- Use **Add 10** and **Go to End** in field dialogue to create initialized entries or jump to the last line.
- Preserve interior empty language entries and allocate the first automatic ID correctly in an empty block.
- Bounded text reads and payload checks guard against truncated strings, missing control-tag terminators and invalid language payload sizes.

Choose custom IDs that do not conflict with other mods. EX-specific text blocks, function aliases and embedded previews extend the existing HWS format; preservation after saving them through stock HWS 0.53 has not been established.

## Field creation and asset management

Right-click a field for **Create New Field**, **Export Assets** or **Remove**.

- Choose a vanilla or custom donor, an unused field ID and the individual components to copy.
- Start from a **clean script template**, **copy the donor scripts**, or create an **empty script**. The clean template initializes basic player/control behavior and is parsed before creation completes; spawn positions, exits and story logic still need authoring.
- Select cameras, walkmesh, BGX/PNG backgrounds, scripts, SPS/lighting and MapConfigData where available.
- Copy background textures independently and check required asset dependencies during creation.
- Export selected visual assets for vanilla or custom fields through a staged selection dialog with overwrite confirmation.
- Import OBJ walkmeshes through a normal file picker that remembers the session path.
- Embed a custom PNG as a field’s editor preview in the HWS project.

**Normal Steam mod exports preserve field artwork.** Scripts and field registrations export separately; use **Fields → Export Assets** to update backgrounds, walkmeshes, textures, SPS and MapConfig lighting. The former “Export custom field scripts only” checkbox is no longer part of this workflow.

Custom fields, BGX/PNG export and OBJ walkmesh tools already existed in 0.53. EX adds the guided creation, selective export and preview workflows around them.

## Animated field previews

- Centered, buffered previews fit the available area proportionally, with guards for missing or invalid cameras.
- Separate **Play / Stop** and **Play SPS / Stop SPS** controls preview tile animation and background effects. Playback choices remain active while browsing fields during the session.
- Tile animation supports original **32-pixel Steam backgrounds** and supported **64-pixel Moguri backgrounds**, including animation timing, layering and blend behavior. Vanilla assets are used when Moguri is absent.
- Background SPS, ground effects and approximate rain use bundled reference tables. Character-attached effects are excluded.
- Unsupported tile data falls back to the regular HWS preview. Closing a tab or the app stops its preview timers.

This is an editor preview, not field-script execution. Effects from different story scenarios can appear together, and weather/placement can be approximate. Custom BGX and unsupported Moguri layout overrides retain the regular preview. Moguri assets come from the game installation and are not bundled with HWS EX.

## Spells, enemies and data reliability

- Enter a **custom casting name** from the spell editor. HWS EX reuses a matching title or an available slot in the existing title table, and reports when the supported slots are full.
- Select explicit numeric animation IDs, including large custom Memoria SFX IDs, without requiring the ID to appear in the standard list.
- Custom-battle export avoids duplicate background-map registrations.
- Large switch argument counts no longer wrap an eight-bit value.
- Editing one language preserves other languages’ script routes. Language-context flags are initialized to prevent stray branches/tags, and differently sized routes are padded correctly when saved.
- Field, battle and world-map local-variable metadata is written after the script payloads so it survives reloading.
- Command-mode merges preserve custom-field addition metadata.
- Dictionary registration updates check file I/O failures and support ordering message registrations before their field references.

Item metadata import uses a defined supported schema; it does not import shops, C# scripts or missing equipment-stat definitions. Imported effects can be shared by other items. Sequence-link import changes references only—it does not copy `.seq` files or import arbitrary BattlePatch rules.

## Building and publishing

See the [Windows build guide](docs/BUILD-WINDOWS.md) for the Visual Studio v143, wxWidgets and Autodesk FBX SDK dependencies.

- Configurable dependency paths and a Release x64 build using the separately installed FBX SDK.
- **`Publish-HWS.ps1 -StageOnly`** builds and checks the staged runtime dependencies without installing.
- **`Publish-HWS.ps1`** publishes with HWS EX closed, using locks, verified incoming copies and rollback support.
- Configuration, projects, workspaces and existing `ScriptAPI.txt` customizations are preserved during publishing.
- Runtime packaging includes the opcode reference and field-preview tables alongside the matching DLLs.

The current development source passed Release x64 build and dependency staging on 5 December 2026. That build check does not replace project round-trip or in-game testing.

## Credits and license

Hades Workshop EX is based on **Hades Workshop 0.53 by Tirlititi**, with modifications by **Cheddarbung**. The original project and its existing editing capabilities remain the foundation of this fork.

See [LICENSE](LICENSE), the [build guide’s dependency notices](docs/BUILD-WINDOWS.md) and the retained third-party notices in the source.
