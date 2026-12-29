# Control Center

A personal organizing app I designed and use every day. It holds my to-dos, calendar, journal, shopping lists and project workspaces in one place, on my phone and my computer.

<img src="home-screen.svg" width="320" alt="Drawing of the Control Center home screen on a phone">

*A simple drawing of the home screen, with no personal data.*

## The problem

Most organizing apps show everything at once. When there's too much on the screen, I freeze. I wanted something that shows me the next thing to do and keeps the rest out of the way until I ask for it.

## My part, and AI's part

I'm not a programmer, and I want to be clear about who did what.

| Me | AI tools (Claude) |
|---|---|
| Decide what gets built and why | Write the code |
| Plan how each screen works | Suggest options and research |
| Set the design rules | Run test scripts before each update |
| Use it daily and report what's broken | Make the fixes |

I started planning it in ChatGPT and Codex, then moved the build to Claude. It has been through more than 600 saved versions since September 2026.

## My design rules

1. **One thing at a time.** Show the next step, not the whole list.
2. **Bold colors that mean something.** I should know where I am before I read a word.
3. **No guilt.** No streaks, and no "you're behind."
4. **No two features that do the same job.** Improve the one that's there.
5. **Fixing one thing can't change anything else.** Test before and after.
6. **Nothing gets deleted without asking.** Hide it, or make it easy to undo.

## Three things I changed after using it

**I couldn't find my own grocery list.**
It was tucked inside a menu under a different name. Now one Shopping list button on the home screen opens two big tabs, Amazon and Groceries.

**A button disappeared when I tapped it.**
The label on the Today button vanished after a tap. I reported it, and the cause turned out to be a color style meant for search results. It was fixed so it only applies there.

**I couldn't snooze a timer.**
The laundry timer went off and there was no way to push it back. Now every timer pop-up has 5, 10 and 15 minute buttons.

## What's in it

- To-dos you go through one card at a time
- A countdown that works backward from when you have to leave
- A journal
- A shopping list, and a grocery mode that works like a store register
- Plant care, with a photo comparison of then and now
- Workspaces that walk through making a video or a shirt, step by step
- A daily email summary

## What I'd do next

- Watch other people use it, since so far it has only been tested by me
- Redraw the main screens in Figma
- Learn enough code to make small changes myself

## About the code

The app holds my private information, so the live version and its code aren't posted here. This page is about the design.
