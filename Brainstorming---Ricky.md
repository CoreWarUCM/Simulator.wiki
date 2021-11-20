# Client capabilities

## Edit red-code
Simple code editor on the client that allows safely storing and editing programs for later use. Ideas for the editor:  
  * **Syntax highlight**, i.e color differently instructions from data and registers  
  * **Error detection**, i.e color red malformed instructions  

## Enter a tournament
Enter a tournament via a session tag _[ex: KAVL76]_ and submit program for competition

## Online play with extended game modes
Continuous multiplayer attack and defend games for out of tournament season gameplay activities.

# Server capabilities

## Able to run multiple tournaments at a time
## Support for extended game modes in online play
Extended game modes that add more of a gameplay aspect to the original Core War. Actual ideas for game modes:
  * Extra input register: Add a new register to the virtual computer for each player. Programs can read/write to it's player's register but the interesting part comes when players can manipulate the state of the register during the simulation at runtime. This allows for pre-planning a strategy that the player can tweak during execution.
## Save player progression
Award players some kind of progression with online game and store it on server database. Possible rewards:
  * Reputation score
  * Slowly unlocking program instructions so that more complex program require some experience to play. This has the added benefit of not overwhelming new players with possible instructions.

