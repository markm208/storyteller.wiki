## Adding Files and Directories

Files and directories can be added **anywhere** in the **Storyteller project directory**. When Storyteller is **active**, it records these file system events and **replays them** during a playback to show when they occurred.

### Tracking New Files
- A file created using **File -> New File** or `Ctrl/Cmd + N` **is NOT automatically tracked**.
- It must be **saved** in the Storyteller project directory (`Ctrl/Cmd + S`) before it is tracked.
- Once saved, Storyteller begins **tracking all changes** to the file.

**Tip:** It is best to use **VS Code’s file explorer** to create new files and directories rather than the **File menu**.

## Moving, Renaming, and Deleting Files and Directories

Storyteller tracks:
- **Moving files and directories**
- **Renaming files and directories**
- **Deleting files and directories**

Each operation is recorded as an **event** and will be displayed during a **playback**.

**Tip:** The **current state of the file system** is always available for reference during playback.
