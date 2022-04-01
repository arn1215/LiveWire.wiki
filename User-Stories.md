## Servers

- As a logged in user, I want to be able to see all of the servers I've joined so I can chat with the different communities I belong to.
      
    * If I am logged in, I want to see a sidebar containing all of the servers I am a member of at all times. 

- As a logged in user, I want to be able to create servers so I can create channels and chat with other users.    
    
    * Given that I have clicked a create server button I should be prompted to enter server information. 

    * When I am creating a server I should be able to add a title and image for that server. 
       
    * I should be able to create multiple servers. 

    * Upon successful creation of a server I want to see that server populate on the left hand side 
       
- As a logged in user, I want to be able to delete my servers.

   * Given that I am viewing all of my servers in the sidebar, I want to be able to click a button on one and be given the option to delete it.

- As a logged in user, I want to be able to edit my servers.
        
    * When scrolling over the servers that I've created I want to see an option to edit the server info. When clicked I want to be prompted to edit the server title or icon

## Channels

- As a logged in user, I want to be able to create channels.

   * By clicking a "Create Channel" button, I will be able to enter information and create a channel.

- As a logged in user, I want to be able to edit channels.

   * By clicking a "Update Channel" button, I will be able to enter information to alter a channel.

- As a logged in user, I want to be able to view channels.

   * By selecting a server, I will be able to view a list of channels associated with a specific server.

   * By selecting a specific channel, I will be able to view the specific channel and associated chat.

- As a logged in user, I want to be able to delete channels.

   * By clicking a "Delete Channel" button, I will be to delete a channel if I am the owner of the channel.

## Chat

- As a logged in user, I want to be able to see recently posted chats so I can keep up to date on channel discussions.

	* Given that I have selected a server in the left column and a channel in a middle column, can see all posts in chronological order

	* If I have not read the latest updated posts in channel, then the channel name will be highlighted

	* Given that I have selected a channel and viewed all the contents, the channel name will not be highlighted

- As a logged in user, I want to be able to add a new post to the channel discussion so that I can contribute to the discussion.

	* Given that I have selected a server and channel, I can enter a post in a text field at the bottom of the chat that has the channel name as a placeholder.

- As a logged in user, I want to be able to edit my posts in a chat channel.

	* Given that I am viewing the channel, if I hover over my chat I should see the chat div highlight and an update icon appear on the far right side of the chat.

- As a logged in user, I want to be able to delete my posts in a channel.

	* Given that I am viewing the channel, if I hover over my chat I should see the chat div highlight and a delete icon appear on the far right side of the chat with the edit icon.

## DMs

### Make(create) private DM channels between two users.

- As a logged in user, I want to be able to create a private channel to message between myself and another user.
  - While on `/channels`:
    - I can create a private messaging channel by clicking the username and then be directed to `/channels/@me/:id`.
        - So that I can start chatting with the user privately.

### Deleting and Editing DMs

- As a logged in user, I want to be able to delete and edit my direct channel.
  - While on `/channels/@me/:id`:
    - I can edit/delete a DM channel.

### Viewing DMs

- As a logged in user, I want to be able to view my DMs.
  - While on `/channels/@me`:
    - I can see all the DM channels I am apart of.

