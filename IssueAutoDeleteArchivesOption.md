# Option for auto-deleting archives once game file is extracted

This Wiki page describes one of the three issues that our group analyzed and fixed - in this case, the issue is a small feature request to add a new option for automatically deleting leftover game archive files once they are extracted.

## Issue

https://github.com/hydralauncher/hydra/issues/2112

## Requirements

[lozengelover](https://github.com/lozengelover) mentions in the issue they opened (linked above) that they would like to have a feature for automatically deleting archive files once their content is extracted.

After a small discussion with one of the active contributors of the project, he reinforces that while a prompt asking whether the user would like to delete the archives appears upon extraction, this feature is still valuable to some users. They argue that the prompt can be missed, especially when downloading multiple games at once, and that the user can end up with a lot of junk in their storage.

lozengelover also mentions that for most users, keeping the archive files is mostly pointless.

Based on that conversation and our personal codebase investigation, we were able to infer the following:
- [ ] after extraction, a dialog appears prompting the user whether they would like to delete files
- [ ] there is currently an account-level user preference for whether users would like to extract files upon download automatically
- [ ] there is a per-download override that the user can change for the previous point (this setting appears on a dialog, defaults to the values in the user preference, and does not change the actual saved preference value - only for that specific download)
- [ ] (some) users would benefit from having a global option that automatically deletes archives, without being bothered by the prompt
- [ ] (for most users) archive files are mostly non-useful after initial extraction

And based on the previous assumption, we could derive the following requirements:
- [ ] there should be an account-level user preference that automatically deletes archives upon extraction
- [ ] this preference should work seamlessly with the other existing options (auto extract user setting and auto extract per-download override)

## Relevant source code files

`delete-archive.ts` - typescript module that contains existing logic for deleting archive files
 
`game-files-manager.ts` - typescript module that contains logic for extracting files, among others (not relevant for us)

`settings-context-downloads.tsx` - react component that contains the downloads setting subsection

`level.types.ts` - helper module that includes typescript types declarations to be used everywhere else

Some other, yet less relevant, pertinent source code files include:

`settings-behavior.tsx` - react component that seems to contain a settings panel, similar to `settings-context-downloads.tsx`, but containing all sections. Despite appearing to be legacy (0 usages across the project), it was identified that many of the most active project contributors were actively making changes to this file (alongside other more specific panels), and for that reason, we considered this component as well when making changes

`translation.json` - base user-facing text file. Defines text snippets that are used across the codebase. All languages available (internalization) default to this file when they don't have a specific translation key. Some other translations, which we were comfortable doing (PT-PT and PT-BR), were also considered when we added changes

## Design of the fix

The fix was quite straightforward - utility functions for deleting archives already existed, used by the already existing prompt dialog. 

As for adding the option in the settings, it was also fairly simple, as it relied mostly on already built components and we could simply copy most of what was already done.

Therefore, the scope of what was added can be considered an extension of what had already been built into the codebase and, for that reason, was quite easy to implement - almost like just wiring things up together.

However, one problem that we had was that, because of the way the application was built, the process that was previously triggering the deletion of archive files was not the main one, and therefore relied on an electron IPC event for inter-process communication. For our change, we would already be on the main process when we would be deleting the archives, and for that reason, we did not need to send the IPC event as a function parameter.

```mermaid
graph TD
    subgraph "Renderer Process"
        A["Settings UI panels"]
        B["Deletion Prompt Dialog"]
    end
    subgraph "Main Process"
        C["GameFilesManager"]
        D["deleteArchiveFile(file)"]
        E["deleteArchive(ipcEvent, file) — IPC wrapper function"]
    end
    subgraph "Shared Typescript Types"
        F["UserPreferences"]
    end
    A -- "saves <b>NEW SETTING</b>" --> F
    C -- "1. <b>READ SETTING VALUE</b>" --> F
    C -. "2. <b>NEW SETTING ON</b>:calls directly" .-> D
    C -- "2. <b>NEW SETTING OFF</b>:sends event to renderer" --> B
    B -- "3. <b>user confirms</b>: event back to main" --> E
    E -- "delegates to" --> D
    style A fill:#61dafb,stroke:#149eca,color:#000
    style B fill:#61dafb,stroke:#149eca,color:#000
    style D fill:#2ecc71,stroke:#1a9c54,color:#fff
    style E fill:#1a9c54,stroke:#117a3e,color:#fff
    style F fill:#3178c6,stroke:#235a9e,color:#fff
```

The following two screenshots resemble the before and after UI of the setting panel. It is visible that on the second one, a new "Delete downloaded archive files by default after extraction" option is available

<img width="890" height="496" alt="image" src="https://github.com/user-attachments/assets/bb85332d-82f0-41aa-b776-822c5bf810eb" />

<img width="916" height="540" alt="image" src="https://github.com/user-attachments/assets/12174269-110e-405c-bb36-121cefb12419" />


## Source code fix

In order to circumvent the problem described in the previous section, we made globally available (by exporting from the typescript module) a function that only required the information on the files to delete, while registering to the IPC handler a wrapped version of it that accepts the IPC event as a parameter, just like it was being done before. The decision to implement the change this way was mostly influenced by the remaining codebase functions regarding this matter, which follow a similar pattern.

Pull request diff:

https://github.com/hydralauncher/hydra/pull/2156/changes

Patch file:

[issue.patch](https://github.com/user-attachments/files/26857826/issue.patch)

As for verifying the actual behavior, we made a table of the expected behavior considering each scenario. We included the auto extract and per-download extraction settings as they also have an impact on the resulting behavior of the application. We then verified if the implemented changes led to the expected scenarios, which was confirmed.

| Auto Extract (User Setting) | Per-Download Extract Override | Auto Delete Archive (User Setting) | Result |
|---|---|---|---|
| ON | - | ON | Archive is extracted + deleted automatically |
| ON | - | OFF | Archive is extracted automatically, deletion prompt appears |
| ON | OFF (overwrites) | ON | No automatic extraction, but deletion is automatic once user extracts manually |
| ON | OFF (overwrites) | OFF | No automatic extraction, deletion prompt appears once user extracts manually |
| OFF | -  | ON | No automatic extraction, but deletion is automatic once user extracts manually |
| OFF | -  | OFF | No automatic extraction, deletion prompt appears once user extracts manually |
| OFF | ON (overwrites) | ON | Archive is extracted + deleted automatically |
| OFF | ON (overwrites) | OFF | Archive is extracted automatically, deletion prompt appears |

After those changes, we also included the PT-PT and PT-BR translations, which we were comfortable with.

## Fix submission

After the application behavior validation, a pull request containing the source code added and changed was opened at https://github.com/hydralauncher/hydra/pull/2156

It is currently open for review, and the description includes: 
- a reference to the original issue (https://github.com/hydralauncher/hydra/issues/2112)
- a description of what was added (a new user setting that includes the new auto delete archives behavior)
- all different behaviors that can happen regarding this feature, depending on user settings/choices, including a summary of what will happen with the new changes
- a small implementation note regarding the new wrapped function mentioned in **Source code fix** section

