# `/creply`, `/cr`

- This command provides an easy way to send a private message back to the last person who sent you a private message, similar to the `/r` command on some spigot/paper servers.
- To avoid accidentally replying to the wrong person, the recipient will only be updated 0.5 seconds after you receive the message.
    - You can adjust this setting using `/cconfig clientcommands minimumReplyDelaySeconds set <value>`.

## Usage

```
/creply <message>
/cr <message>
```