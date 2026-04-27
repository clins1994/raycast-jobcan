# Jobcan

Manage your Jobcan time tracking via Raycast.

## Features

- View attendance of current month or last three months
- Submit attendance for an "Absent" day
- Submit attendance for all "Absent" days of the month

## Architecture

```mermaid
flowchart TD
  prefs[Raycast Preferences<br/>credentials, default times, note]
  command[Show Attendance Command]
  client[Jobcan Client]
  login[Login + Cookie Session]
  attendance[Attendance HTML]
  parser[HTML Parser]
  grid[Raycast Grid]
  submit[Submit / Submit All]
  modify[Modify Form]

  prefs --> command
  command --> client
  client --> login
  login --> attendance
  attendance --> parser
  parser --> grid
  grid --> submit
  submit --> modify
  modify --> client
```

## Planned

- Manage leave requests

## Feature Requests

If you want a feature added, feel free to request it via the Raycast extensions repository's issues.
