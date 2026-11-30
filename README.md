# MuriseGames

An application for organising themed game nights: events, teams, schedules,
live game screens and leaderboards.

**Status:** V1 was used live at *For the Plot* (28 Nov 2026, about 20 players).
V2 is planned, see [Roadmap: V2](#roadmap-v2).

## V1 features

- Events, teams and a balanced schedule (each team plays each game once)
- Run of show: the host starts each time slot and every screen switches with it
- Screens for each role: host, TV, players (phones), referees and judges
- Referee desk with live trackers, star players and score entry
- Built-in games: duels, team challenges, Social Scenario, Alibi, Secret Scene
- Leaderboard that can be hidden, public or frozen
- Backup tools: paper scores and a printable packet

## Stack

- Frontend: Next.js, React and TypeScript
- Backend: Java 21 and Spring Boot
- Database: Supabase PostgreSQL
- Authentication: Supabase Auth
- Database migrations: Flyway
- Hosting: Railway

## Repository

- `api/`: Spring Boot backend
- `web/murise-games/`: Next.js frontend

## Getting started

Run the backend and frontend in separate terminals.

- [Backend setup](api/README.md)
- [Frontend setup](web/murise-games/README.md)

Local addresses:

- Frontend: http://localhost:3000
- Backend: http://localhost:8080
- Health: http://localhost:8080/actuator/health

## Environments

- `local`: development Supabase project
- `prod`: separate production configuration, deployed on Railway

Keep development and production data and credentials separate.
Never commit passwords, access tokens or populated environment files.

## Roadmap: V2

V2 makes MuriseGames run itself: every role knows what to do without asking
the organiser, and anyone can create their own games.

### What we learned from the first event

| What happened | V2 fix |
| --- | --- |
| Players did not know when to open their screen; the organiser told each one in person | Notifications + a "Now / Next" home screen per role |
| Referees also had to be told which match to run | A "Your next match" card that appears by itself |
| Navigation was not clear | One simple home per role, at most 3 tabs |
| Only developers could add or change a game (games are hard-coded) | Creator hub: games stored as data and built through forms |

### Principles

1. **One home per role, one big next action.**
2. **The app comes to you:** when it is your turn, your phone notifies you and the screen switches by itself.
3. **Every screen answers:** where am I, what is happening now, what do I do next, when is my turn.
4. **Teach in place:** one line of help per action, rules one tap away, a short first-time walkthrough per role.
5. **The organiser sees everyone:** who opened their screen, who is ready, who was not reached.
6. **Anyone can build a game from scratch, without code**, and preview it as every role before publishing it.

Acceptance test: a **silent run**, a test night where the organiser may not
explain anything. Every "what do I do?" question is a bug.

### Phases

| Phase | Goal | Scope | Gate to the next phase |
| --- | --- | --- | --- |
| **V2.0 Self-guiding night** | Nobody has to ask what to do | Role homes with Now / Next card · web push + sound + "not reached" list · join by QR code or event code, no account needed · max 3 tabs per role | Silent run with no "what do I do?" questions |
| **V2.1 Creator hub core** | Anyone can build a game | Games built from scratch · builder with blocks and when/then rules · preview by role · game library · V1 games rebuilt in the builder | Someone who is not a developer rebuilds a V1 game in the hub |
| **V2.2 New game types** | More kinds of nights | Quiz (Champion + Kahoot modes, question sets) · scavenger hunt · murder mystery | Each one played at a real event |

### Creator hub

Anyone can build a new game from scratch, without code. They start blank (or copy
a template or an existing game), assemble it from building blocks, add rules,
preview it as every role, publish it (private, my events or public library) and
add it to an event's schedule. Templates are shortcuts, never a limit. Because
each game defines its roles and screens, the Now / Next screens work for every
new game.

| Part of a game | What the creator decides | Examples |
| --- | --- | --- |
| Roles | Who takes part and what each role can do | Player, team, captain, referee, judge, reader, TV |
| Phases | The steps of the game, in order or looping | Briefing → 3 rounds → final vote → reveal |
| Blocks | The pieces each role's screen is built from | Timer, buzzer, question, multiple choice, text answer, photo proof, QR scan, vote, secret card, clue drop, score buttons, leaderboard |
| Rules | What happens next, as "when … then …" | When a player buzzes → pause the timer and lock the other buzzers · When the judge marks wrong → reopen the buzzers |
| Scoring | How points are given | Fixed points, speed bonus, streak bonus, penalties, points awarded by a judge |
| Content | Everything the game uses | Question sets, cases, character sheets, stations, images |
| Secrecy | Who may see what, and when | Request access to secret content; a team never gets what one of its members has seen |

**Proof it works:** rebuild every V1 game in the builder (duels, team challenges,
Social Scenario, Alibi, Secret Scene). The rebuilt games become the first templates.

**Limits:** the builder offers a fixed set of blocks and when/then rules. Adding a
new kind of block is a developer task, so the hub doesn't turn into a programming tool.

### New game types

- **Scavenger hunt:** stations with a clue, a task and a proof (GPS check-in, typed
  answer, code, QR scan or photo checked by a referee); fixed, free or per-team order; hints that
  cost points; a live progress board for the host and the TV.
- **Murder mystery:** *investigation* mode (case, timed clues, accusation scored on
  who / how / why) or *role-play party* mode (secret character sheets on phones,
  rounds that unlock clues, final vote, reveal on the TV).
- **Quiz, Champion mode** (inspired by *Questions pour un champion*, under an original
  name): a reader reads the question aloud and players buzz on their phones. The first
  buzz locks the others and pauses the timer; the judge marks the answer correct (points,
  next question) or wrong (buzzers reopen, timer continues). Configurable rounds:
  points to reach, streak round, final duel.
- **Quiz, Kahoot mode:** the question and options appear on the TV and everyone answers
  on their phone at once (multiple choice, true/false, typed answer, put in order).
  Faster correct answers earn more points; no judge needed.
- **Question sets:** anyone can create a set (questions, answers, images, time limits,
  theme, difficulty), keep it private or share it, and reuse it at any event.

### Not in V2

Native mobile apps (it stays an installable web app), ticketing and payments,
and paid games or creator payouts. Public games get a report button and an
unpublish option, not a full moderation team.

### Decisions

- **Publishing:** any user can publish a game to the whole app, like a creator
  mode in Roblox or Fortnite. Games belong to the app, not to one event.
- **Language:** English only for now.
- **Scavenger hunts:** both GPS check-in and codes/QR, chosen per station.
- **Guests:** join with an event code, no account needed.

## Verification status (V1 setup)

Verified locally:

- Backend and frontend start.
- Health endpoint returns HTTP 200.
- Missing and malformed bearer tokens receive HTTP 401.
- CORS accepts localhost:3000 and rejects an untrusted origin.
- Flyway migration succeeds using the migration role.
- Application role cannot create tables in the application schema
  or modify Flyway migration history.

Pending:

- Real Supabase user-token verification during login implementation.
- Browser-to-backend integration.
- CI and tests independent of personal development credentials.
- Production deployment and smoke tests.