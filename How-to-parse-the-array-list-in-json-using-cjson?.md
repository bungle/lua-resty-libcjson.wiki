I don't know how to get the elements in the 'members' attribute,can anyone help?

`{
	"members": [{
			"id": 1,
			"name": "Peter"
		},
		{
			"id": 2,
			"name": "John"
		},
		{
			"id": 3,
			"name": "Lucy"
		}
	]
}`

```lua
local json = require "resty.libcjson"
local j = json.decode([[
{
	"members": [{
			"id": 1,
			"name": "Peter"
		},
		{
			"id": 2,
			"name": "John"
		},
		{
			"id": 3,
			"name": "Lucy"
		}
	]
}
]])

print(j.members[1].id)

for _, member in ipairs(j.members) do
  print(member.id)
  print(member.name)
end
```