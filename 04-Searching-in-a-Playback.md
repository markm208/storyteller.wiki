# Searching in Code Playbacks

One common criticism of video-based code tutorials is that they make it difficult to access and search through the code. **Code playbacks were designed to be fully searchable.**

### Search Bar
The **search bar** at the top of the playback window allows users to search both the **code** and **comments** for matches.

- When searching **comments**, only comments containing the search text will be displayed, while others are temporarily filtered out.
- When searching **code**, all matching instances will be highlighted.
- The search results remain active until the search is **cleared**.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/ef441f57-4165-4b4a-bbe5-3161faca2a41" />

## Controlling Search
To refine your search, you can use special prefixes:

- **Search only in comments:**
  ```
  comment:SEARCH_TEXT
  ```
- **Search only in code:**
  ```
  code:SEARCH_TEXT
  ```

## Tags
Some comments are assigned **tags** to help categorize them.

- For example, comments that contain images automatically receive the `image` tag.
- Authors can create **custom tags**, such as `all_tests_pass`, to organize their content.
- Clicking on a tag in a comment will filter the comment window to show **only** comments with that tag.
- You can also search for tagged comments using:
  ```
  tag:SEARCH_TEXT
  ```

## Searching with Selected Text
If a viewer wants to find comments related to specific **code** in the playback window:

1. **Select** the code.
2. **Right-click** to filter the comments to show only those that reference the selected code.

This feature is especially useful for quickly finding what the author had to say about a function or block of code.

Here is an example of highlighting code and filtering only the related comments:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/dee855bf-48c1-4269-964e-a064cb7f7062" />
<br/>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/650c4123-2d53-4db8-aa43-1b211d6b3bf6" />