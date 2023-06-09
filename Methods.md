```lua
HitBox:GetTouchingParts() : {}
```

Returns a table of every part thats touching.
_________________________________________________________________________________________________________________________________________________________

```lua
HitBox:SetFilterType() : void
```

sets the raycastfiltertype of the hitbox. Either exclude or include.
_________________________________________________________________________________________________________________________________________________________
```lua
HitBox:GetFirstHumanoid(WaitForDelay) : Humanoid
```

Returns the first humanoid the part touches
If WaitForDelay is true then it will wait until you can attack again from the AddDelay method.
_________________________________________________________________________________________________________________________________________________________
```lua
HitBox:AddDelay(delayTime, func) : void
```

Adds a delay for GetFirstHumanoid and GetAllHumanoids. func is a optional argument and is called when the delay is finished.
_________________________________________________________________________________________________________________________________________________________
```lua
HitBox:FindSpecificClass(Class) : instance : {}
```

Returns the first instance of the class and all the instances of that class.
_________________________________________________________________________________________________________________________________________________________
```lua
HitBox:AddToFilter(instance) : void
```

The instance is added to a filter table including humanoids.
_________________________________________________________________________________________________________________________________________________________
```lua
HitBox:RemoveFromFilter(instance, index) : void
```

removes the specific instance or the value at the index from the filter table.
_________________________________________________________________________________________________________________________________________________________
```lua
HitBox:GetFilterTable() : {}
```

Return the filter table.
_________________________________________________________________________________________________________________________________________________________
```lua
HitBox:CheckFilters(humanoid) : bool
```

checks if a object is in the filter table. If it is then return true otherwise, return false.
_________________________________________________________________________________________________________________________________________________________
```lua
HitBox:OnHit() : void
```

Fires the onHit event running the function its connected to.
_________________________________________________________________________________________________________________________________________________________

```lua
HitBox:GetAllHumanoids() : {}
```

Returns all the humanoids the part is currently in contact with.