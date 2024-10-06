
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



---update_aabb
---@param group_id integer
---@param aabb_id integer
---@param x number
---@param y number
---@param width integer
---@param height integer
function daabbcc.update_aabb(group_id, aabb_id, x, y, width, height) end

---update_gameobject_size
---@param group_id integer
---@param aabb_id integer
---@param width integer
---@param height integer
function daabbcc.update_gameobject_size(group_id, aabb_id, width, height) end

---remove
---@param group_id integer
---@param aabb_id integer
function daabbcc.remove(group_id, aabb_id) end
