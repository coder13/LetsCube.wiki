Welcome to the LetsCube wiki!

It may get confusing how this webapp works, so I have some documentation here.

## Data flow

This may get reworked for the future but for now:

The server stores all rooms in MongoDB. Each room tracks it's users and their attempts. 
Users get authenticated through the [WCA](https://www.worldcubeassociation.org/) website using Oauth.

When a client loads, it connects to the socket server and asks for the user (`/api/me`). A 403 response from `api/me` will make the client assume it's not logged in.
When a client connects to the socket server, the server immediately sends the updated list of rooms. From there, the client displays them.

When a room loads