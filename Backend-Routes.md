# Users
 * [GET] /users/:userId - to render a single user
 * [GET] /users/servers/:serverId - to render all users on that server
 * [PUT] /users/:userId - to update a single user
 * [DELETE] /users/:userId - to delete a single user
 * [POST] /users - to create a single user

# Servers
 * [GET] /servers/:serverId - to render a single server
 * [GET] /servers - to get all servers
 * [GET] /servers/serverInvite/:serverInvite - to get the server by invite
 * [GET] /servers/byUser/:userId - to get a user's servers
 * [PUT] /servers/:serverId - to update a server
 * [DELETE] /servers/:serverId - to delete a server
 * [POST] /servers - to create a server
 * [POST] /servers/joinServer - to join a server based on invite

# Channels
 * [GET] /channels/:channelId - to render a specific channel
 * [GET] /channels/byServer/:serverId - to get all the channels for a specific server
 * [POST] /channels - create a channel 
 * [PUT] /channels/:channelId - updating a channel
 * [DELETE] /channels/:channelId - deleting a channel

# Messages
* [GET] /messages/channels/:channelId - to render all messages under channel
* [POST] /messages - to add message
* [PUT] /messages/:messageId - to update user's message
* [DELETE] /messages/delete/:messageId - to delete user's message