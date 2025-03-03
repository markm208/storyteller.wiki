# How to View a Code Playback Video

[<img width="600" alt="image" src="https://github.com/user-attachments/assets/bc34c863-8652-47e7-a1b2-253247e00c7c" />](https://youtu.be/uYbHqCNjVDM)

[**How to View a Code Playback Video (8:40)**](https://youtu.be/uYbHqCNjVDM)

A code playback is displayed as a single web page. All one needs to view a playback is a browser. There is no need to install anything.

## Title and Description

Every playback has a **title** and a **description**. Upon loading, a **read time estimate** will appear next to the title for a few seconds. This helps the viewer gauge how long it will take to go through the playback. You can hover over the title at any time to see the read time estimate.

The **description** is always the first comment in the playback and sets the context for the code a viewer is about to see. The author may provide background on the problem being solved or describe the techniques demonstrated in the playback.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/46a48b4b-2046-49b4-826f-d233ea57639c" />

## Playback Window

This is the playback window.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/031e5fb2-33d8-487c-94ac-6b8966e46f3b" />

It contains:
- A **tab** for each file in the playback
- **Playback controls**
- **Developer information**
- **Search Bar**

A playback shows the evolution of code along with comments explaining how and why the code is changing over time. A developer can create a playback with a series of comments that tell the story of how their code evolved.

## Playback Controls

To start or stop a playback, use the **Play/Pause** button at the bottom right of the playback controls.

Playback **events** are animated one at a time. These include:
- **Text changes** (insertions and deletions)
- **File and directory operations** (adding, renaming, or removing files)

To move through a playback one comment at a time, use the **Step Forward** button at the bottom left.

Keyboard shortcuts are also available for navigation:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/fb77aab7-0e85-4bbe-b2de-50943cf3b62f" />

**Tip:** Storyteller can animate the insertion and deletion of every single character, but some viewers prefer to skip animations and focus only on the **state of the code at comment points**. This often allows for faster playback and a clearer focus on key changes.

## Developer Information

This section shows which developer was active when an event was recorded. Storyteller supports multiple developers working together in groups. Each active developer is shown here.

<img width="430" alt="image" src="https://github.com/user-attachments/assets/87d22562-2045-45b5-8212-9bba1a935935" /> <br/>
<img width="430" alt="image" src="https://github.com/user-attachments/assets/b64198c1-4c52-4310-93e9-dfdd5f298305" /> <br/>
<img width="430" alt="image" src="https://github.com/user-attachments/assets/6e8401e7-1226-4a50-becc-998d4b427d29" /> <br/>

**Tip:** Hover over the developer image for more information. Double-click the image to view additional details.

## Playback Progress

The **progress bar** shows how many events have been played and how many remain. The vertical bars (**pips**) represent comment points. By default, an animated playback will pause when a comment event is reached.

**Tip:** You can click anywhere on the progress bar to jump to that point in the playback.

## Playback Comments

<img width="600" alt="image" src="https://github.com/user-attachments/assets/34837886-ce0a-48d5-a70b-baf413968b96" />

On the **left-hand side** of the screen is the **comment area**. When creating a playback, authors can pause and add comments. When replayed, the comment will appear at the pause point.

When making a comment, the author can highlight code. The highlight will appear in the playback window when the comment is clicked.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/bccf5c9c-97cb-40c7-83ea-c6ea48552666" />

The image above shows a playback paused on a comment. The author has highlighted code (on **line 17**) while secondary highlights show related context (lines **14-25**). **Primary and secondary highlights help the viewer focus on key parts of the code.**

<img width="600" alt="image" src="https://github.com/user-attachments/assets/08f86055-fed7-49d5-9702-72a9d8dc9a0c" />

When moving between comments, **new code** is underlined in **green** (e.g., lines **49-52**). Additionally, each updated file will have a `*` marker next to its name in the **file tabs**.

Authors can create **rich comments** that include:
- **Text**
- **Hand-drawn images**
- **Screenshots**
- **Audio/video clips**
- ** Audio transcriptions of the comments**
- **Self-grading multiple-choice questions**
- **Tags** to describe code changes

**Tip:** Clicking on an image or video in a comment enlarges it.

A single pause point can contain multiple comments. These are stacked, and some may require scrolling to view. Each comment has a **comment counter**.

## State of the File System

<img width="600" alt="image" src="https://github.com/user-attachments/assets/565eb5e2-aa6f-4ccc-944c-950389327484" />

As a playback progresses, the **file system state** is displayed in the **File System tab**. This view updates each time a file is added, removed, renamed, or moved during the author's programming session.

A viewer can **download the code** at any point during a playback. Clicking the **'Download code at this point'** button will generate and download a **ZIP file** containing the current version of the code.
