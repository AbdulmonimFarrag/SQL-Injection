SQLi Academy — Beginner Rooms Edition
=====================================

WINDOWS
1. Extract the entire ZIP into one folder.
2. Make sure Python 3 is installed (https://www.python.org/downloads/).
3. Double-click Start_Game.bat. A browser window should open automatically.
4. Leave the command window open while playing. Ctrl+C stops the lab.
If the browser does not open, copy the local URL printed in the command window.

MAC / LINUX
Open a terminal in the extracted folder and run: python3 server.py

No pip packages, internet access, or external database are required after Python is installed.
Do not open index.html directly; it needs the local server.

The game contains 10 original labs with 20 hands-on missions and staged hints.
The local server uses Python's built-in SQLite with fictional records and resets
its in-memory database on each request. It listens on 127.0.0.1 only.
The missions follow a guided beginner progression, with a live SQL preview,
real result tables, a fictional flag, boolean responses and measured delays.
Queries are restricted to the current lab's toy tables; destructive operations
are blocked. Timing uses a lab-only custom pause_ms function, capped at 350 ms.
This is an intentionally vulnerable educational sandbox, not a production service.
Do not expose the server to the internet or use these exercises on unauthorized systems.

Inspired by TryHackMe's public SQL Injection Introduction learning objectives:
https://tryhackme.com/room/sqlinjectionintroduction
Original exercises and interface; not a copy of TryHackMe's private lab or platform.
SQLite is used instead of MySQL; engine-specific syntax differs. No OOB networking lab.
