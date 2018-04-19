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


I run your code in nginx,and got the error below,seems it's the [libcjson.lua](https://github.com/bungle/lua-resty-libcjson/blob/master/lib/resty/libcjson.lua)'s error:

`2018/04/19 21:36:56 [error] 79984#82660: *46877144 lua entry thread aborted: runtime error: ..._Windows_1.13.5.1001_64Bit\x64\nginx//resty\libcjson.lua:91: cannot resolve symbol 'cJSON_Parse'`