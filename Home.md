Welcome to the HitBox-Module wiki!

This module is made for an good and fast alternative to other hitbox systems. This module is utilizing GetPartsBoundsInBox Api. Here is a showcase and example of how to use it.
_________________________________________________________________________________________________________________________________________________________

First you would want to get the module [HItBox-Module](https://www.roblox.com/library/13691388207/HitboxModuleV4). In the tutorial it will just be a damage part. In a server script you can start by requiring the module and creating a new hitbox.

```lua
local HitBoxHandler = require(game.ReplicatedStorage.HitboxModule)

--TestPart will be the part that will act as a weapon

local newHitBox = HitBoxHandler.new(workspace:WaitForChild("TestPart"))
```
______________________________________________________________________________________________________________________________________________________

Now that its setup to actually get all the humanoids or parts that the TestPart is interacting with what we can do is :

```lua
local AllHumanoid = newHitBox:GetAllHumanoids()
```
This will return all the humanoids the part is in contact with. Alternatively, you can do :
```lua
local Humanoid = newHitBox:GetFirstHumanoid()
```
Now this method will return the first humanoid the part comes in contact with.

Here is the difference between the two in roblox.
_________________________________________________________________________________________________________________________________________________________
![First Showcase](https://github.com/TheUnknownUser12344/HitBox-Module/assets/128866149/76f19581-d13c-4f91-9fdc-9b0b051c01bc)
_________________________________________________________________________________________________________________________________________________________
Now we can do damage to the humanoids since we now have the humanoids:
```lua
for _, humanoid in AllHumanoid do

humanoid:TakeDamage(25)

end
```
![Second Showcase](https://github.com/TheUnknownUser12344/HitBox-Module/assets/128866149/33783f3a-d456-4597-af0f-2a64f3882dcc)
_________________________________________________________________________________________________________________________________________________________

Now for something more advance we can make it check for humanoids with a delay forever.
_________________________________________________________________________________________________________________________________________________________

```lua
local PreviousTick = tick()

local SavedHumanoids = {}


while task.wait() do
	local AllHumanoid = newHitBox:GetAllHumanoids()

	if #AllHumanoid > 0 then
		for index, humanoids in AllHumanoid do
			if newHitBox:CheckFilters(humanoids) then continue end
			table.insert(SavedHumanoids, humanoids)
			newHitBox:AddToFilter(humanoids)
			humanoids:TakeDamage(20)
		end
	end

	if tick() - PreviousTick >= 2 then		
		for index, humanoids in SavedHumanoids do
			newHitBox:RemoveFromFilter(humanoids)
		end

		for index, humanoids in SavedHumanoids do
			table.remove(SavedHumanoids, index)
		end
		PreviousTick = tick()
	end
end
```
![Third Showcase](https://github.com/TheUnknownUser12344/HitBox-Module/assets/128866149/72232023-2518-4bb3-a08c-39428b291535)
Optionally, you can experiment with the AddDelay method.
