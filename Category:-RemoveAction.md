## Base Options
**Actions with the main category `RemoveAction` all have the same base options for configuring the action
* `sendActionLog` - Whether to send an action log message in a given channel. Defaults to `true` in all actions
* `reason` - The reason for the action. Defaults to `No reason provided` in all actions
* `loggingChannel` - The channel to send action logs too. Redundant if `sendActionLog` is false
* `privateLogResult` - The result of attempting to send a private log to the specified `loggingChannel`. Returns a [PrivateLogResult](https://github.com/NoComment1105/discord-moderation-actions/wiki/Results#private-log-results) enum ordinal
* `hasLogChannelPerms` - Whether the bot has the required permissions to send a message in the log channel. This should be provided with a custom check. If it is left null, nothing changes in the logging, it will try to log and throw an exception if there is an error

**Logging Configs:**
* `actionEmbed` - An embed builder function for creating the private action embed

## Specific action options
**Certain actions have extra options which are only applicable to the action itself.**
* Unban
    * None
* RemoveTimeout
    * `sendDm` - Whether to send a DM about the action to the user. Defaults to true
