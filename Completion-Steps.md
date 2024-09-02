> [!Important]
> While this is here, the completion steps are UNFINISHED! Please do no start working on them until the application is officially announced as open

## Introduction
There are a few categories of issues that need to be fixed. They are (mostly) of equal importance for the sake of the application, but vary drastically in difficulty and scope. For the more difficult issues, there are included hints. Viewing the hints will have no effect on the acceptance chance of your application, and is in fact encouraged. However, you are free to try and solve issues without hints if you wish to challenge yourself.

### Visual Typos
These issues are the most minor, and are by far the easiest to fix. They have no effect on the actual functionality of the code.  
The list of the visual typos is included below.
- The button you press when starting the game is named incorrectly. Please make the name better reflect what the button does
- The tab name misspells ChessBots, please fix this blasphemy

### Functional Typos
These typos are a bit more serious. They are harder to identify, and cause tangible bugs. The typos themselves will not be listed, but the issues they cause will.  
The list of issues caused by functional typos is included below.
- For some reason, both players are playing X. Make it so that they play their correct piece

### Broken Imports
At the top of every file is a good few lines where you import every outside class you use within that file. Sometimes you rename a file or class, or maybe just forget the import. Now you have the dreaded *Red Squiggly*! These shouldn't be too hard to fix as long as you read what the squiggly is telling you.

### API and WebSocket issues
These issues are caused by a larger variety of problems than just typos, and the solutions will be just as varied. Good luck! (Make sure to check the hints if you get stuck).

### React Shenanigans
If you are new to React, or even front-end in general, these may seem like black magic at first. I suggest carefully reading through all the client files, and trying to fully understand the flow. (You may also want to look into things like state and useEffect).
- The alignment of the board is all wacky. Try to center it