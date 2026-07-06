# MVP (Minimum Viable Product)

## Goal

Create a minimum viable Pomodoro application that allows users to run focus sessions, save their work history, and retain their data between application launches. Users should have full ownership of their data, with the ability to export and import it for backup, migration to another device, or use with another instance of the application.

---

## User Flow

The user opens the application.

The user can:

- export existing data;
- import previously saved data;
- configure the focus session duration;
- configure the break duration;
- start the timer;
- pause the timer;
- reset the timer;
- complete a focus session;
- receive a notification when the session ends;
- view the history of completed sessions after restarting the application.

---

## Functionality

### Timer

- Start the timer.
- Pause the timer.
- Resume the timer.
- Reset the timer.
- Automatically switch to the break timer.
- Automatically finish the break timer.

### Settings

- Configure the focus session duration.
- Configure the short break duration.
- Save user preferences.

### History

After each successfully completed focus session, the following information is stored:

- date;
- start time;
- end time;
- session duration.

The history must be stored locally and remain available after restarting the application.

---

## Data Storage

At the first stage, all data is stored locally. LocalStorage or IndexedDB may be used as the storage solution. The storage implementation should be replaceable in the future without requiring changes to the user interface.

---

## Design

The interface should be:

- simple;
- modern;
- responsive;
- comfortable for everyday use.

---

## Definition of Done

The MVP is considered complete when the user can:

- configure focus and break durations;
- complete at least one focus session;
- receive a notification when the timer finishes;
- close the application;
- reopen the application;
- view the previously saved session history;
- export the session history;
- import an exported backup without losing any data.

---

## Out of Scope

The following features are planned for future versions:

- projects;
- tasks;
- subtasks;
- project archive;
- statistics;
- charts;
- tags;
- search;
- favorite tasks.
