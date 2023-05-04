# mod.js

`mod.js` is a slash command.

## Usage

### /mod clear-channel [channel(optional)]
command for mods to clear all messages in a channel.

### /mod announcement [message][channel(optional)]
command for bot to send a message.

### /mod delete-all-queue
command to clear all the queue in `data.json`.

## What it does
while user type `/mod` there will be 3 different options:

- /mod delete-all-queue
> - read the `data.json` file and make all the queues an empty list.
> - write all the empty list to `data.json`.

- /mod clear-channel
> - get the target channel.
> - if there are no target channel.
> > - set the channel to where the command is used.
> - delete all the messages in that channel.

- /mod announcement 
> - get the message.
> - get the target channel.
> - if there are no target channel.
> > - set the channel to where the command is used.
> - send the message to the channel.