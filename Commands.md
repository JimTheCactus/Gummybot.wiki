#Syntax#
Commands in this list follow a fairly basic syntax with a couple of basic notations.

    <value>
Text in angle brackets means you need to replace this with some value. The text tells you what that value should be

    [optional thing]
Something in square brackets means that thing is optional. This may be a value, like [<value>] or a literal word like [private].

    Thing1 | Thing2
Items separated by a pipe character (that's the '|' thing) are choices. You can only pick one of them.

#Command List#
Below is the list of various commands you can send to Gummy. He can do a lot of stuff, so I've broken it down into groups.

##Channel Support Functions##

###`memo <target> <text>`###
Sends a memo with `<text>` in it to `<target>`. Please see the [Memos article](Memos) for more discussion.

###`autogreet [<text>]`###
Sets your automatic greeting text to `<text>`. This will be sent every time you log in to the channel as your current nick or change to it... So long as you wait long enough between logging in/changing nicks.

If you send autogreet without `<text>`, Gummy will clear your autogreet.

###`link create | join <nick to join> | auth <nick to approve> | leave`###
Links two usernames together to allow joint delivery of memos. See [Nick Linking](Nick-Linking) for more discussion.

###`aka <nick>`###
Lists any known static aliases for a given `<nick>` as well as the last 5 nicks Gummy has seen the person use.

###`remindme <delay time> <time units> <message>`###
Causes Gummy to remind you about something after a specified amount of `<delay time>`. `<time units>` can be `m` for minutes, `h` for hours, or `d` for days. If you're online you'll be notified immediately, otherwise you will receive a memo next time you're active.

###`seen [<channel>] <nick>`###
Causes Gummy to emit the last time he heard from `<nick>`.

nom [<target>]
crickets
do <action>
off
roll <dice> <sides>
teledo <channel> <action>
getitoff
isskynet()
help [<command>]
say <text>
telesay <channel> <text>
yourip
ver
coolkids [<channel> | awwyeah]
om [add <text> | nom | skippy]
ping
dance
whoswho
