# Set Pilot

Status: Live web application · In active development

I built Set Pilot as a workout planning web app for organizing weekly routines, tracking training, and planning workouts with friends.

Live site: [setpilot.web.app](https://setpilot.web.app)

![Set Pilot Overview showing the next workout and training week](media/overview.jpg)

## Overview

Set Pilot centers on named routines with workouts arranged by day of the week. Users can build a plan themselves or generate a week using Push / Pull / Legs, Upper / Lower, or Full Body training.

Personal routines and workout groups use the same planning interface. A group can build its plan together, while each person starts and logs their own workout sessions. An active routine or group drives the next-workout card on Overview.

## Features

- Named routines with weekday workouts and drag-to-rearrange scheduling
- Weekly workout generation based on training split and number of training days
- Exercise search, equipment information, form instructions, photos, and available video demonstrations
- Workout sessions with sets, reps, weights, completion tracking, and a rest timer
- Workout history, training volume, and personal bests
- Unique usernames, friends, group invitations, and collaborative workout editing
- Published athlete and actor routines that can be copied into the planner
- Google and email/password sign-in with saved profiles and training preferences
- Mobile home-screen installation, responsive navigation, and system-default dark mode
- Optional MCP connections for compatible assistants to create and manage workouts

![Set Pilot weekly routine builder with a Push / Pull / Legs preview](media/workout-planner.jpg)

## Implementation

I used React, TypeScript, and Vite for the interface, with Firebase Authentication, Cloud Firestore, and Firebase Hosting for accounts, saved training data, and deployment. Firebase Analytics provides usage reporting.

I built shared components for personal routines and group plans so their workout editing, exercise selection, and weekday scheduling stay consistent. Reusable workout plans are separate from active sessions and completed history. Group edits use revision checks, and Firestore rules control access to personal and shared data.

The optional hosted MCP connector uses an account authorization flow so each assistant works with the account that approved it. The website and hosted connector run independently of my laptop.

![Set Pilot searchable exercise library](media/exercise-library.jpg)

## What I Learned

This project gave me practice keeping a growing application consistent across personal and collaborative workflows. I worked through reusable planning components, shared-edit conflicts, exercise matching, account permissions, and the differences between a weekly plan and an individual workout log.

It also gave me more experience with mobile web app behavior: home-screen installation, responsive forms, independent content scrolling, and keeping navigation stable when moving between pages.

## Mobile

The same planner is available on a phone, with a persistent bottom navigation bar and home-screen installation instructions.

![Set Pilot mobile workout planner](media/mobile-planner.jpg)

## Repository

This is a public project showcase containing documentation and screenshots. The application source code is maintained privately.

Screenshots show the signed-out interface with example input. Image attribution is listed in [media/CREDITS.md](media/CREDITS.md).

## Portfolio

Live site: [Set Pilot](https://setpilot.web.app)

Portfolio: [Carter Howell](https://wchowellarchive.web.app)
