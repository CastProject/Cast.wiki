The commands API is a very flexible and easy to understand API. Each module has an optional commands directory with a meta file mapping each command and containing the arguments, description and permission level.
```json
{
    "categories": {
        "Informative": [
            {
                "file": "help",
                "args": ["?command | ?page"],
                //Options: "ADMIN", "MODERATOR", null
                "permissions": null
            }
        ]
    }
}
```