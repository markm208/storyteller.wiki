# Writing Good Playbacks

Here are some key principles for writing **effective and meaningful** playbacks.

## Understand Your Audience

The most important tip when creating a playback is to **think like someone new to the code**. Ask yourself:
- **Why did I develop the code this way?**
- **What does a maintainer need to know to understand and extend this code?**
- **How can I clearly explain my thought process?**

Use **metacognition** to explain not just **what** you did but **why** you did it.

### Define Your Target Audience
- Who will be watching this playback?
  - **Expert programmers** or **beginners**?
  - **Experienced** in the language or **new** to it?
  - **Familiar** with the system or seeing it for the first time?
- Focus on a **single audience** for each playback:
  - Put yourself in their shoes—what would you want to know?
  - If multiple audiences exist, consider making **separate playbacks** for each.
- Decide what your playback should showcase:
  - A **new feature**?
  - A **programming language concept**?
  - A **new algorithm**?
  - A **refactor**?
  - A **bug fix**?

Trying to **cover too much** can make a playback **confusing and overwhelming**.

## Playback Title and Description
Choose a **clear and descriptive title** to set expectations.

### Editing the Title
- Click the **pencil icon** next to the title to edit it.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9b8660a8-aaaf-425a-885a-dc162c1b2aee" />
<br/>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/faa53bf0-0882-4333-b224-6fd14f25182b" />

### Writing a Good Description
The **first comment** in a playback serves as the **description**. Click the **edit button** to update it.

A strong description should:
- Explain **what the viewer will learn** from this playback.
- Provide **context and background information** before showing the implementation.
- Avoid referencing **specific code**—use comments for that.
- Conclude with a **brief summary** of the program.

## Making Effective Comments
### What to Comment On
- **Focus on interesting or non-obvious parts** of the code.
- **Skip unnecessary explanations**—not everything needs a comment.
- **Consider your audience**:
  - **Experts** need less basic explanation.
  - **Beginners** may need more guidance.

### Organizing Comments
- **Minimize pause points**:
  - **Group related changes** into a single pause point instead of pausing for every small change.
  - This provides better context without excessive navigation.
- **Keep comments concise**:
  - **Short, focused comments** work best.
  - Use multiple small **paragraphs** instead of long blocks of text.
  - **Stack multiple comments** at the same pause point if necessary.
- **Highlight relevant code**:
  - The viewer's focus should be on **highlighted code** and its associated comment.
  - You can highlight **multiple sections at once** for better clarity.

### Enhancing Comments
- **Use images whenever possible**:
  - Link **screenshots** to your code.
  - Show program output alongside code explanations.
  - **Draw annotations** on screenshots to highlight key points.
  - Prefer **multiple images** over long text descriptions.
- **Use video comments** for complex explanations.
- **Use foreshadowing**:
  - Before implementing a function, **preview what it will do**.
  - Before moving to a different file, **signal the transition**.

### Refining Your Playback
- **Review your playback multiple times**:
  - Your **first pass** will catch the basics.
  - A **second and third pass** will improve clarity and depth.
  - **Edit existing comments** to refine explanations.
  - Take breaks before reviewing—fresh eyes catch more improvements.
- **Focus on key moments**:
  - **Pause and comment** at points where the code is successfully compiled or executed.

## Writing Code for Playbacks
- **It is ok to practice writing the code first, then record it**:
  - Sometimes I write a program and test it first without Storyteller and then I recreate it step-by-step while making the playback.
  - The **order of development** is more important than showing **the order of every keystroke**. Use copy and paste from your practice code.
- **Avoid code comments inside the code**:
  - Normally, inline code comments are helpful, but in playbacks, they are **redundant**.
  - Instead, use **playback comments** to explain key parts.
- **Write playback comments as you code**:
  - Don’t wait until the end—capture thoughts while they are **fresh**.

## Helping Viewers Navigate Playbacks
- **Remind your audience** that they can **skip animations** if they prefer.
  - Some viewers like to see **character-by-character playback**.
  - Others may prefer to **jump between comment points**.
- **The playback highlights recent changes**, so skipping animations won’t lose important context.
