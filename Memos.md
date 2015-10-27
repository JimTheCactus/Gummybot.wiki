Gummy’s memo system is fairly complex and allows for a wide range of tasks. Below are a few neat things you can do with it.

###Basic memos###
Simply sending `!gb memo <target> <text>` will cause gummy to memo someone the next time they speak in the channel or talk to gummy directly. If they’re a part of a group, it will deliver the memo to any nickname in that group. You can suppress this behavior and make him send the memo to just that one nickname by starting the nickname with a `-`.

For example:  
`!gb memo ForwardBias Yo dawg` This will deliver to ForwardBias and ForwardBias|drawing  
`!gb memo -ForwardBias Yo dawg` This only will be delivered to ForwardBias and not ForwardBias|drawing  
###Private Memos###
Gummy is capable of delivering memos directly to someone via a PM. To send a private memo, simply PM gummy the memo command.

For example:  
`/msg Gummybot !gb memo ForwardBias Sounds good, let’s meet at my place at 7:00.`

This will deliver directly to ForwardBias (or another nick in his nickgroup) via PM next time Gummy sees him say something in channel or he talks with Gummy directly.

###Delivery Notices###
Gummy will send a delivery notice any time a memo is delivered to someone in a place he doesn’t believe you can see it. All private memos will produce a delivery notice, and if you’re not logged into the channel when the memo was delivered, a delivery notice will be sent to you as well.

###Checking for Memos Privately###
Gummy can be PMed with the word `ping` and he will respond with pong. With that said though, this counts as a message for memo delivery, so you can use it to make Gummy deliver any memos for you without having to actively speak in the channel, or even join it!

###Aggressive Memos###
*(Dev Only)* Gummy can be told to deliver memos aggressively, meaning that he will deliver them the moment he sees someone log in or change to the specified nickname. This can make it easier to deliver memos to lurkers, but runs the risk of delivering a memo to someone who isn't at the keyboard and simply had a connection issue.

To do an aggressive memo, put an exclamation mark between the memo command and the nickname

For example:  
`!gb memo ! ForwardBias Yo dawg` Will deliver to ForwardBias (or anyone in his nick group) as soon as he logs in.  
