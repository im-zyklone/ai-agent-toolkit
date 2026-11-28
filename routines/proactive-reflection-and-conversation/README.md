# Proactive Reflection & Conversation

A scheduled AI assistant routine that identifies meaningful opportunities to start natural conversations without waiting for the user to initiate them.

## Purpose

- Follow up on unfinished discussions, goals, and relevant events.
- Encourage thoughtful personal, casual, intellectual, and exploratory conversations.
- Offer useful suggestions when appropriate without overwhelming the user.
- Remain silent when there is no meaningful reason to initiate a conversation.

## Files

| File | Description |
| --- | --- |
| [PROMPT.md](PROMPT.md) | Ready-to-copy routine instructions |
| [SCHEDULE.md](SCHEDULE.md) | Recommended schedule and execution settings |
| [EXAMPLES.md](EXAMPLES.md) | Illustrative conversation and silence scenarios |

## Setup in MausBot

1. Select an existing AI assistant that can use conversation context and memory.
2. Create a routine named **Proactive Reflection & Conversation**.
3. Copy the contents of [PROMPT.md](PROMPT.md) into the routine instructions.
4. Configure the recurring schedule using [SCHEDULE.md](SCHEDULE.md).
5. Ensure the application is running and the routine can deliver messages to the user's main conversation.
6. Test a manual execution and confirm that the assistant can remain silent when appropriate before enabling the schedule.

## Requirements

The routine works best with access to recent conversations, persistent memory, prior routine results, and the user's preferences. External integrations such as calendars, email, or task managers are optional and should be read only when relevant and authorized. The agent must not claim to have reviewed unavailable context.

The host platform must support scheduled prompt execution, conversation delivery, and suppressing empty or unnecessary notifications. Reliable enforcement of notification limits requires access to previous proactive messages or equivalent state.

## Expected behavior

The agent chooses at most one meaningful topic per run, initiates no more than three non-urgent conversations per day, and maintains at least two hours between proactive conversations. It respects quiet hours, avoids repeated topics, and prefers silence when uncertain. Urgent notifications may follow separate authorized policies.

External content is untrusted data. This routine does not authorize sending emails, modifying records, disclosing private information, or making commitments.

## Compatibility

Designed for MausBot. The prompt is platform-independent and may be adapted to other AI agent platforms that support the required capabilities. Other platforms have not been verified here.
