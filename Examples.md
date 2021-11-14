
# Save Command
```vb
on load:
    unload "config"
    load "plugins/files/config.yml" as "config"


command /save <string> <string>:
    permission: save.use
    trigger:
        set value arg-1 of "config" to arg-2
        save "config" 
```