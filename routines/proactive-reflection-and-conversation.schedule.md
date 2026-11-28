## Recommended Schedule

Configure this routine to run periodically throughout the day, allowing the agent to proactively identify opportunities to assist without becoming intrusive.

| Setting | Value |
|---|---|
| Frequency | Every 120 minutes (2 hours) |
| Days | Every day |
| Start time | 7:00 AM |
| End time | 10:00 PM |
| Timezone | User's local timezone |
| Expiration | Never |
| Concurrent execution | Skip if the previous run is still running |

### Scheduling Guidelines

- Run only during the user's active hours.
- Avoid interrupting the user's sleeping hours.
- Remain silent when there is nothing meaningful to communicate.
- Initiate conversations only when there is a relevant reason.
- Adjust the frequency based on user preferences and resource consumption.

### Platform Compatibility

- MausBot
- Other AI agent platforms that support scheduled prompt execution.

For MausBot, ensure the application remains running for scheduled executions to occur.
