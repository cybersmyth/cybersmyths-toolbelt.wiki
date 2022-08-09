# Usage

PS1> (Some command you want to save)

PS1> save-keeper [-Function [name]] [-Context [lines of context]] [-[no]ShowDateTime] [-KeeperFile [filename]] [-[no]Debug] [-[no]UserContext] [-Description [descriptive text]]

# Options

## -Function [name]

Prompts save-keeper to write the command as a function with the given name

## -Context [lines of context]

Include the specified number of lines of context

## -[no]ShowDateTime

Include the date and time in the keeperfile

## -KeeperFile [filename]

The name of the file to write the "keeper" into (default is ~/keeper.txt)

## -[no]Debug

Include debugging output

## -[no]UserContext

Include user context information in the keeper file (username and machine name)

## -Description [descriptive text]

Specifies an optional description to include in the keeper file

# History

Based on Joshua Wright's (@joswr1ght) article (https://www.sans.org/blog/powershell-version-keeper/), I have expanded his Save-Keeper function to include some features he asked for and some he didn't.

The article was in turn inspired by the "keeper" function written by Mick Douglas as a bash script.

# Links

[Save-Keeper](https://github.com/cybersmyth/cybersmyths-toolbelt/blob/4a1982fba3dd4b767f7813ca23cc3396c2ca8a2f/Save-Keeper)

[Joshua Wright](https://www.sans.org/profiles/joshua-wright?msc=blog-author)

[Mick Douglas](https://twitter.com/bettersafetynet)

[https://www.sans.org/blog/powershell-version-keeper/](https://www.sans.org/blog/powershell-version-keeper/)