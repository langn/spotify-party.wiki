Use Case 1:
To follow a user, go to the profile page, and click on the users icon.
This page shows the currently followed users. To follow a user, click on the plus button to search for a username.
(You can use admin or any user that you decide to create)
You can follow this user by clicking the follow user button.
You will now see that user on the list of followed users.

Use Case 2:
To create a party, click on the "Create a Party" button on the home page. This has created a party domain object, with the given user as the "host" property (using an embedded schema). After adding a song via the steps below, one can also vote the song up or down (only once per song per user to prevent spamming). 


Use Case 3:
From here you can query the Spotify API for songs. To add a song, after searching click on the plus button to add that song to the party. If you would like to see more details about the song, click on the name of the song from the search results page. The song is now related to the party and will show up in the party list.


Use Case 4:
The song search described earlier queries the Spotify API and displays a summarized list of results (which is cached so that when you go to the details view it does not remove the results from earlier)

User Case 5:
To view more details about this a song, click on it in the list. This pulls data from API for the detailed info about the song, as well as data from the local database providing a list of parties that that song has been added to (in case you want to collaborate in parties of users that have similar musical taste to your own)

User Case 6:
Mentioned before, from the profile page, you can click on the music icon to see all parties that the user is either the host of or is a member of. The profile page itself allows the user to change their name, (especially useful if they created their account via the Spotify OAuth2 system implemented using Passport) Authenticating an account through Spotify can add the user's access token for use in moving songs from a party into a Spotify playlist. (This part is not implemented yet, although the Spotify authentication is, and users can create their accounts using a Spotify account instead of a local account)