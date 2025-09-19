# On-Call Status Script

**Show your current on-call status in your terminal every time you open a new shell.**

---
## Features

- Fetches your on-call schedule from a private Google Calendar iCal feed.
- Caches the iCal file to avoid repeated network requests.
- Displays a clear alert if you are currently on call, with time remaining.
- Lightweight and fast, designed for `.zshrc`/`.bashrc` integration.
- Uses environment variable for iCal URL for security and flexibility.

---
## Requirements

- `curl` (for downloading the iCal feed)
- `awk` (for parsing the iCal file)
- `date` (for time calculations)
- A private Google Calendar iCal URL with on-call events marked as `_Available` in the summary.

---
## Installation

### 1. Create Cache Directory
```bash
mkdir -p ~/.cache/oncall
```

### 2. Save the Script
Save the script as `~/.oncall_status` and make it executable:
```bash
curl -o ~/.oncall_status https://gist.githubusercontent.com/username/xxxx/raw/oncall_status.sh
chmod +x ~/.oncall_status
```
*(Replace the URL with your own script location if needed.)*

### 3. Set Your iCal URL as Environment Variable
Add this line to your `~/.zshrc` or `~/.bashrc` (before the script is called):
```bash
export ICS_URL="https://calendar.google.com/calendar/ical/your_id/private-secret/basic.ics"
```
This keeps your iCal URL out of the script itself for better security.

### 4. Add to Your Shell RC
Add this line to your `~/.zshrc` or `~/.bashrc`:
```bash
~/.oncall_status
```

### 5. Reload Your Shell
```bash
exec zsh
```
*(or `exec bash` if using bash)*

---
## Customization

- **Cache Expiry**: Change `CACHE_EXPIRY_MINUTES` in the script to adjust how often the iCal file is refreshed.
- **Time Zone**: The script uses UTC for all time comparisons. If your events are in a different time zone, ensure your iCal feed uses UTC or adjust the script accordingly.
- **Output**: Customize the alert message or add colors by editing the `echo` commands at the end of the script.

---
## Troubleshooting

- **No output**: Ensure your iCal URL is correct and your events have `_Available` in their summary.
- **Time mismatch**: Make sure all time comparisons are in the same time zone (UTC recommended).
- **Permission issues**: Ensure `~/.cache/oncall` is writable.
- **Environment variable not set**: Make sure `ICS_URL` is exported in your shell before running the script.

---
## Example Output

```
🚨 ON-CALL ALERT 🚨
Shift: XXX
Ends in: 3h 45m
---
```
or
```
No active on-call shift 🎉
```

---
## License

MIT