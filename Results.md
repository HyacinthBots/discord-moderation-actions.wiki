### Action Results
This is an enumeration that is present in all outputs from the actions. It has 3 ordinals, indicating different outcomes to the user
* ACTION_SUCCESS - Indicates the action has succeeded
* ACTION_FAIL - Indicates the action has failed
* NULL_GUILD - Indicates that the location the command was run in was null. These commands require a guild, so this is classed as an action fail if it occurs

### Dm Results
This is an enumeration present only in successful outputs from actions. It has 3 ordinals, indicating different outcomes for sending a Dm
* DM_SUCCESS - Indicates the Dm was sent to the user successfully.
* DM_FAIL - Indicates there was an issue sending the Dm and as such it was not delivered. This is a common output when users have Dms off
* DM_NOT_SENT - Indicates that there was no attempt made to Dm the user

### Private Log Results
This is an enumeration present only in successful outputs from actions. It has 3 ordinals, indicating different out comes for sending a private action log message
* LOG_SUCCESS - Indicates the action log was sent successfully
* LOG_FAIL - Indicates there was an issue sending the log and as such it was not delivered
* LOG_NOT_SENT - Indicates that there was no attempt made to send an action log

### Public Log Results
This is an enumeration present only in successful outputs form actions. It has 3 ordinals, indicating different outcomes for sending a public log message to the channel the command was run in
* PUBLIC_LOG_SUCCESS - Indicates the action log was sent successfully
* PUBLIC_LOG_FAIL - Indicates there was an issue sending the log and as such it was not delivered
* PUBLIC_LOG_NOT_SENT - Indicates that there was no attempt made to send an action log

