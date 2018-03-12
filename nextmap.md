# nextmap modes

* "random" - Randomly selects a map from loaded arena info
* "file" - Randomly selects a map from "#mapcycle.txt"
* any other value - use nextmap command normally

# mapcycle.txt

Example:
```
{
   map "q3dm1"
   fraglimit "20"
   mode "ffa"
}
{
   map "q3dm17"
   fraglimit "30"
   mode "team"
}
{
   map "q3ctf1"
   capturelimit "4"
   mode "ctf"
}
{
   map "q3tourney2"
   fraglimit "10"
   mode "tourney"
}
```