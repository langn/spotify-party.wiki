![](https://image.prntscr.com/image/pC_7PiAqTXyYagjc36vY1g.png)

This design is the design for the classes and relationship between the domain and user objects in my project.

Essentially there are three user types:
 - The anonymous user, who can join a party without an account
 - The logged in user, who can connect their Spotify accounts, as well as join any party
 - The party host, who has admin control over their party

Additionally, there are three domain objects:

 - The party, which contains a playlist and a list of guests
 - The playlist which contains a list of songs
 - The songs which have a songID, a songName, and integer representing how popular they are

The relationships between these objects is shown in the diagram above.
