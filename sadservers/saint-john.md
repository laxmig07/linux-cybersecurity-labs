# SadServers: "Saint John" — What Is Writing to This Log File?

## Problem
A running process was continuously writing to `/var/log/bad.log`, and it needed to be stopped without deleting the log file.

## What Didn't Work (and Why)
- `ps aux | grep /var/log/bad.log` only matched the `grep` command itself, which showed a different PID every time.
- `ps aux` shows the command that launched a program, not files opened internally by the process.

## Solution
1. Found the exact process holding `/var/log/bad.log` open:
   `lsof /var/log/bad.log`
2. Terminated the process using its PID:
   `kill <PID>` (or `kill -9 <PID>`)
3. Verified no process was still writing to `/var/log/bad.log` with `lsof` again.

## Key Takeaway
Use `lsof <filepath>` when you need to trace which process has a specific file open—especially when `ps aux | grep` doesn't reveal it.
