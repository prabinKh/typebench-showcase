# TypeBench

**Learn it by typing it.** TypeBench is a typing trainer for people who study code and exams. You type solved algorithms, exam answers or your own notes, then type them again with words hidden until you can do it from memory.

![TypeBench home page](images/01-home.png)

**Contents:** [Why use it](#why-use-it) · [How to study with it](#how-to-study-with-it) · [Features](#features) · [Admin area](#admin-area) · [Architecture](#architecture) · [Import format](#import-format) · [Known limits](#known-limits)

## Why use it

| If you are | TypeBench helps you |
|---|---|
| Preparing for coding interviews | Write common algorithms without looking them up, in Python, C, C++, Java or Rust |
| Studying for exams | Turn notes into questions and practice the exact wording of your answers |
| Learning a new language | Get used to its symbols, indentation and patterns by typing real programs |
| Teaching a class or group | Publish your own question tasks and see how many learners finish them |
| Trying to type code faster | Find the keys that slow you down and drill only those |

Three things make it different from an ordinary typing test:

1. **You practice what you need to know**, not random words.
2. **It hides more as you improve.** You go from copying, to filling gaps, to typing from memory.
3. **It brings things back.** Work you got wrong returns the next day. Work you know waits longer.

You can start without an account.

> This repository shows what TypeBench does and how it is built. The source code is private.

## How to study with it

1. **Pick something.** Choose an algorithm, a task, or import your own notes.
2. **Type it in full** to learn the shape of the answer.
3. **Switch Recall to Fade 40%.** Some of the words blur, so you have to remember them.
4. **Switch Recall to Blind** and type it from memory. Hold **Peek** if you get stuck.
5. **Open Review each day** and clear what is due.

A few minutes each day works better than one long session. The Streaks page tracks your daily goal.

## Features

### Algorithms
1,290 questions in 8 tracks, from arrays to dynamic programming. Finish a question with no mistakes left and the next one opens. You can also add your own tracks and questions.

**Type answers in** switches the language. The first 3 questions of every track have answers in Python, C, C++, Java and Rust. The others use their original language, mostly C++, for now.

![Algorithm tracks with the answer language picker](images/02-algorithms.png)

### Typing code
Your speed, accuracy and errors update as you type. Indentation is filled in for you, and colors follow the syntax.

![Typing a Python answer](images/03-typing-code.png)

### Running your code
Finish without mistakes and run the program in your browser. TypeBench compares the output with the expected result. This works for Python, JavaScript and TypeScript. For other languages it shows the expected output.

![Program output matching the expected result](images/04-run-code.png)

### Recall levels
**Full** shows everything, **Fade 40%** blurs some of the words, and **Blind** hides the text.

![Fade 40% recall with blurred words](images/05-recall.png)

### Exam answers
Questions stay on screen while you type each answer. Share a set with one link.

![Typing exam answers](images/06-exam-answers.png)

### Results
Each run shows your speed over time, accuracy, rhythm and weak keys, and when you will see it again. Start a drill made from the keys you missed.

![Results after a run](images/07-results.png)

### Review
Anything finished below 90% accuracy, or with mistakes left in, comes back after 1 day. Runs at 97% or better wait 3, 7, 14 and then 30 days.

![Review page with items due](images/08-review.png)

### Tasks
Questions published by your admins, with search, categories and a record of what you have finished.

![Tasks page](images/09-tasks.png)

### Your own text
Paste code, questions or plain text, upload a `.json`, `.txt` or `.md` file, or import a file from GitHub. The page shows an example file next to what it becomes. See [Import format](#import-format).

![Import page with an example file](images/10-import.png)

### Live race
Race whoever is online on the same text, or open a private room and send friends the code.

![Two people racing](images/11-race.png)

### Streaks
Your current streak, daily goal, 16 weeks of practice and recent speed.

![Streaks page](images/12-streaks.png)

### Themes, fonts and phones
Press **T** in the header to choose from 4 themes, 12 typing fonts, 4 text sizes and 4 cursor styles.

![Appearance settings](images/13-appearance.png)

| Paper | Nord | Tokyo |
|---|---|---|
| ![Paper theme](images/theme-paper.png) | ![Nord theme](images/theme-nord.png) | ![Tokyo theme](images/theme-tokyo.png) |

| Home on a phone | Algorithms on a phone | Tasks on a phone |
|---|---|---|
| ![Home on a phone](images/phone-home.png) | ![Algorithms on a phone](images/phone-algorithms.png) | ![Tasks on a phone](images/phone-tasks.png) |

### Accounts
Sign in to keep your history, progress, settings and half-finished typing on any device.

![Sign in window](images/14-account.png)

## Admin area

Admins run the whole website from their own area, without touching code.

**Overview** shows activity, learners and the most finished tasks.

![Admin overview](images/15-admin-overview.png)

**Tasks:** create, edit, publish, archive, delete, import and export.

![Admin tasks](images/16-admin-tasks.png)

**Algorithm questions:** change any question and its answer in each language, add new ones, or delete and restore them.

![Editing a Rust answer](images/17-admin-answers.png)

**Page text:** change the headings and descriptions on the website.

![Editing page text](images/18-admin-text.png)

**Fonts:** choose the website's heading and body fonts.

![Choosing website fonts](images/19-admin-fonts.png)

**Users:** give or remove admin access, and disable accounts.

![Managing users](images/20-admin-users.png)

There is also a separate **Django admin** for looking at the raw database.

![Django admin](images/21-django-admin.png)

## Architecture

The browser only talks to the Node server. Node serves the website, runs the live races and passes every `/api` request to Django, which owns the database.

```mermaid
flowchart TB
    UI["<b>React app</b><br/>typing, results, admin area"]
    Run["<b>Code runner</b><br/>Python and JavaScript, in the browser"]
    Static["<b>Website files</b>"]
    Proxy["<b>API proxy</b>"]
    Race["<b>Race rooms</b><br/>kept in memory"]
    API["<b>Django REST API</b>"]
    Admin["<b>Django admin</b>"]
    GitHub["<b>GitHub</b>"]
    DB[("<b>SQLite</b>")]

    subgraph Browser
        Run
        UI
    end
    subgraph Node["Node server"]
        Static
        Proxy
        Race
    end
    subgraph Backend["Django backend"]
        API
        Admin
    end

    UI -->|"run code"| Run
    UI -->|"pages"| Static
    UI -->|"/api"| Proxy
    UI <-->|"/ws/race"| Race
    Proxy --> API
    API --> DB
    Admin --> DB
    API -->|"import files"| GitHub
```

### What happens when you finish a run

```mermaid
sequenceDiagram
    actor You
    participant App as React app
    participant Node as Node server
    participant Django
    participant DB as SQLite

    You->>App: Type the last character
    App->>App: Work out speed, accuracy and next review date
    App-->>You: Show the result
    App->>Node: Send the result to /api/workspace
    Node->>Django: Pass it on
    Django->>DB: Save the run, streak and progress
    You->>App: Run Code
    App->>App: Run it in the browser and compare the output
```

### Data model

```mermaid
erDiagram
    AccountUser ||--o{ AuthToken : "signs in with"
    AccountUser |o--o| WorkspaceProfile : owns
    AccountUser |o--o{ QuestionTask : writes
    WorkspaceProfile ||--o{ SnippetItem : contains
    WorkspaceProfile ||--o{ TypingSessionRecord : records
    WorkspaceProfile ||--o{ CustomDsaProblem : adds
    WorkspaceProfile ||--o{ TaskProgress : tracks
    QuestionTask ||--o{ TaskProgress : has
    SnippetItem |o--o{ TypingSessionRecord : "practiced in"
```

A guest gets a workspace without an account. `SharedDeck` (share links), `SiteText` (edited page text and fonts) and `CurriculumEdit` (edited algorithm questions) stand alone. The built-in questions live in the code, and admin edits are applied on top, so an original can always be restored.

### Built with

| Part | Tools |
|---|---|
| Website | React 19, TypeScript, Vite 8, Tailwind CSS 4 |
| Web server and races | Node.js, Express, `ws` |
| API and database | Python, Django 5.2, Django REST Framework, SQLite |
| Running code | Web Worker for JavaScript and TypeScript, Pyodide for Python |
| Hosting | Docker Compose, GitHub Actions |

## Import format

A code problem. Only `code` is required:

```json
{
  "title": "Sum of a list",
  "language": "Python",
  "question": "Add up every number in the list.",
  "code": "nums = [2, 4, 6]\nprint(sum(nums))",
  "expectedOutput": "12"
}
```

A set of questions:

```json
[
  {
    "question": "What is a primary key?",
    "answer": "A column that uniquely identifies each row in a table."
  }
]
```

A notes file (`.txt` or `.md`). Notes without `Q:` and `A:` lines are typed as normal text:

```text
Q: What is a primary key?
A: A column that uniquely identifies each row in a table.
```

## Known limits

- Only 24 of the 1,290 algorithm questions have answers in all five languages so far.
- Work done as a guest does not move into an account when you sign in.
- C, C++, Java, Rust and other compiled answers cannot be run in the browser.
- Race rooms are kept in memory, so restarting the server ends them.
- The Free and Pro plans are only a page. No payments are built in.

## Credits

The algorithm questions were collected from these repositories:
[Priyanshu-Ganatra](https://github.com/Priyanshu-Ganatra/Leetcode-Codestudio-And-DSA-problems),
[shubhanshurav](https://github.com/shubhanshurav/Interview-Preparation-Notes),
[withaarzoo](https://github.com/withaarzoo/LeetCode-Solutions),
[KartikKarakoti](https://github.com/KartikKarakoti/LeetCode_Daily_Question_2026) and
[Yashmenaria1](https://github.com/Yashmenaria1/Leetcode_daily_solutions).

Screenshots use made-up accounts and practice data.
