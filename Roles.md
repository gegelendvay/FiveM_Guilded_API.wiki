The Guilded API documentation for the following functions can be found here: https://www.guilded.gg/docs/api/roleMembership

## GetServerMemberRoles
Call it by providing a member ID string as the parameter.
```lua
GetServerMemberRoles(member)
```

Returns a table of role IDs:
```lua
{
    [1] = 33692108,
    [2] = 33699105,
}
```