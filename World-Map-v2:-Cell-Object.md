The following keys are used to configure a single cell on the World Map v2. In this example, we are showing all the keys related to a user's home cell, however, some of these keys may not be applicable for wild monster bases and/or outposts. You can find the World Map v2 directory at `server/src/controllers/worldmap/v2`

```typescript
// User ID
// @type: {number}
// @values: userId - real player | 0 - Wild Monsters | 0 - Other
uid: 1
```
```typescript
// Base types
// @type: {number}
// @values: Wild Monster: 1 | Main Yard: 2 | Outpost: 3
b: 2
```
```typescript    
// Facebook ID 
// @type: {string}
fbid: "0"
```
```typescript    
// Invite Pending ID
// @type: {number}
pi: 0
```
```typescript    
// Base ID
// @type: {number}
// @values: 'save.homebaseid' loads user's home cell | otherwise loads data for id  
bid: 0
```
```typescript    
// Alliance ID
// @type: {number}
aid: 0
```
```typescript    
// Cell terrain based on heights
// @type: {number}
// @values: Water < 100 | water1: < 80 | water2: < 90 | else: water3
// @values: Sand: sand1: < 105 | sand2: < 110
// @values: Land: land1: < 120 | land2: < 140 | land3: < 160 | land4: < 170
// @values: Rock: land5: < 175 | else: land6
i: 139
```
```typescript    
// Player owned cell
// @type: {number}
// @values: 0 - not owned | 1 - owned
mine: 1
```
```typescript    
// Flinger Level
// @type: {number}
// @values: 1 - 4
f: 1
```
```typescript    
// Catapult Level
// @type: {number}
// @values: 1 - 4
c: 1
```
```typescript    
// Truce
// @type: {number}
// @values: 0 - no active truce | 1 - active truce
t: 0
```
```typescript    
// Base name
// @type: {string}
// @values: username | Dreadnaut | Kozu | Legionnaire | Abunakki
n: "Player name"
```
```typescript    
// Friends amount
// @type: {number}
fr: 0
```
```typescript    
// Online
// @type: {number}
// @values: 0 - offline | 1 - online
on: 0
```
```typescript    
// Damage Protection
// @type: {number}
// @values: 0 - unprotected | 1 - protected
p: 0
```
```typescript    
// Resources available
// @type: {Object}
r: {}
```
```typescript    
// Monsters available
// @type: {Object}
m: {}
```
```typescript    
// Level
// @type: {number}
// @values: 1 - 56
l: 1
```
```typescript    
// Base destroyed
// @type: {number}
// @values: 0 - fine | 1 - destroyed
d: 0
```
```typescript    
// Locked
// @type: {number}
// @values: 0 - unlocked| 1 - locked
lo: 0
```
```typescript    
// Damage percentage
// @type: {number}
// @values: 0 - 100
dm: 0
```
```typescript    
// Picture
// @type: {string}
pic_square: ""
```
```typescript    
// Picture Image
// @type: {string}
im: ""
```