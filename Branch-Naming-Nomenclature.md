# Convention
When branching in the project, we follow a specific nomenclature. Your branch starts with a letter, representing the scope of the patch, followed by a '/' character, then a few words describing your patch, separated by '-' characters. 

### Scope
The scope of your patch can fall into one of the following categories

* f - feature - when developing some new function of the code, feature is the most appropriate scope tag to use.   
* b - bug fix - a bug fix is the repair of broken functionality. Usually associated with a reported Issue. 
* m - maintenance - you might use the maintenance tag when restructuring of the code is necessary, or code cleanup is being done.

### Examples
* f/add-traditional-dice-rolls - a feature branch that adds traditional dice rolling to the bot.
* b/unhandled-exception - a bug fix for handing errors on an unexpected values.
* m/roller-reorg - a maintenance patch that restructures the way that rolling is handled.  


