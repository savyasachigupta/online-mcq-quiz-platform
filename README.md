# QuizSprint: An Online MCQ Quiz Platform

QuizSprint is a fast, responsive, **client-side** MCQ quiz platform. Choose a category and difficulty, take a timed quiz, and see your score and a full answer review instantly. It is built with plain **HTML5, CSS3 and vanilla JavaScript (ES6)**. There is no backend, no database and no external library.

> B.Tech (Computer Science & Engineering, Cyber Security) final project, GLA University, Greater Noida.

## Features

- **Six categories:** Web Development, Java Programming, Python, Data Structures, Cybersecurity and General Knowledge
- **Three difficulty levels:** Easy, Medium and Hard, with a live summary bar as you choose
- **Timed quiz:** a 10-minute countdown that submits the quiz automatically at `00:00`
- **Quiz navigation:** Previous / Next buttons and a clickable question navigator showing Answered, Current and Unanswered questions
- **Instant results:** score, correct / incorrect counts, accuracy, time used, and performance and speed ratings
- **Answer review:** colour-coded cards that show your answer and the correct one
- **Leaderboard:** your latest score ranked against benchmark players, with gold, silver and bronze styling
- **Login (UI-level):** validates the form, shows your name in the navbar with a **Logout** option, or continue as a guest
- **Safe rendering:** question text is HTML-escaped, so tags like `<a>` and `<ul>` display as text
- **Responsive design:** works from mobile to desktop

## Pages

| Page | Purpose |
|---|---|
| `index.html` | Landing page with hero section, stats, feature cards and a live MCQ preview |
| `login.html` | Login form with validation, or **Start as Guest** |
| `categories.html` | Pick a category and difficulty |
| `instructions.html` | Quiz details and rules, read from your saved selection |
| `quiz.html` | Timed MCQ interface with progress bar and question navigator |
| `result.html` | Score, performance summary and answer review |
| `leaderboard.html` | Rankings with your current rank card |

## Tech Stack

| Layer | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, Grid, Flexbox, media queries) |
| Logic | Vanilla JavaScript (ES6) |
| Storage | Browser `localStorage` (Web Storage API) |
| Tools | VS Code, Live Server, Git, browser DevTools |

## Project Structure

```
QuizSprint/
├── index.html
├── login.html
├── categories.html
├── instructions.html
├── quiz.html
├── result.html
├── leaderboard.html
├── css/
│   └── style.css
└── js/
    └── script.js
```

## Getting Started

No installation, build step or package manager is needed.

1. **Clone or download** this repository:
   ```bash
   git clone <repository-url>
   ```
2. **Open the folder** in VS Code.
3. Right-click `index.html` and choose **Open with Live Server** (or simply double-click `index.html` to open it in your browser).

Any modern browser works (Chrome, Edge, Firefox, Safari).

## How It Works

```
Landing → Login / Guest → Choose category & difficulty → Instructions
        → Quiz (10:00 countdown) → Result & review → Leaderboard
```

- **Scoring:** 5 questions per quiz, 10 points each, maximum **50**
- **Question bank:** 30 questions (5 per category), stored in `js/script.js`
- **Submission:** the same routine handles both the Submit button and the timer reaching `00:00`

### Data stored in `localStorage`

| Key | Contents |
|---|---|
| `quizUser` | Display name taken from the e-mail address (the part before `@`) |
| `quizCategory` | Selected category |
| `quizDifficulty` | Selected difficulty |
| `lastScore` | Score of the latest attempt |
| `correctAnswers` / `wrongAnswers` | Counts for the latest attempt |
| `totalQuestions` | Number of questions in the quiz |
| `timeSpent` | Time taken, in seconds |
| `quizReview` | JSON array used to build the answer review |

To reset everything, run `localStorage.clear()` in the browser console.

## Responsive Breakpoints

The stylesheet adapts the layout at `950px`, `850px`, `800px`, `750px`, `700px`, `600px` and `550px`.

## Limitations

- There is no backend, so login is UI-level only. No password is verified or stored.
- Data lives in one browser. Clearing site data resets your results.
- The leaderboard compares your score with fixed benchmark players, not real users.
- The question bank is small (30 questions).

## Future Scope

- Backend and database for real authentication and a shared leaderboard
- Larger question bank with randomisation and per-difficulty question sets
- Admin page to add or import questions
- Multi-select questions, negative marking and explanations
- Progress dashboard with charts of past attempts
- Accessibility improvements and a dark theme
- Automated tests

## Author

**Savyasachi Gupta**
B.Tech in Computer Science & Engineering (Specialization in Cyber Security), GLA University, Greater Noida

Project Guide: Prof. Gautam Mukherjee, Department of Computer Science & Engineering
