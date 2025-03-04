## Ignoring Files

By default, Storyteller **tracks all changes** within the **topmost open directory** (the **Storyteller project directory**). However, some files may not need tracking—such as **compiled binaries** or **large log files**.

To specify files and directories to **ignore**, create a file named **`st-ignore.json`** inside the **Storyteller project directory**. This file allows users to:
- Ignore **specific file extensions**
- Ignore **specific file names**
- Ignore **entire directories**

## `st-ignore.json`

The `st-ignore.json` file functions **similarly** to Git’s `.gitignore` but uses a **different syntax**. It is a **JSON file** with the following structure:

```json
{
    "ignoredFileExtensions": [".obj", ".o"],
    "ignoredFiles": ["server.log", "sales.db"],
    "ignoredDirectories": ["/bin", "/tests/docs", "/.git"]
}
```

**Tip:** Always include all three properties (`ignoredFileExtensions`, `ignoredFiles`, and `ignoredDirectories`), even if you are not using them. Use an **empty JSON array** (`[]`) for unused properties.

## `ignoredFileExtensions`

- This property specifies an **array of file extensions** to ignore.
- **Dots (`.`) in file extensions are required**.
- Files with these extensions **will not be tracked**.
- Useful for **compiler-generated** files such as object files (`.o`) or bytecode files (`.class`).

## `ignoredFiles`

- This property specifies an **array of exact file names** to ignore.
- **Only the file name** should be included (**not the path**).
- If a file with this name appears **anywhere in the project directory**, it will be ignored.

**Tip:** The `st-ignore.json` file itself is **always ignored**, so there is no need to include it in `ignoredFiles`.

## `ignoredDirectories`

- This property specifies an **array of directories** to ignore.
- **All files and subdirectories** inside these directories will be ignored.
- Paths must be **relative to the Storyteller project directory**.
- **Entries must start with a leading `/`**.

### Example:
If the **Storyteller project directory** is located at:
```
/users/markm/my-code
```

A rule like:
```
"ignoredDirectories": ["/bin"]
```
will ignore **all changes inside**:
```
/users/markm/my-code/bin
```
and its subdirectories.

**Tip:** The hidden directory `.storyteller` is **always ignored**.