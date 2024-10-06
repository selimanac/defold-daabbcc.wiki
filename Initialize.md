

All arrays are pre-allocated now like in Defold.   
Dafault values:

```protobuf
max_group_count = 3
max_gameobject_count = 128
max_query_result_count = 32
max_raycast_result_count = 32
```


You should initialize once.

If you want more There are two ways

## Initialize using 'game.project' file

Open your `game.project` file, copy/paste below settings and change them accordingly


```protobuf
[daabbcc]
max_group_count = 3
max_gameobject_count = 128
max_query_result_count = 32
max_raycast_result_count = 32
```


## Initialize using daabbcc.init() function


### daabbcc.init(`max_group_count`, `max_gameobject_count`, `max_query_count`, `max_raycast_count`, `[update_frequency]`)


**PARAMETERS**

X, Y of the tile possition on array not the screen position.

* `max_group_count` (uint8) - Maximum number of Groups
* `max_gameobject_count` (uint16) - Maximum number of Gameobject `daabbcc.insert_gameobject()`
* `max_query_count` (uint16) - Maximum number of Query result for a single AABB
* `max_raycast_count` (uint16) - Maximum number of Raycast result for a single raycast
* `update_frequency` (int32)[optional] - Update Frequencsy for Gameobject update. More info: LINK


**EXAMPLE**

```lua

local max_group_count = 3
local max_gameobject_count = 128
local max_query_result_count = 32
local max_raycast_result_count = 32

daabbcc.init(max_group_count, max_gameobject_count, max_query_count, max_raycast_count) 

```




