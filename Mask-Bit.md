
se the powers of two for each category. Each category should be a unique power of two, allowing for clear and non-overlapping bitwise representations.

limit 32 bits

```lua

	local collision_bits = {
		PLAYER      = 1, 
		ENEMY       = 2, 
		GROUND      = 4,
		ITEM        = 8, 
		TRIGGER     = 16, 
		WALL        = 32, 
		PLATFORM    = 64, 
		PROJECTILE  = 128, 
		NPC         = 256,
		ENVIRONMENT = 512, 

		ALL         = bit.bnot(0)
	}

	local mask_bits = bit.bor(collision_bits.ENEMY, collision_bits.ITEM)

```

---