## Groups


---new_group
---@param rebuild_type? rebuildType
---@return integer group_id
function daabbcc.new_group(rebuild_type) end

---remove_group
---@param group_id integer
function daabbcc.remove_group(group_id) end



---rebuild
---@param group_id integer
---@param full_build boolean
function daabbcc.rebuild(group_id, full_build) end

---rebuild_all
---@param full_build boolean
function daabbcc.rebuild_all(full_build) end