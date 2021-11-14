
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
# Toml
```vb
on load:
   unload "deaths"
   load "plugins/files/deaths.toml" as "deaths"

on death:
   set {_deaths} to value "%uuid of player%" of "deaths" ? 0
   add 1 to {_deaths}
   set value "%uuid of player%" of "deaths" to {_deaths}
   save "deaths"
```