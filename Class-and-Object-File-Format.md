The classes file (`funstuff/sub/classes.ini`) and the Object files (contained in `funstuff/sub/pony.d/`) are both INI-like files.

##Object Files##
Object files follow the format shown below:

    ; I'm a comment
    # I'm also a comment
    [Object Name]
        flags=<flag 1> <flag 2> ... <flag n>

Object files map names to classes by way of flags. Each flag entry indicates a group that is normally considered to be a part of. For example a chair might look like the following

    [chair]
        flags=unliving haslegs furniture

You can have multiple object files to help keep things tidy. Simply place the files in pony.d and they'll all be loaded in. Duplicates will behave strangely unless they're identical, so make sure you only name an object once across all of the files.

##Class Files##
Class files follow the format shown below.

    ; I'm a comment
    # I'm also a comment
    [classname]
        line=<flag 1> !<flag 2> ... <flag n>
        file=<filename>

A given class should have at least one of `line` or `file`, though it can have both and you will get the cumulative behavior.

`line` should be a space-delimited list of flags that are required to be a part of this class. You can use an ! in front of a flag to indicate that items with this flag are NOT part of this class. For example, we can select just adult horses with the `line`:

    [adulthorse]
        line=horse !foal

'file' behaves a bit differently. `file` should be a single filename, without any path information. This will load a file from the `funstuff/subs` folder and add each non-blank line to the associated class. As an example, to load quick set of colors in, create a file called `funstuff/subs/colors.txt` and put the following in it:

    red
    orange
    yellow
    green   
    blue
    indigo
    violet

Then add the following class to `classes`

    [rainbowcolors]
        file=colors.txt

Going forward, gummy will now substitute one of the colors of the rainbow whenever `%rainbowcolors` would be sent by Gummy, such as in a say:

    < Forward Bias> !gb say My favorite color is %rainbowcolors.
    < Gummybot> Nom! (My favorite color is green.)