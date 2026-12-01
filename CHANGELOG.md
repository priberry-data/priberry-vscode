# Changelog

## 0.2.3

- Tools updated: greenlitlab 0.6.0 and launch-blockers 0.2.6 are the new defaults. A table name with a hyphen or a space (`"Order-Items"`, `"chat messages"`) is now checked like `order_items`, and a check that couldn't read every file says so instead of showing nothing found.

## 0.2.2

- The listing and README now name all six Priberry tools: Launch Blockers, Greenlit, Crumple and Tare in the editor, and, outside it, Rolelock (`npx rolelock@0.1.0 ./my-app`) and MarkOS, each with its command.

## 0.2.1

- Tools updated: tarelab 0.2.5, crumplelab 0.4.2, greenlitlab 0.5.3 and launch-blockers 0.2.4 are the new defaults.
- The listing and README now name all five Priberry tools: Launch Blockers, Greenlit, Crumple and Tare in the editor, and MarkOS, an AI exec team on your own computer.

## 0.2.0

- All four Priberry tools. New: **Launch Blockers** checks the open folder for what would leak users' data before you deploy; blocking findings land in the Problems panel on their line, each linked to the leak simulator.
- **Check a deployed app** now runs Greenlit (`greenlitlab`), the tool that grades live apps since it split from Crumple.
- Tools updated: tarelab 0.2.2, crumplelab 0.4.0, greenlitlab 0.5.0, launch-blockers 0.2.0.

## 0.1.0

- Status bar shows Tare's 30-day API-equivalent spend and avoidable share, refreshed hourly. Click for the report and a confirmed `tare fix`.
- Crumple checks the workspace's agent setup when a folder opens and puts each finding in the Problems panel, on the file it is about.
- "Check a deployed app" grades a URL with `crumple site` and shows each fix prompt with a copy button.
- "Add Tare and Crumple to my AI apps" runs both `setup` commands after asking.
