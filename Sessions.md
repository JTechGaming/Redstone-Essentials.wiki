A session is basically a collection of data bound to a specific world or server.
An example of data stored in a session is one of your pings.
All sessions get stored on your client in `/config/redstonecomptools/sessions.json`
When you load a world with a session bound to it, things like selections and pings that belong to your client will be loaded in.

_Note: Selections of other players that were shared in multiplayer do **not** get stored on your client, but on the client of the owning player. When you join the server, and that player is offline, you will not be able to see those selections until that player joins the server again, which will automatically share the selections again._

_In the future, support for sharing selections between sessions will be supported, but is not available as of now._

# Features that utilize sessions
* Pings
* RTBO Selections

_Note: This list is not final and is bound to be updated once new features start adopting sessions._