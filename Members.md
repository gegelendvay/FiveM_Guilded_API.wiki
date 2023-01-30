The Guilded API documentation for the following functions can be found here: https://www.guilded.gg/docs/api/members/ServerMember

## GetServerMember
Call it by providing a member ID string as the parameter.
```lua
GetServerMember(member)
```
Returns a member object:
| Field | Type | Description |
|---|---|---|
| roleIds | table | Table of role IDs. |
| isOwner | boolean | True if the user is the owner of the guild, false if not. |
| joinedAt | ISO8601 timestamp | Date of the user joining the server. |
| user | table | Table containing createdAt, name, and id fields. |

Example member:
```lua
{
    ["roleIds"] = {
        [1] = 33692108,
        [2] = 33699105,
    },
    ["isOwner"] = boolean,
    ["joinedAt"] = 2023-01-28T20:45:43.128Z,
    ["user"] = {
        ["createdAt"] = 2023-01-28T20:45:43.128Z,
        ["name"] = Gege,
        ["id"] = dVgrGNam,
    },
} 
```