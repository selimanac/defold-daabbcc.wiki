## AABBs



---insert_aabb
---@param group_id integer
---@param x number
---@param y number
---@param width integer
---@param height integer
---@param mask_bits? integer
---@return integer aabb_id
function daabbcc.insert_aabb(group_id, x, y, width, height, mask_bits) end

---insert_gameobject
---@param group_id integer
---@param go_url url
---@param width integer
---@param height integer
---@param mask_bits? integer
---@return integer aabb_id
function daabbcc.insert_gameobject(group_id, go_url, width, height, mask_bits) end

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
