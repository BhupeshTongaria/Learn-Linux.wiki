https://crontab.guru/ 
# Cron Job

A **cron job** is a scheduled task that runs automatically at specified intervals on Unix-like operating systems, managed by the **cron** daemon. The schedule for the job is defined in the **crontab** file.

## Crontab Format

A cron job follows the format:

```
* * * * * /path/to/command
- - - - -
| | | | |
| | | | +---- Day of week (0 - 7) (Sunday = 0 or 7)
| | | +------ Month (1 - 12)
| | +-------- Day of month (1 - 31)
| +---------- Hour (0 - 23)
+------------ Minute (0 - 59)
```

### Example:
Run a script every day at 2:30 AM:
```
30 2 * * * /home/user/backup.sh
```

- `30`: Minute (30th minute)
- `2`: Hour (2 AM)
- `*`: Day of the month (every day)
- `*`: Month (every month)
- `*`: Day of the week (every day of the week)

## Setting up a Cron Job

To create or edit a cron job:
```bash
crontab -e
```
Add your cron job at the end of the file and save.

### Example:
To run a script every day at 5 AM:
```
0 5 * * * /home/user/scripts/cleanup.sh
```

## Common Examples:

- **Run a command every minute**:
  ```
  * * * * * /path/to/command
  ```

- **Run a script at midnight every day**:
  ```
  0 0 * * * /path/to/script.sh
  ```

- **Run a job every Monday at 3 PM**:
  ```
  0 15 * * 1 /path/to/script.sh
  ```

- **Run a job every 5 minutes**:
  ```
  */5 * * * * /path/to/script.sh
  ```

## View Current Cron Jobs

To view the current user's cron jobs:
```bash
crontab -l
```

## Remove a Cron Job

To remove all cron jobs for the current user:
```bash
crontab -r
```

## Notes

- Cron jobs run in the background without terminal interaction.
- Logs for cron jobs are typically stored in `/var/log/syslog` or `/var/log/cron`.
```

This concise format provides clear instructions and examples for using cron jobs. Let me know if you'd like any changes!