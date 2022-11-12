# Project Planning State Shape

# Slices of State

## Home Page, non logged in user
* state: {
>* session: {}
>* focusedUser {}
>* current_user_dms {}
>* dm_room : {}
>* current_user_servers: {}
>* currentServer: {}
>* selectedChannel: {}
* }

## After Logging In
* state: {
>* session: {user: {id, username, profile_picture, owned_servers: [owned_servers], servers: [joined servers], dm_rooms: [dm rooms], messages : []}}
>* current_user_dms {dm_rooms: [all of the current_users dm rooms]}
>* dm_room : {}
>* focusedUser {}
>* current_user_servers: {servers : [servers that the user owns/joined]}
>* servers : {}
>* currentServer: {}
>* selectedChannel: {}
* }

## After Clicking on a server button from the nav list will automatically select the first channel in server
* state: {
>* session: {user: {id, username, profile_picture, owned_servers: [owned_servers], servers: [joined servers], dm_rooms: [dm rooms], messages : []}}
>* current_user_dms {dm_rooms: [all of the current_users dm rooms]}
>* dm_room : {}
>* focusedUser {}
>* servers : {}
>* current_users_servers: {servers : [servers that the user owns/joined]}
>* currentServer: {server: {id, name, description, members, owner_id, channels: [all channels in server]}}
>* selectedChannel: {channel: id, name, desc, messages: [all messages in the channel]}
* }

## After clicking on a user from the user list in the server
* state: {
>* session: {user: {id, username, profile_picture, owned_servers: [owned_servers], servers: [joined servers], dm_rooms: [dm rooms], messages : []}}
>* current_user_dms {dm_rooms: [all of the current_users dm rooms]}
>* dm_room : {}
>* focusedUser {id, name, username, profile_picture}
>* servers : {}
>* current_users_servers: {servers : [servers that the user owns/joined]}
>* currentServer: {server: {id, name, description, members, owner_id, channels: [all channels in server]}}
>* selectedChannel: {channel: id, name, desc, messages: [all messages in the channel]}
* }

## After clicking on a DM room with a user
* state: {
>* session: {user: {id, username, profile_picture, owned_servers: [owned_servers], servers: [joined servers], dm_rooms: [dm rooms], messages : []}}
>* current_user_dms {dm_rooms: [all of the current_users dm rooms]}
>* dm_room : {id, user1_id, user2_id, user1_active, user2_active, messages: [all messages between the 2 users in the room]}
>* focusedUser {id, name, username, profile_picture}
>* servers : {}
>* current_users_servers: {servers : [servers that the user owns/joined]}
>* currentServer: {server: {id, name, description, members, owner_id, channels: [all channels in server]}}
>* selectedChannel: {channel: id, name, desc, messages: [all messages in the channel]}
* }

## After clicking on explore button
* state: {
>* session: {user: {id, username, profile_picture, owned_servers: [owned_servers], servers: [joined servers], dm_rooms: [dm rooms], messages : []}}
>* current_user_dms {dm_rooms: [all of the current_users dm rooms]}
>* dm_room : {id, user1_id, user2_id, user1_active, user2_active, messages: [all messages between the 2 users in the room]}
>* focusedUser {id, name, username, profile_picture}
>* servers : {* state: {
>* session: {user: {id, username, profile_picture, owned_servers: [owned_servers], servers: [joined servers], dm_rooms: [dm rooms], messages : []}}
>* current_user_dms {dm_rooms: [all of the current_users dm rooms]}
>* dm_room : {id, user1_id, user2_id, user1_active, user2_active, messages: [all messages between the 2 users in the room]}
>* focusedUser {id, name, username, profile_picture}
>* servers : {all servers in db}
>* current_users_servers: {servers : [servers that the user owns/joined]}
>* currentServer: {server: {id, name, description, members, owner_id, channels: [all channels in server]}}
>* selectedChannel: {channel: id, name, desc, messages: [all messages in the channel]}
* }}
>* current_users_servers: {servers : [servers that the user owns/joined]}
>* currentServer: {server: {id, name, description, members, owner_id, channels: [all channels in server]}}
>* selectedChannel: {channel: id, name, desc, messages: [all messages in the channel]}
* } 