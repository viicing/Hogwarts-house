# The Ambition Ledger — Slytherin Development System

A dark emerald, gold-accented personal development tracker built around a simple idea: **ambition sets direction; actions prove progress.**

The public demo is designed for people who like the Slytherin aesthetic and want a practical, forgiving way to track skills, quests, and progress.

## What is included

- Character sheet with primary/secondary house, optional MBTI label, rank, level, and XP.
- Six skill attributes: Execution, Value Capture, Completion, Resource Management, Strategy, and Analysis. Strategy and Analysis are shown as support tools rather than endlessly farmed stats.
- Quest creation with a concrete next action and a completion state.
- Action ledger with transparent XP rules.
- Local JSON export/import and a reset control.
- Responsive layout, no framework, no external runtime dependencies.
- A placeholder for a future seasonal Christmas page.

## Design principles

- Reward controllable actions, not other people's decisions.
- No streaks, shame mechanics, or penalties for low-capacity days.
- Do not award XP for research alone. Analysis should serve a decision or action.
- Strategy and analysis can be maintained rather than endlessly farmed.
- A privately-owned project is not automatically a good project; value, viability, cost, and opportunity cost matter.
- Plans should fit the player's actual resources, not an imaginary ideal situation.

## XP rules

| Action | XP | Skill |
|---|---:|---|
| Take an external step | +5 | Execution |
| Create a presentable deliverable | +3 | Completion |
| Set a price, secure payment, or formalize an agreement | +3 | Value Capture |
| Close a low-value branch | +2 | Resource Management |
| Take a minimum viable step | +1 | Execution |
| Complete a quest | +5 | Completion |

Each 20 XP in an individual skill adds one skill level. Global ranks use cumulative XP thresholds. XP is never removed for silence, rejection, lack of opportunities, or missed days.

## Privacy

This is a static site. Profile data, quests, action history, and XP are stored in the visitor's own browser using `localStorage`. Nothing is sent to a server and there is no account system. Visitors can export/import a JSON backup. Clearing browser data may remove progress, so backups are recommended.

The optional MBTI field is only a self-description. It does not determine XP or limit the player's development. The prototype's author reference is Slytherin × Ravenclaw · INTJ; visitors can choose their own configuration.

## Run locally

Open `index.html` in a browser. No build step is required.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Push to `main`. The included workflow deploys the static site automatically.
4. The public URL will appear in **Settings → Pages** after the first successful deployment. It typically follows the pattern `https://<username>.github.io/<repository>/`.

## Planned

- A separate seasonal Christmas experience with a route back to the main ledger.
- More character archetypes and optional challenges.
- Further refinement of the progress system based on real use.

## Credits and scope

An independent fan-inspired project. Not affiliated with or endorsed by Warner Bros., the Wizarding World, or the original rights holders. Uses original visual design and does not reproduce official house insignia.
