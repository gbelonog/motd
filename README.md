motd
A lightweight MOTD (Message of the Day) system for Windows and Linux.
Displays system info in the terminal when a new shell session starts.

Architecture
daemon/ ← background service, collects system stats via HTTP
client/ ← script that queries the daemon and renders the output
Stack

Python — client
Go (planned) — daemon

Usage
bashpython client/motd.py
