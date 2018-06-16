# ttMsg
This exposes some parts of the available data to the users.

This currently works with:
- Welcome messages
- Farewell messages
- Tags
# Documentation
## User related
- `{u.mention}` - Mentions the user.<br>
- `{u.name}` - Returns the user's username.<br>
- `{u.discrim}` - Returns user's 4digit number.<br>
- `{u.id}` - Returns user's ID.
- `{u.tag}` - A convenience shortcut for `{u.name}#{u.discrim}`.
## Server related.
- `{g.name}` - Returns the server name.<br>
- `{g.id}` - Returns the server ID.
- `{g.channels}` - Channel count of the server.
- `{g.members}` - Member count of the server.