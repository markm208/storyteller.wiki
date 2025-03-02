# Starting Storyteller

Storyteller tracks changes in a **single open directory**. Tracking can be turned on or off at any time.

![Storyteller Warning](https://github.com/user-attachments/assets/7a9cfa90-0711-46a9-97e3-dadf9be18e1d)

Whenever **VS Code** starts with the **Storyteller extension** but **no directory is open**, a warning message appears (as shown above). If the user does not wish to use Storyteller, they can simply dismiss the warning—no changes will be tracked.

**Tip:** Storyteller requires an **open directory** because it stores recorded changes in a special folder named `.storyteller` inside the open directory. To open a directory in **VS Code**, go to the **File** menu and select **`Open Folder...`**.

## Creating a New Project
To start a new Storyteller project:

1. **Create a new directory** on your file system—this will serve as the **Storyteller project directory**.
2. **Open the directory in VS Code** (`File -> Open Folder...`).
3. **Opening the directory alone does NOT start tracking**—you must manually start tracking.

![Storyteller Start Tracking](https://github.com/user-attachments/assets/30d0ca79-ed34-4ffb-971c-dd9af1a05c47)

### Start Tracking
There are two ways to **start tracking changes**:

1. **Click the "Start Storyteller" button** in the status bar (bottom left corner of VS Code). This button is available only if the extension is installed.

   ![Start Storyteller Button](https://github.com/user-attachments/assets/b6a0dba8-f160-4e2c-89d6-433603a269aa)

2. **Use the Command Palette:**
   - Open the **command palette** (`Ctrl/Cmd + Shift + P`).
   - Type: **`Storyteller: Start Tracking This Project`**.

   ![Command Palette Start Tracking](https://github.com/user-attachments/assets/fbbd7f14-c524-4b55-a0c7-f94d8056ba76)

### Developer Attribution
Once tracking starts, Storyteller attributes changes to **one or more developers**:

- The first time tracking begins, Storyteller will **prompt for the developer's name and email** (or press `Escape` to remain anonymous).
- All changes will be attributed to the **active developer**.
- Additional developers can be added at any time.

![Developer Attribution](https://github.com/user-attachments/assets/e3f802aa-5a2c-48b4-9156-be275a9aa78a)

**Begin writing code as usual**—Storyteller works in the background. It will create a **`.storyteller` directory** in the project folder to store all recorded changes.

**Important:** Do NOT modify files inside the `.storyteller` directory manually.

## Starting from an Existing Project
If a directory has been **previously tracked** by Storyteller, it will contain a `.storyteller` directory, similar to Git’s `.git` folder.

- When opening a directory in VS Code that contains `.storyteller`, **Storyteller automatically resumes tracking**.
- No need to log in again.
- If VS Code is restarted, it will automatically reopen the last used folder, ensuring continuous tracking.
- A **message will display** showing the currently active developer.

![Existing Project](https://github.com/user-attachments/assets/bbeffea6-800f-4033-8f5f-6d3d14f32660)

## Stop Tracking
Storyteller tracking can be stopped at any time:

1. **Open the command palette** (`Ctrl/Cmd + Shift + P`).
2. **Type:** `Storyteller: Stop Tracking This Project`.

![Stop Tracking](https://github.com/user-attachments/assets/4a7a24f8-59af-4a87-b332-86c09fa754b4)

- After stopping, **no new data will be recorded**.
- To **resume tracking**, use the **"Start Storyteller"** button or the **command palette** (`Storyteller: Start Tracking This Project`).
- Upon restarting, Storyteller will **reconcile** changes made while tracking was disabled.

**Tip:** To **delete all Storyteller history**, simply delete the `.storyteller` directory from the project folder.

## File Reconciliation
When starting up, Storyteller will **detect and reconcile** any changes made outside of VS Code:

- **New files/directories added outside VS Code** → Storyteller records them as a single event with a timestamp.
- **Existing files modified outside VS Code** → Storyteller runs a diff and records all changes in a single event.
- **Files/directories deleted outside VS Code** → Storyteller prompts the user:
  - **Restore deleted files** using recorded data.
  - **Ignore the deletion** and continue tracking normally.

This prevents **accidental deletions** and ensures consistency, even if changes occur outside of VS Code.