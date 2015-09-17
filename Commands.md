#Table of Contents#
[Syntax](#command-list)

#Syntax#
Commands in this list follow a fairly basic syntax with a couple of basic notations.

    <value>
Text in angle brackets means you need to replace this with some value. The text tells you what that value should be.

    [optional thing]
Something in square brackets means that thing is optional. This may be a value, like `[<value>]` or a literal word like `[private]`.

    Thing1 | Thing2
Items separated by a pipe character (that's the `|` thing) are choices. You can only pick one of them.

#Command List#
Below is the list of various commands you can send to Gummy. He can do a lot of stuff, so I've broken it down into groups.

##Channel Support Functions##

###`memo <target> <text>`###
Sends a memo with `<text>` in it to `<target>`. Please see the [[Memos article|Memos]] for more discussion.

###`autogreet [<text>]`###
Sets your automatic greeting text to `<text>`. This will be sent every time you log in to the channel as your current nick or change to it... So long as you wait long enough between logging in/changing nicks.

If you send autogreet without `<text>`, Gummy will clear your autogreet.

###`link create | join <nick to join> | auth <nick to approve> | leave`###
Links two usernames together to allow joint delivery of memos. See [[Nick Linking]] for more discussion.

###`aka <nick>`###
Lists any known static aliases for a given `<nick>` as well as the last 5 nicks Gummy has seen the person use.

###`remindme <delay time> <time units> <message>`###
Causes Gummy to remind you about something after a specified amount of `<delay time>`. `<time units>` can be `m` for minutes, `h` for hours, or `d` for days. If you're online you'll be notified immediately, otherwise you will receive a memo next time you're active.

###`seen [<channel>] <nick>`###
Causes Gummy to emit the last time he heard from `<nick>`.

###`coolkids [<channel> | awwyeah]`###
Causes Gummy to hand out sunglasses to `<channel>` or the current channel and PM you everyone he's see talk in the last 10 minutes. `awwyeah` causes him to produce that list directly in the channel.

##Fun Things##
###`say <text>`###
Causes Gummy to say `<text>`.
###`do <action>`###
Causes Gummy to emote `<action>`.
###`roll <dice> <sides>`###
Causes Gummy to roll `<dice>` dice with `<sides>` on them.
###`nom [<target>]`###
Causes Gummy to latch on to your tail, or the tail of `<target>` if you provided one.
###`getitoff`###
Causes Gummy to let go of any tails he nommed on to.
###`om [add <text> | nom | skippy]`###
Causes Gummy to ponder the universe. Use `add <text>` to suggest a new contemplation, `nom` to contemplate the inner wisdom of nom, and `skippy` to return the a nugget of wisdom from Specialist Skippy.
###`crickets`###
Causes Gummy to take notice of the crickets.
###`dance`###
Causes Gummy to shake his groove thang!
###`whoswho`###
Causes Gummy to return a link to the list of known Tumblrs.
###`isskynet()`###
Causes Gummy to verify whether he is or is not Skynet.
###`telesay <channel> <text>`###
Causes Gummy to say `<text>` on `<channel>`.
###`teledo <channel> <action>`###
Causes Gummy to emote `<action>` on `<channel>`.

##Bot Support Commands##
###`help [<command>]`###
Causes Gummy to emit the list of commands he knows, or information about a specific `<command>`.
###`ping`###
Causes Gummy to do emit `pongs.` if sent in a private message. Useful for checking for memos.
###`ver`###
Causes Gummy to reports his version.
###`off`###
Can only be run by a channel op. Causes Gummy to shutdown. Once shutdown he must be restarted from the console, so use this command with care!