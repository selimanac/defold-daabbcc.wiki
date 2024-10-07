
See: Mask Bits

### daabbcc.insert_aabb(`group_id`,`x`,`y`,`width`,`height`,`mask_bits`)

**Parameters**

* `group_id` (uint8) - Group ID
* `x` (float) - x
* `y` (float) - x
* `width` (uint32) - 
* `height` (uint32) - 
* `mask_bits` (uint64)[optional] -

**Returns**

* `aabb_id` (int32) - New aabb ID

**Example**

```lua

local group_id = daabbcc.insert_aabb(group_id, x, y, width, height, mask_bits)

```

---

### daabbcc.insert_gameobject(`group_id`,`go_url`,`width`,`height`,`mask_bits`)

**Parameters**

* `group_id` (uint8) - Group ID
* `go_url` (Msg.URL) - 
* `width` (uint32) - 
* `height` (uint32) - 
* `mask_bits` (uint64)[optional] - Default is all

**Returns**

* `aabb_id` (int32) - New aabb ID

**Example**

```lua

local group_id = daabbcc.insert_gameobject(group_id, go_url, width, height, mask_bits)

```

---

### daabbcc.update_aabb(`group_id`,`aabb_id`,`x`, `y`, `width`,`height`)

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32)
* `x` (float) - x
* `y` (float) - x
* `width` (uint32) - 
* `height` (uint32) - 


**Example**

```lua

daabbcc.update_aabb(group_id, aabb_id, x, y, width, height)

```

---


### daabbcc.update_gameobject_size(`group_id`, `aabb_id`, `width`, `height`)

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32)
* `width` (uint32) - 
* `height` (uint32) - 


**Example**

```lua

daabbcc.update_gameobject_size(group_id, aabb_id, width, height)

```

---


### daabbcc.remove(`group_id`, `aabb_id`)

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32)



**Example**

```lua

daabbcc.update_gameobject_size(group_id, aabb_id, width, height)

```

---

