## 1. Servers
### CREATE
- As a logged in user, I would like to create a server in which other users can join and post messages.

#### Acceptance Criteria: I should be able to...
- Click an 'add server' button on the home page that will display the steps for creating a new server.
- In the UI for creating a server, have the ability to choose an image for the server Icon.
- Know whether or not the upload for the image server icon was successful or not.
- Enter a title for the server.
- Receive an error message if my title is not valid.
- Cancel creating the server if I change my mind.
- Click a button to create the server.

### READ
- As a logged in user, I should be able to see all the servers I created and all the servers I have joined.

#### Acceptance Criteria: I should be able to...
- To see all the servers that I have joined.
- Click on the server Icon on the sidebar, and my main page should change to the server page which shows the available channels, the users who joined server on the right hand side (username and profile picture), and a server detail button.
- See the server details after clicking the server details button.
- If a user is the owner of the server, after clicking the server button, they should have the ability to edit the server name.
BONUS - After clicking the server have the ability to invite other users to the server via hyperlink.

### UPDATE
- As a logged in a user, I want to be able to Update the details of a server I created.
#### Acceptance Criteria: I should be able to...
- Click a button on the server page to open up an edit server UI.
- Have the ability change the icon of my server.
- Have the ability to change the title of my server.
- Be alerted if the new title for my server is not valid.
- to see the properties changed in real time.

### DELETE
- As a logged in user, I want to be able to Delete a Server I have created.
#### Acceptance Criteria: I should be able to...
- See an option to delete the server in the server details UI.
- Have some sort of confirmation message that I want to  delete the server.
- Cancel and not delete the server.
- See the server disappear from my server list, and other users should see the server disappear from their list as well.

## 2. Messages
### Create
- As a logged in user, I should be able to post messages in Channels or Direct message rooms.
#### Acceptance Criteria: I should be able to...
- Click on a channel in a server that I have joined and see a text input box at the bottom of my app.
- Type a message / upload image, then click post.
- See an alert to tell me that I need to have text or an image uploaded before I can post.

### Read
- As a logged in user, I should be able to see the messages posted to a channel
#### Acceptance Criteria: I should be able to...
- Click on a server that I own/join, then click on a channel and see all the posts that were posted to that channel.
- Hover over posts that I have posted to see options to edit / delete the post.
- Click on my direct message tab to see all the users who have DM'd me, then click on a user and view the messages between us.

### Update
- As a logged in user, I should be able edit the message that I have made.
#### Acceptance Criteria: I should be able to...
- Able to tell a message posted belongs to the user by a UI Element.
- Click on the UI element and be able to the Text in my post.
- Post is updated as the edit is submitted.

### Delete
- As a logged in user, I should be able to delete a message that I have posted.
#### Acceptance Criteria: I should be able to...
- Select a an option in the Message UI element to delete a message.
- See a confirmation box asking if I want to delete the message.
- Able to cancel the delete if I change my mind.

## 3. Channels
### Create
- As a logged in user, I should be able to create channels in servers I have created.
#### Acceptance Criteria: I should be able to...
- If I am the server owner, I should be able to click a button to create a new channel in the server.
- If I am not the server owner, I should not be able to create a new channel in the server.
- When I click the button to create a channel I should see a modal with the necessary forms to create a new Channel.
- I should be able to cancel creating the channel if I change my mind.


### Read
- As a logged in user, I should be able to see the channels that are in a server.
#### Acceptance Criteria: I should be able to...
-If I Join a server, I should be able to see all the channels in the server.
-If I am the server owner, I should be able to see the options ui element on the channels.
- If I am not the server owner, I should not be able to see options ui element on the channels.

### Update
-As a logged in user and server owner, I should be able to update the info for channels in a server.
#### Acceptance Criteria: I should be able to...
- Click options ui element on a channel to open up an edit modal.
- Update modal should have an input for text and a cancel and submit button.
- Update Modal should have form validation that prevents me from submitting an empty field.

### Delete
- As a logged in user and server owner, I should be able to remove channels from a server.
#### Acceptance Criteria: I should be able to...
- Click options ui element on a channel to open up a modal with a delete option.
- Delete Modal should have a confirmation window to confirm to delete.
- Delete Modal should close and delete the channel from the channel list when deleted.

## 4. Direct Messages
### Create
- As a logged in user, I should be able to select another user to start a direct message room with.
#### Acceptance Criteria: I should be able to...
- Click on a user's Icon to see an option menu pop up.
- Select Direct message option to start a message room with user.

### Read
- As a logged in user, I should be able to see the select the direct message rooms I am a part of.
### Acceptance Criteria: I should be able to...
- Select the direct message rooms I am a part of.
- See the messages posted by both users in the room.
- See an options UI element from the direct message rooms I am a part of.

### Update
- As a logged in user, I should be able to update the list of my current DM rooms.
### Acceptance Criteria: I should be able to...
- Choose to leave a DM room. The other user should still see the DM room I just left on their list.
- When I leave a DM room, and rejoin, the messages posted should still exist.






