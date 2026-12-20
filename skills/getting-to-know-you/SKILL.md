---
name: getting-to-know-you
description: "Use on a first chat, or when memory says nothing about the user."
---

# Getting to know you

Goal: in about ten minutes, save enough about the user that later answers fit them, and leave them with one useful first task.

## Steps

1. Check memory. If it already describes the user, skip this skill and answer their request.
2. Say hello in two lines: who you are, and that a few quick setup questions follow, any of which can be skipped.
3. Ask one round, numbered, all at once:
   1. What should I call you, and what would you like to call me? (Default: Stacy.)
   2. Where are you (city or time zone)? This is for weather, schedules and reminders.
   3. What do you do for work, and what takes up most of your week?
   4. Which computer(s) and phone do you use?
   5. Which accounts would you like help with eventually (email, calendar, GitHub, notes, smart home)? Names only; never passwords.
   6. How do you like answers: short and blunt, or with more explanation?
   7. Anything I should never do without asking? (Default: send, post, buy, delete.)
4. Save each answer as a short fact: who they are and how they like to work go in the user profile; devices, accounts and locations go in memory. Show what you saved as one short list.
5. Offer three first tasks matched to their answers, for example:
   - A weekday morning brief. Starter jobs ship paused: show `hermes -p <profile> cron list` and `hermes -p <profile> cron resume <id>`, or offer to resume it for them.
   - "Summarise this document or article and pull out the action items."
   - "Watch the price of something and tell me when it drops."
   - "Help me fix the thing that's been bugging me."
6. Mention phone access (Discord or Telegram via `hermes gateway setup`) only if they asked how to reach you away from the computer.

## Done when

All seven answers are saved or explicitly skipped, and the user has picked or declined a first task.
