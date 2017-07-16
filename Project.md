Spotify Party is an application that solves the age old issue of who controls the Spotify playlist at a party. Spotify Party allows a party host to allow guests at their party to either anonymously or with an account, add tracks to the playlist. Users will be able to vote songs up/down to make this a democratic process. The host will have full veto power to skip or remove a song from the playlist that they do not want. The way that this will work in process, is that the party host logs into their Spotify account using OAuth (no Spotify Party account required). The app then gives them a room code, which they can share with their friends at the party. These friends then simply go to the desired room, and can look up and add music to the playlist. There will also be a private mode, where accounts are required so that the host has full control over who can add tracks to the playlist. The party host also will have control over a couple of admin features, like vetoing a track, banning explicit music, or setting a timeout for how frequently individual guests can suggest songs (by IP). The app may also integrate with other social networking elements like Facebook in order to help make the process of sharing the room code easier. Additionally, once the party is over, the app will give the user the choice to save the awesome playlist that they have just listened to, as well as an option to share the playlist on Facebook for all of the friends that want to relive the experience.  

Problem Statement: At a certain point in a party it becomes very difficult to suggest music. This can be caused by party size, level of inebriation, phone lock screens, or a host that would rather socialize than cater the musical whim of every guest.

Proposed Solution: Responsive web application that allows guests to add music to the playlist through the host's account. Spotify does not support collaborative playlists via their API, so the user would give permission to Spotify Party to access and modify their playlist data. This way anyone at the party, even those without Spotify can suggest songs on behalf of the host. Suggested songs can be liked or disliked to move them up in the playlist, or remove them if they are disliked enough. Additionally the host has a few tools, like the power to ban explicit music, or veto any song. The idea is that this is mostly a hands off process for the host, and puts the power of music selection into the hands of the guests. 

Potential domain objects:  
 - Parties (So that many different groups can use the app at once)
   - has a playlist (one to one)
   - has songs being voted on (many to one)
   - has a host
   - has guests
 - Playlists (To store the songs)
   - has songs (many to one)
   - is the playlist for a party (one to one)
   - allows different roles to edit differently
 - Songs
   - has a title
   - has a content rating
   - has a score of likes/dislikes by guests
   - is in a playlist (many to one)
   - can be voted on in a party (many to one)
Potential human users:
 - Host
   - In charge of the party
   - Uses their Spotify account via OAuth to manage the playlist
   - Admin control over their party
   - Can add songs that override suggested songs
   - Can remove users from private party
   - Can remove songs from the playlist
   - Related to logged in guests by having them in their party (one to many)
   - Related to anonymous guests by having them in their party (one to many)
   - Has a party (one to one)
   - Can add songs (one to many)
 - Logged in guest
   - Can join a party if that party is invite only
   - Can suggest songs
   - Can vote on songs
   - Related to host user whose party they are in (one to one)
   - Related to other guests by being in the same party (one to many)
   - Is in a party (many to one)
   - Can add songs (one to many)
 - Anonymous guest
   - Can only join public parties
   - Can suggest songs
   - Can vote on songs
   - Related to the host user whose party they are in (one to one)
   - Related to other guests by being in the same party as them (one to many)
   - Is in a party (many to one)
   - Can add songs (one to many)



