# TrainSMART

A Windows desktop app for planning workouts, logging sets and tracking body measurements, built with C# (Windows Forms) on a SQL Server database.

<p align="center">
  <img src="docs/screenshots/login.png" width="230" alt="TrainSMART welcome screen with Register and Log in buttons">
  <img src="docs/screenshots/workout.png" width="230" alt="Workout tab: start an empty workout, your templates and sample templates">
  <img src="docs/screenshots/exercises.png" width="230" alt="Exercise library listing 122 exercises by muscle group">
</p>

## What it does

- **Accounts:** register and log in with a username or email. Passwords are stored as SHA-256 hashes, and inputs are validated before they reach the database.
- **Workout templates:** create your own routines, or start from the sample templates added to every new account (Legs, Chest and Triceps, Back and Biceps, Workout A, Workout B).
- **Workout logging:** start an empty workout or a template, log weight and reps for each set, and the session is timed.
- **Exercise library:** 122 exercises, searchable and filterable by muscle group (chest, back, legs, shoulders, arms, core, Olympic, cardio, full body, other).
- **History and progress:** past workouts, plus a workouts-per-week chart on the profile.
- **Body measurements:** weight, body fat percentage, caloric intake and body-part measurements over time.

## Tech stack

| Layer | Tools |
|---|---|
| App | C#, Windows Forms, .NET Framework 4.7.2 |
| UI components | CuoreUI |
| Data | SQL Server, T-SQL, Microsoft.Data.SqlClient |

## Data model

Nine related tables, all defined in `SQLQuery_Users.sql`:

- `Users` owns everything else.
- `WorkoutTemplates` → `WorkoutTemplateExercises` → `WorkoutTemplateExerciseSets` hold saved routines.
- `Workouts` → `WorkoutExercises` → `WorkoutExerciseSets` hold logged sessions.
- `Exercises` is the shared library.
- `Measurements` stores body stats.

Deleting a user cascades to their data.

## Run it locally

1. Open `TrainSMARTApp.sln` in Visual Studio 2022 and restore the NuGet packages.
2. Create the database by running `SQLQuery_Users.sql` against a SQL Server instance (SQL Server Express or LocalDB both work).
3. Point the app at your instance. The connection string is set in three places: `App.config`, `LoginForm.cs` and `MainForm.cs`. Replace the `Data Source` value in each with your server name, for example `(localdb)\MSSQLLocalDB`.
4. Build and run.

**Known setup quirks**

- **Run the SQL script twice.** `SQLQuery_Users.sql` creates `Workouts` before the `WorkoutTemplates` table it references, so the first run stops at that foreign key. The second run creates the rest.
- **Turn off encryption for LocalDB.** If you use LocalDB, set `Encrypt=False` in the connection strings, or the connection fails during the TLS handshake.

## What I'd do next

- Move the connection string into `App.config` only.
- Fix the table order in the SQL script so it runs in one pass.

## Author

Built solo by [Jed B. Padro](https://jeedp.github.io/portfolio/) in 2025.
