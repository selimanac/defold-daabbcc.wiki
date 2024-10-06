Groups are seperate Dynamic Trees.

Enums:

daabbcc.UPDATE_INCREMENTAL
daabbcc.UPDATE_FULLREBUILD
daabbcc.UPDATE_PARTIALREBUILD

### daabbcc.new_group(`rebuild_type`)

**Parameters**

* `rebuild_type` (enum)[optional]  - Maximum number of Groups

**Returns**

* `group_id` (uint8) - New group ID

**Example**

```lua

local group_id = daabbcc.new_group(daabbcc.UPDATE_INCREMENTAL)

```

---


### daabbcc.remove_group(`group_id`)

**Parameters**

* `group_id` (uint8)  - Group ID

**Example**

```lua

local group_id = daabbcc.new_group()

daabbcc.remove_group(group_id) 

```

---

### daabbcc.rebuild(`group_id`, `full_build`)

**Parameters**

* `group_id` (uint8)  - Group ID
* `full_build` (bool)  -Full or paritial build

**Example**

```lua

local group_id = daabbcc.new_group()

daabbcc.rebuild(group_id, true)

```

---

### daabbcc.rebuild_all(`full_build`)

**Parameters**

* `full_build` (bool)  -Full or paritial build

**Example**

```lua

local group_id = daabbcc.new_group()

daabbcc.rebuild_all(true)

```

