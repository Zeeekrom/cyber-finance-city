# Cyber Finance City

**English** · [简体中文](README.zh-CN.md)

Cyber Finance City turns practice questions from a finance course into a 3D city you can walk through: eight robots each ask one question, and an AI tutor is there at any time. **Finished bachelor's graduation project**, Software Engineering, 2026.

**In 30 seconds**

| | |
|---|---|
| **Problem** | Finance is mostly taught through lectures, and many students find it abstract. The teaching tools I looked at tended to do one thing well: a good-looking 3D scene with little to do in it, or an AI chatbot that did not know the course. |
| **What it is** | A round is a walk through a city block to find eight robots, each with one four-option question. A wrong answer gets feedback and another try, and the round ends with a score. Pressing E opens the AI tutor for questions in your own words. |
| **Key choice** | The quiz and the scoring use no model and no network. The AI only explains and cannot change a score. It answers from the course's own question bank first and ends with the chapter and question number, so the answer can be checked. |
| **Results** | 115 questions in the bank, 8 drawn at random each round. All 26 written test cases passed; 50 tutor calls in a row had no failures and averaged 10 seconds. A reduced VR build runs on a Pico headset. |
| **My part** | The learning design, question tables, random draw, scoring and results, tutor interface, backend service and tests. The city scene and the dialogue box are marketplace assets, and I modified the dialogue box for the quiz; the VR build started from the headset maker's official sample. |
| **Limits** | Only the functions were tested; this version was not used to measure whether students learn more. Reworded or long questions are sometimes matched poorly, and the tutor can be wrong. The VR build is a reduced demonstration. The game and the question bank are in Chinese. |
| **Tools** | Unreal Engine 5 (Blueprint) · Python (FastAPI) · GLM-4 · Pico headset |

<table>
<tr>
<td><a href="https://zeeekrom.github.io/cyber-finance-city/film/"><img src="film/preview.jpg" alt="Play System Scan, an 84-second narrated walkthrough of Cyber Finance City" width="520"></a></td>
<td><a href="media/poster.en.jpg"><img src="media/poster.en.jpg" alt="Cyber Finance City one-page poster" width="207"></a></td>
</tr>
<tr>
<td align="center"><a href="https://zeeekrom.github.io/cyber-finance-city/film/">Narrated film, 84 seconds (synthetic voice)</a></td>
<td align="center"><a href="media/poster.en.jpg">One-page poster</a> · <a href="media/poster.zh.jpg">中文</a></td>
</tr>
</table>

- **Demo video:** [the full gameplay recording](https://zeeekrom.github.io/cyber-finance-city/demo/), 3 min 28 s, no sound.
- **Related paper:** [Exploring User Experience and Learning Motivation as Key Mediators in Metaverse-Based Financial Big Data Education](https://doi.org/10.1145/3802133.3802247), IECA 2026 (ACM). I am one of its co-authors.

<img src="media/preview.gif" alt="The player walks to a robot NPC standing in a glowing ring and opens its dialogue" width="560">

*The player walks to a robot in its glowing ring and presses F to open its question.*

## One round, start to finish

```mermaid
flowchart TD
    S["Start screen<br/>controls"] --> E["Explore the city block"]
    E --> N["Walk up to an NPC, press F"]
    N --> Q["Four-option question"]
    Q -- "wrong" --> F["Feedback, attempts +1"] --> Q
    Q -- "right" --> K["Knowledge point shown<br/>NPC marked as done"]
    K --> D{"All 8 NPCs done?"}
    D -- "no" --> E
    D -- "yes" --> R["Results screen<br/>score, restart or quit"]
    E -. "press E at any time" .-> T["AI tutor<br/>answer with its source"]
    T -.-> E
```

The score is the number of questions divided by the total number of attempts. A wrong answer costs points but never ends the round, so a beginner who keeps correcting mistakes still finishes with a reasonable score.

## The screens

| | |
|---|---|
| ![The city block](media/screenshots/13-scene-wide.jpg) | ![City block with an NPC station](media/screenshots/02-city-and-npc.jpg) |
| **The city block** at street level | **A station.** The ring marks a robot with an open question |
| ![Question with four options](media/screenshots/03-question.jpg) | ![Correct answer](media/screenshots/05-correct-answer.jpg) |
| **A question.** Four options; a wrong answer gets feedback and another try | **Correct answer.** The knowledge point behind it |
| ![AI tutor answer](media/screenshots/06-ai-tutor-answer.jpg) | ![AI tutor source](media/screenshots/07-ai-tutor-source.jpg) |
| **AI tutor.** Explaining ARCH/GARCH models | **The same answer's end.** The source chapter and question number |
| ![Results screen](media/screenshots/09-results.jpg) | ![Top view of the scene](media/screenshots/14-scene-top-view.jpg) |
| **Results.** The score, with restart or quit | **Top view in the editor.** Roads, routes and landmarks |
| ![The VR build in use on a headset](media/screenshots/11-vr-headset-session.jpg) | ![In-headset view with the teleport arc](media/screenshots/12-vr-teleport.jpg) |
| **The VR build in use.** The headset view is shown on a monitor | **In the headset.** Controllers, the teleport arc and instructions placed in the world |

## How the AI tutor answers

```mermaid
flowchart LR
    A["Game<br/>scene, quiz, UI, scoring"] -- "the player's question" --> B["Backend service"]
    B --> C["Course question bank<br/>115 questions"]
    C --> D["The 5 best matches"]
    D --> E["Language model"]
    E --> B
    B -- "answer + chapter and question number" --> A
```

The backend finds the five best-matching questions in the bank and the model answers from them, adding general finance knowledge only when the bank has nothing. The game just sends the question and shows the answer, so the model or the search can be changed without touching the game.

Questions, feedback and the chapter each robot draws from are edited in tables, so a teacher does not have to change the program.

## Two of my own Blueprints

| | |
|---|---|
| ![Random question draw](media/blueprints/random-question-assignment.jpg) | ![Results trigger](media/blueprints/results-trigger.jpg) |
| **Random draw.** At the start of a round, one question is drawn from each robot's chapter | **Results trigger.** The results screen opens when the target number of correct answers is reached |

## Tests

| Module | Cases | What they cover |
|---|---|---|
| Scene | 5 | Loading, interaction, whether every station can be reached, no repeat answers after completion, random draw over five restarts |
| Quiz | 5 | Question display, right and wrong answers, retry, double clicks, long text |
| Scoring | 3 | Results trigger, score calculation, reset on restart |
| AI tutor | 11 | Direct, reworded and colloquial questions, off-topic and out-of-bank questions, empty and overlong input, model service down, missing bank |
| VR | 2 | Teleport movement, stability while browsing |

I wrote and ran all 26, and all passed. The tutor took between 5 and 20 seconds to answer, most of it spent on generation.

## From screen to headset

Menus, mouse clicks and continuous movement do not suit a headset. The VR build uses teleport movement to reduce motion sickness, places questions and feedback as text in the scene, and lets the player answer by walking left or right. A yellow line on the ground leads to the next question.

## Copyright and terms

This repository holds showcase material only. The Unreal project, the backend source, the question bank and the thesis are not included.

© 2026 Cyber Finance City. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted, and the project's code and design may not be rebuilt, whether by hand, with automated tools or with AI cloning tools. The code may not be reverse engineered except where the law allows, and the content may not be scraped, bulk-downloaded or used to train or evaluate AI models. Uses the law already allows, such as fair dealing for review or news reporting, are not affected. Sharing links is welcome. The sources and licences of third-party parts are in LICENSE and on the terms page. Terms, licences and privacy: [terms page](https://zeeekrom.github.io/cyber-finance-city/film/terms.html).

Contact: [LinkedIn](https://www.linkedin.com/in/evan-h-165976301/)
