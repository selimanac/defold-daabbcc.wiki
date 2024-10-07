
**See: [Mask Bits](https://github.com/selimanac/defold-daabbcc/wiki/Mask-Bits)**

### daabbcc.insert_aabb(`group_id`,`x`,`y`,`width`,`height`,`[mask_bits]`)

Insert AABB into the group.

**Parameters**

* `group_id` (uint8) - Group ID
* `x` (float) - x position of AABB.
* `y` (float) - y position of AABB.
* `width` (uint32) -  Width of AABB.
* `height` (uint32) - Height of AABB.
* `mask_bits` (uint64)[optional] - Mask bits

**Returns**

* `aabb_id` (int32) - New aabb ID

**Example**

```lua

local x = 0
local y = 0
local width = 50
local height = 50
local group_id = aabb.new_group()

local group_id = daabbcc.insert_aabb(group_id, x, y, width, height, mask_bits)

-- OR --

self.pos = go.get_position(".")
self.size = go.get("#sprite", "size")
self.group_id = aabb.new_group()

self.aabb_id = aabb.insert_aabb(self.group_id, self.pos.x , self.pos.y, self.size.x, self.size.y)

```

---

### daabbcc.insert_gameobject(`group_id`,`go_url`,`width`,`height`,`[mask_bits]`)

Insert Gameobject and the associated AABB into a group.
Most suitable for constantly moving gameobjects. If your gameobject is static then use `daabbcc.insert_aabb() instead.

**Parameters**

* `group_id` (uint8) - Group ID
* `go_url` (msg.URL) - URL of Gameobject.
* `width` (uint32) -  Width of AABB.
* `height` (uint32) -  Height of AABB.
* `mask_bits` (uint64)[optional] - Default is all results

**Returns**

* `aabb_id` (int32) - New aabb ID

**Example**

```lua

local go_url = msg.url("/go")
local width = 50
local height = 50
local group_id = aabb.new_group()

local group_id = daabbcc.insert_gameobject(group_id, go_url, width, height, mask_bits)

```

---

### daabbcc.update_aabb(`group_id`,`aabb_id`,`x`, `y`, `width`,`height`)

Updates the AABB position and size when you change its position or/and size.
Does not effect Gameobject position, Gameobject AABB positions will be overwritten by internal update.

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32) - AABB ID.
* `x` (float) - X position of AABB.
* `y` (float) - Y position of AABB.
* `width` (uint32) -  Width of AABB.
* `height` (uint32) -  Height of AABB.

**Example**

```lua

local x = 0
local y = 0
local width = 50
local height = 50
local group_id = aabb.new_group()
local aabb_id = aabb.insert_aabb(group_id, x, y, width, height)

local new_x = 10
local new_y = 10
local new_width = 60
local new_height = 60

daabbcc.update(group_id, aabb_id, new_x, new_y, new_width, new_height)

```

---

### daabbcc.update_gameobject_size(`group_id`, `aabb_id`, `width`, `height`)

Updates the AABB size related to the Gameobject.

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32) - AABB ID.
* `width` (uint32) -  Width of AABB.
* `height` (uint32) - Height of AABB.


**Example**

```lua

local go_url = msg.url("/go")
local width = 50
local height = 50
local group_id = aabb.new_group()
local aabb_id = aabb.insert_gameobject(group_id, go_url, width, height)
	
local new_width = 60
local new_height = 60

daabbcc.update_gameobject_size(group_id, aabb_id, new_width, new_height)

```

---

### daabbcc.remove(`group_id`, `aabb_id`)

Removes the AABB and Gameobject from group.

**Parameters**

* `group_id` (uint8) - Group ID
* `aabb_id` (int32) - AABB ID.

**Example**

```lua

local go_url = msg.url("/go")
local width = 50
local height = 50
local group_id = aabb.new_group()
local aabb_id = aabb.insert_gameobject(group_id, go_url, width, height)

daabbcc.remove(group_id, aabb_id)

```

---

