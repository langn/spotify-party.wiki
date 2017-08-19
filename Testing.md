Steps specified on project requirements Google doc:  

Note: [Project home page can be found here](https://summer2-webdev-assignments.herokuapp.com/)

i. Login as alice/alice. Now go to the profile and click on the users icon. Search for the user "admin" and follow them. You will now see that alice is a follower of admin. 
 
ii. Either go to an existing party (enter code: BJgLH7BuZ on the home screen), or create a new one. Now click the plus button to go to the search page. Enter a song name, and the Spotify API will be queried for that song. Click on any of the results to view a more detailed page including a list of parties that feature that song.  

iii. Described above  

iv. Go to the profile page and click on the songs button. This will show all of the parties that this user is either the host of a guest of.  

v. Go to the profile page and click on the users button. This will show all of the users that this user follows.

vi. A user can vote on a song in a party (only once per user per song per party, which used a fairly complex DB relationship). This can be done by clicking the thumbs up or thumbs down button, which will change the votes number displayed, which will persist in the DB. (The verification logic is all server side).  

vii. A song can be added to a party by clicking on the plus button from the song search results screen. This song will now appear on the screen describing that party.  

viii. Login as the user admin/admin. Now, click on the admin link from the home page. To create a user, click on the plus button and enter the required info. If the info is insufficient the server returns a 400 and angular notifies the admin that they need more info. It also will prevent a duplicate username from being created (returns a 409). Angular also notifies the admin of this. Create the user by clicking the create user button.  

ix. The previously mentioned admin page lists all of the users.  

x. To edit/update a user, click on the right arrow that matches with that user's name. From here, the admin can change any property, including username, password, and role (things that a normal user cannot change themselves)

xi. An admin can remove a user by either clicking the delete user from the user edit page, or by clicking on the delete symbol in the user list.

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
