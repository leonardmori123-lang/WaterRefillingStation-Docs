# Documentation Tasks

The app is finished and released. What is left is the documentation in this repo.

## Before you start

1. Install the app from the [latest release](https://github.com/leonardmori123-lang/WaterRefillingStation-App/releases/latest).
   Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**.
2. Log in with `admin` / `admin123`.
3. Spend 20 to 30 minutes using every screen, so you know what the system really does.
   Suggested sample data: 2 customers, 3 deliveries (mark one as Delivered), 2 payments (one partial), and 2 supplies (one low on stock).
4. Facts about the system come from three places: the app itself, the
   [App README](https://github.com/leonardmori123-lang/WaterRefillingStation-App#readme), and the [ERD reference](ERD/README.md).
   Describe what the app actually does, not what you imagine it should do.

## Who does what

| Task | Owner | Where | Due |
|---|---|---|---|
| Review and edit the persona and problem statement | [Name A] | `Persona-and-Problem/Persona-and-Problem.md` | [date] |
| Write the SRS | [Name A] | `SRS/SRS.md` | [date] |
| Draw the ERD and write the data dictionary | [Name B] | `ERD/` | [date] |
| Make the wireframes | [Name B] | `Wireframes/` | [date] |
| User manual, README, repo setup | Leo | `UserManual/` and the root | done / in progress |

## Task A: SRS (and persona review)

**File:** `SRS/SRS.md`. The outline and hints are already in the file. Replace every hint with your own writing.

Do this:
1. Fill in each section of the outline.
2. Write the functional requirements as numbered statements, for example `FR-CUS-01: The system shall let a user add a customer with a name, address, and optional contact number.`
   Cover every module: Login, Dashboard, Customers, Deliveries, Payments, Supplies, Reports, Users, and Installation.
   Aim for at least 3 requirements per module.
3. Write the non-functional requirements (usability, security, reliability, installability, and so on) in measurable terms where you can.
4. Link to the ERD for the data requirements.
5. Read `Persona-and-Problem/Persona-and-Problem.md`, fix anything that does not match the finished app, and make it your own.

Done when: no hint text is left, every module has requirements, and a classmate who has not seen the app could understand what it does.

## Task B: ERD and wireframes

**ERD**
- Read `ERD/README.md`. It lists every table, column, key, and relationship, taken from the real database.
- Draw the ERD with a tool such as dbdiagram.io, draw.io, or Lucidchart. Show primary keys, foreign keys, and the relationship lines with their cardinality (one-to-many).
- Save the picture as `ERD/ERD.png`. Also save the source file (for example the `.drawio` file or the dbdiagram text) in the same folder.
- Write the data dictionary (a table per entity: column, type, key, description) in `ERD/ERD.md`.

**Wireframes**
- Read `Wireframes/README.md`. It lists the 8 screens and what each one contains.
- Make a simple wireframe for each screen with Figma, draw.io, PowerPoint, or even clean hand sketches, and label the controls. Annotated screenshots of the real app are also fine if your instructor accepts them.
- Save one image per screen in `Wireframes/`, named `01-login.png`, `02-dashboard.png`, and so on, as listed in the README.

Done when: the ERD matches the real tables exactly (5 tables), and all 8 screens have a wireframe.

## How to submit your work (Git)

Do not edit `main` directly. Work on your own branch, then open a pull request.

```
git clone https://github.com/leonardmori123-lang/WaterRefillingStation-Docs.git
cd WaterRefillingStation-Docs
git checkout -b docs/srs          # Name B uses docs/erd-wireframes
```

Make your changes, then:

```
git add .
git commit -m "Write the SRS"
git push -u origin docs/srs
```

Open the repo on GitHub and click **Compare & pull request**. Leo will review and merge it.
Before you start each session, run `git checkout main` and `git pull`.
You need to be added as a collaborator first. Send Leo your GitHub username.

## Quality checklist

- No placeholder text such as `[Name]` or `[date]` is left in your files.
- Spelling and names match the app (for example, "Deliveries", "Payments", "Supplies").
- Images are clear enough to read when opened at normal size.
- No personal data (real customers' names or phone numbers) appears in screenshots. Use made-up sample data.
