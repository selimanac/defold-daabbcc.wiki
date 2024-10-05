## Initialize

```
[daabbcc]
max_group_count = 3
max_gameobject_count = 128
max_query_result_count = 32
max_raycast_result_count = 32
```

```lua
---init
---@param max_group_count integer
---@param max_gameobject_count integer
---@param max_query_count integer
---@param max_raycast_count integer
---@param update_frequency? integer
function daabbcc.init(max_group_count, max_gameobject_count, max_query_count, max_raycast_count, update_frequency) end
```