# Challenges Add-on Request Handlers

BentoBox request handlers are a nice feature that allows getting access to internal add-on data without necessary inject and overwrite add-on.
The Challenges add-on has got 5 useful request handlers that provide information about challenges and challenge levels.

### Usage

Challenges Request Handler works the same as all BentoBox Request Handlers. 
You can see it in this PullRequest: https://github.com/BentoBoxWorld/BentoBox/pull/400

### Challenge List request handler

Magic string: `challenge-list`
Input data Map:
* `world-name`: `String` - object that represents world name. 

If the provided map is empty, world-name is not given or a world with a given name does not exist or is not a GameMode world, then the current request handler will return an empty list.

This handler will return a list with defined challenges unique-ids from the provided world. (`List<String>`)

### Challenge Data request handler

Magic string: `challenge-data`
Input data Map:
* `challenge-name`: `String` - object that represents challenge unique id. 

If the provided map is empty, challenge-name is not given or a challenge with given id does not exist, then the current request handler will return an empty map.

This handler will return a map that contains information about the current challenge (`Map<String, Object>`):
* `uniqueId`: the same id that was passed to this handler. (`Entry<String, String>`)
* `name`: String object of display name for a challenge. (`Entry<String, String>`)
* `icon`: ItemStack object that represents a challenge. (`Entry<String, ItemStack>`)
* `levelId`: String object of levelId that this challenge is linked. (`Entry<String, String>`)
* `order`: Integer object of order number for a given challenge. (`Entry<String, Integer>`)
* `deployed`: a boolean object of deployment status. (`Entry<String, Boolean>`)
* `description`: List of strings that represents challenges description. (`Entry<String, List<String>>`)
* `type`: String object that represents challenges type. (`Entry<String, String>`)
* `repeatable`: a boolean object of a repeatable option. (`Entry<String, Boolean>`)
* `maxTimes`: Integer object that represents how many times challenge can be completed. (`Entry<String, Integer>`)

### Challenge Level List request handler

Magic string: `level-list`
Input data Map:
* `world-name`: `String` - object that represents world name. 

If the provided map is empty, world-name is not given or a world with a given name does not exist or is not a GameMode world, then the current request handler will return an empty list.

This handler will return a list with defined challenge levels unique-ids from the provided world. (`List<String>`)

### Challenge Level Data request handler

Magic string: `level-data`
Input data Map:
* `level-name`: `String` - object that represents challenge level unique id. 

If the provided map is empty, level-name is not given or a level with given id does not exist, then the current request handler will return an empty map.

This handler will return a map that contains information about the current challenge level (`Map<String, Object>`):
* `uniqueId`: the same id that was passed to this handler. (`Entry<String, String>`)
* `name`: String object of display name for a challenge level. (`Entry<String, String>`)
* `icon`: ItemStack object that represents a challenge level. (`Entry<String, ItemStack>`)
* `world`: String object that represents world name where level operates. (`Entry<String, String>`)
* `order`: Integer object of order number for a given challenge level. (`Entry<String, Integer>`)
* `message`: String object that represents level unlock message. (`Entry<String, String>`)
* `waiveramount`: Integer object of waiver amount for a given challenge level. (`Entry<String, Integer>`)
* `challenges`: List of strings that represents challenges that are owned by the given level. (`Entry<String, List<String>>`)
 
### Completed Challenges request handler

Magic string: `completed-challenges`
Input data Map:
* `world-name`: `String` - object that represents world name. 
* `player`: `UUID` - object that represents player's UUID. 

If the provided map is empty, world-name is not given or a world with a given name does not exist or is not a GameMode world or given player UUID is missing, then the current request handler will return an empty Set.

This handler will return a Set with completed challenges from the provided world for the provided player. (`Set<String>`)