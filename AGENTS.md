# Tiny Notes

Smart watch quick notes with a home screen widget. An `ArcSwiper` holds two views: a composer (140 characters max, duplicates rejected) and an `ArcList` of notes with search. Tapping a note opens a sheet to edit, delete or set a reminder (1 hour, 1 day, 1 week through the reminder agent); the pin icon shows the note on the widget; swiping a row left asks to delete it. Notes persist in Preferences. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `ArcSwiper`/`ArcList`, `LazyForEach` over `NotesDataSource` |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`); hvigor model 6.0.0 |
| Kits | Form Kit (`FormExtensionAbility`, `formProvider.updateForm`), Background Tasks Kit (`reminderAgentManager`), ArkData (`preferences`), Sensor Service Kit (`vibrator`), Crypto Architecture Kit (random IDs), ArkUI |
| Widgets | `TinyNotes` (2*2, default) and `TinyNotesLarge` (2*3, 3*3, 4*4) in `profile/form_config.json`, static ArkTS cards with `FormLink` to `EntryAbility` |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.PUBLISH_AGENT_REMINDER` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/Index.ets | Main page: composer, list, search, detail sheet, pin and widget update, reminders |
| entry/src/main/ets/components/ | `NoteComposer`, `NoteListItem` (pan gesture delete), `NoteDetailSheet` (view, edit, delete, reminder modes) |
| entry/src/main/ets/data/NotesRepository.ets | Load, migrate, add, update, remove, pin; preferences key `notes` in store `myStore` |
| entry/src/main/ets/data/NotesDataSource.ets | `IDataSource` for `LazyForEach` |
| entry/src/main/ets/model/Note.ets | `Note` (id, text, createdAt, updatedAt, reminderIds) and normalization of older string notes |
| entry/src/main/ets/service/Reminders.ets | Timer reminders and cancel |
| entry/src/main/ets/entryformability/EntryFormAbility.ets | Widget lifecycle; stores form IDs (`formIds`) and pushes the pinned text |
| entry/src/main/ets/tinynotes/pages/ | Widget cards `TinyNotesCard`, `TinyNotesLargeCard` |
| entry/src/main/ets/constants/StorageKeys.ets | Preference keys and limits (`NOTE_MAX_LENGTH` 140, `NOTES_MAX_COUNT` 500) |

## How the widget gets its text

- Pinning writes `pinnedNoteText`/`pinnedNoteId` and calls `formProvider.updateForm` for every cached form ID; the card reads it through `@LocalStorageProp('text')`.
- The page loads the form ID cache once at start; a widget added while the app is open is updated only after a restart or by `onUpdateForm`.
- Reminders are delivered as notifications; the app never calls `notificationManager.requestEnableNotification`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Add the widget from the watch face widget picker to test pinning.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
