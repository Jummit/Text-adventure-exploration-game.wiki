Welcome to the Text-adventure-exploration-game wiki!

This is another wiki, like [this](https://github.com/Jummit/rpg-game/wiki) one I made before for my rpg engine.

Here is a little step-by-step tutorial how to make a game with the api:

1. Download [this](https://github.com/Jummit/Text-adventure-exploration-game).
2. Look for the file called 'textadventure'. This is the file with the demo and the api.
3. Delete the demo; we want to make a game on our own, won't we?
4. Now add this little snippet:
```lua
os.loadAPI("api.lua") -- 'api.lua' is your directory of the api file

while true do
  api.main()
end
```
5. Now you should look in the wiki! There you will find all what you want.