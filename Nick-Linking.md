Gummy is capable now of knowing which groups of nicknames you want to treat as one “user”. Currently this only affects memos, but it can be used by people who have a lot of nicks and would like to have their memos delivered to them everywhere. **This will only work with nicks that are registered with NickServ, so make sure you register before you start!**

### To link two nicks do the following:

1. Switch to your “Master” nick. `/nick ForwardBias`
1. Issue a link create command. `!gb link create`
1. Switch to your “alternate” nick. `/nick ForwardBias|drawing`
1. Request to join the group with the link join command. You can use any nick in the group for your request. `!gb link join ForwardBias`
1. Switch to any nick already in the group (the master is a good choice.) `/nick ForwardBias`
1. Authorize the request to join the group with the link auth command. `!gb link auth ForwardBias|drawing`
1. Repeat steps 3 through 6 for all of the nicks you want to group together.

If you are connected to a system that uses the new Discord helper, you can join your Discord account and receive memos by sending a message with the following syntax:

    <@ mention for Discord Gummy> join <any nick in the group>

And then follow the instructions gummy provides to finish the link.