The Guilded API documentation for the following functions can be found here: https://www.guilded.gg/docs/api/roleMembership

## GetMemberRoles
Call it by providing a member ID string as the parameter.
```lua
GetMemberRoles(member)
```

Returns a table of role IDs. Example response:
```lua
{
    [1] = 33692108,
    [2] = 33699105,
}
```

## IsRolePresent
Call it by providing a member and a role ID string as parameters.
```lua
IsRolePresent(member, role)
```

Returns a boolean value.