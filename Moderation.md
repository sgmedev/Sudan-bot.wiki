## Commands
- `.set`
    - `badwords`: Lists bad words
        - `add <word>`: Adds a word to bad words list
        - `remove <word>`: Removes a word from bad words list
    - `muterole <role>`: Sets the role given to muted people
    - `badwordswarn <duration>`: Sets the duration of warn for saying bad words
    - `mutethreshold <threshold>`: Sets how many warns someone can have before being muted
    - `banthreshold <threshold>`: Sets how many warns someone can have before being banned
- `.i <incident>`: Gives information about an incident
- `.h <member>`: Shows history of a member
- `.warns`: Shows your own warns
- `.pu <people> [punishment] [duration] <reason>`: Punishes people  
    Arguments:
    - `people`: The people who were involved  
    - `punishment`: The punishment. default: none  
        Punishments:
        - `note`: Has no effect but appears on their history
        - `warn`: Same as note but counts towards thresholds
        - `mute`: Adds the mute role, you need to set the overrides of your mute role manually
        - `kick`: Kicks from the server
        - `ban`: Bans from the server
    - `duration`: How long the punishment will last. Not applicable for kick. default: forever
    - `reason`: The reason for the punishment
    - `ref`: The link to where the incident happened, set by replying to a message with the command. default: the last message in the current channel