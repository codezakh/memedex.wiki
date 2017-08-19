To go to the admin panel, go to the /admin route , for example memedex-app.herokuapp.com/#/admin. From there, you can make changes to both users and memelists. I did not add a panel for changing memes because I only have a limited number of uses for the microsoft cognition api and I was afraid I would not have enough for testing.

Only the admin user can access the admin panel. The admin user has username: admin and password: admin. Any other user will be redirected to the login page.

## Tips for using the admin panel
Dont edit or delete the admin user.

For ordinary users (alice, bob, charlie), you can edit their usernames, passwords, and add favorites.
To add a favorite to a user, copy the id of the user you want to favorite, and paste it into the box which has placeholder text "type id of user to favorite, then click button". The click the "Add favorite" button. Every user has their own add favorite button, so if you want to add a user to charlies favorites, you would use his button. 

The same process works for memelists. 