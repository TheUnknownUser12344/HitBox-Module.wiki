This page will show more advance examples of how to use the modules but will be more helpful and real cases of use. 

Assuming you already have required the and created a new hitbox we can start with by using the OnHitEvent to run a function whenevers its hit.

```lua
HitBox:OnHitEvent.Event:Connect(function(AllParts, AllHumanoids)

end)
```
_________________________________________________________________________________________________________________________________________________________

In this example we will be doing damage to the humanoids so in the listener function you can add the humanoids to the filterTable and do damage to them.

```lua
HitBox:OnHitEvent.Event:Connect(function(AllParts, Humanoids)
    for _, humanoid in Humanoids do
        HitBox:AddToFilter(humanoid)
        humanoid:TakeDamage(15)
    end
end)
```
_________________________________________________________________________________________________________________________________________________________

This will get any of the humanoids in the table and add them to the filter and do damage to them. Once we have the listener set up we can fire it.

```lua
HitBox:OnHit()
```
_________________________________________________________________________________________________________________________________________________________

Now this will work but it will only be checking and calling once. To solve this we can put it in a repeat until a delay time so it wont repeat forever.
_________________________________________________________________________________________________________________________________________________________

```lua
local tick = tick
local Tick = tick()
repeat
    HitBox:OnHit()
    task.wait()
until tick() - Tick >= 2
```
First we cache the tick function. Then we define the starting tick. Now we can repeat the OnHit method until the delay of 2 is finished. Once the repeat has ended we can remove the humanoids from the table.
_________________________________________________________________________________________________________________________________________________________

```lua
table.clear(HitBox:GetFilterTable())
--OR
HitBox._FilterTable = {}
```
_________________________________________________________________________________________________________________________________________________________

Here is the full code:
```lua
HitBox.OnHitEvent.Event:Connect(function(AllParts, Humanoids)
	for index, humanoid in Humanoids do
		HitBox:AddToFilter(humanoid)
		humanoid:TakeDamage(20)
	end
end)

local tick = tick
local Tick = tick()

repeat
	HitBox:OnHit()
	task.wait()
until tick() - Tick >= 2

table.clear(HitBox:GetFilterTable()) 
--OR
HitBox._FilterTable = {}