# RPG Character Sheets (case study)

A web app for tabletop RPG character sheets, with separate views for players and the game master. My friends and I use it in our games. The source code is private; this repository documents what it does, how it is built and the decisions behind it.

**Status:** in production, in development since October 2025.

## The problem

Paper sheets go out of date, get lost, and leave the game master asking everyone for their numbers. The app keeps every sheet online, does the repetitive math, and gives the game master one place to see the whole table.

## Features

### For players
- Create and manage multiple characters, each with a portrait.
- Modifiers, proficiency bonus and defense are calculated automatically from attributes, level, armor and shields.
- Weapons table with automatic attack bonus and damage modifier.
- Built-in dice roller (d4 to d100) with a roll history saved on the sheet.
- Luck rolls with graded outcomes, from disaster to full success.
- Health tracking with damage and healing, and death saving throws.
- Spell slots, plus class resources: focus points (Monk) and sorcery points (Sorcerer).
- Second page for class and subclass abilities, with an image or PDF spell attachment.
- Equipment, notes and backstory.
- Layout adapted to mobile, for use at the table.

### For the game master
- Dashboard with every sheet, searchable by character or player name.
- Filter and grouping by type: players, NPCs and enemies.
- Create and edit NPC and enemy sheets.
- Open and edit any player's sheet.

## Stack

| Layer | Technology |
|---|---|
| Web | React 19, React Router 7, Axios, CSS |
| API | Node.js, Express 5 |
| Database | MongoDB with Mongoose 8 |
| Auth | JWT, bcrypt |
| Files | Cloudinary, Multer |
| Hosting | Netlify (web), Railway (API) |

## Architecture

```mermaid
flowchart LR
    B[React app<br/>Netlify] -->|REST + JWT| A[Express API<br/>Railway]
    A --> D[(MongoDB)]
    A --> C[Cloudinary<br/>images and PDFs]
```

## Decisions and trade-offs

### One document per character
A sheet is a single MongoDB document with nested sections and lists for weapons, armor and equipment. It is read and written as a whole, which matches how the screen works.
- **Trade-off:** saving sends the entire sheet, so two people editing the same sheet at once can overwrite each other.

### Game rules in the browser
Modifiers, proficiency and defense are computed on the client, so the sheet reacts as you type.
- **Trade-off:** the API stores the values without recalculating them. That is acceptable for a game among friends, but not for competitive play.

### Files outside the database
Images and PDFs are uploaded through the API to Cloudinary, and the sheet keeps only the reference. Portraits are resized on upload and files are limited to 10 MB.

## Security hardening

A review of the API led to these changes:

| Risk | Fix |
|---|---|
| Anyone could register as game master by sending the role in the request | The server decides the role; game master accounts require an invite code, compared in constant time |
| A user could reassign a sheet or point its attachment to another file through the update endpoint | Protected fields are stripped on the server, including dotted paths |
| A fallback token secret was written in the source code | The fallback was removed and the API refuses to start without the secret |
| Files were uploaded before the ownership check | Existence and ownership are verified before the upload starts |

The lesson that ties them together: the client is not a security boundary. Every rule about who can do what has to be enforced by the API.

## What's next

- Add automated tests and continuous integration to the repository
- Split the character sheet screen into smaller components
- Handle concurrent edits to the same sheet
