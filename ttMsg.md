# ttMsg
This exposes some parts of the available data to the users.

This currently works with:
- Welcome messages
- Farewell messages
- Tags (2.1.0)
# Documentation
## User related
- `{u.mention}` - Mentions the user.<br>
- `{u.name}` - Returns the user's username.<br>
- `{u.discrim}` - Returns user's 4digit number.<br>
- `{u.id}` - Returns user's ID.
- `{u.tag}` - (2.1.0) A convenience shortcut for `{u.name}#{u.discrim}`.
## Server related.
- `{g.name}` - Returns the server name.<br>
- `{g.id}` - Returns the server ID.
- `{g.channels}` - (2.1.0) Channel count of the server.
- `{g.members}` - (2.1.0) Member count of the server.