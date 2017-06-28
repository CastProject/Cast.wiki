The Permissions API is an extensive one with support for wildcards and explicit allowance/denial of permissions.

***

By default, the permissions for a command looks like this: 
```js
${plugin.bundleID}.${command}
```
So, if you have a plugin with the bundle ID `com.ericrabil.essentials` and a command named `ban`, the permission would, by default, be `com.ericrabil.essentials.ban`. 

If you want to change the default permission name, add the following to your command metadata:
```json
{
  "categories": {
    "Essentials": [
       {
         "perm": "admin"
       }
    ]
  }
}
```
This would make whichever command you apply it to require `com.ericrabil.essentials.admin` no matter what the command name is. 

Commands can also require the same permissions. This is useful for making groups of commands, like a set of moderation commands all accessible from a `moderator` permission.