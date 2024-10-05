## Queries



---query_aabb
---@param group_id integer
---@param x number
---@param y number
---@param width integer
---@param height integer
---@param mask_bits? integer
---@return table result
---@return integer count
function daabbcc.query_aabb(group_id, x, y, width, height, mask_bits) end

---query_id
---@param group_id integer
---@param mask_bits? integer
---@return table result
---@return integer count
function daabbcc.query_id(group_id, aabb_id, mask_bits) end

---query_aabb_sort
---@param group_id integer
---@param x number
---@param y number
---@param width integer
---@param height integer
---@param mask_bits? integer
---@return table result
---@return integer count
function daabbcc.query_aabb_sort(group_id, x, y, width, height, mask_bits) end

---query_id_sort
---@param group_id integer
---@param mask_bits? integer
---@return table result
---@return integer count
function daabbcc.query_id_sort(group_id, aabb_id, mask_bits) end
