This guide walks you through setting up Task Scheduler to run **MAIgnus_CAIrlsen** automatically. It assumes you have cloned the repo to `C:\Users\YOURUSERNAME\MAIgnus_CAIrlsen`

---

## Step 1: Open Task Scheduler
- Press `Windows Key`, search **Task Scheduler**, and open it.

## Step 2: Create a New Task
- Click **Create Task** (not Basic Task).
- Name it `MAIgnus_CAIrlsen Bot`.
- Set **Run whether user is logged on or not**.

## Step 3: Set the Trigger
- Go to **Triggers** ➜ **New**.
- Begin task **On a schedule**.
- Repeat every **6 hours** (or your choice).

## Step 4: Set the Action
- Go to **Actions** ➜ **New**.
- **Program/script**: `C:\Users\YOURUSERNAME\AppData\Local\Programs\Python\Python312\python.exe`
- **Add arguments**: `maignus_bot.py`
- **Start in**: `C:\Users\YOURUSERNAME\MAIgnus_CAIrlsen\src`

