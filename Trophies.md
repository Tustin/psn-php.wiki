### Trophies
Trophies are still a work in progress, so this page should be updated pretty frequently as I add new things. Like the other classes, you will initialize the Trophy class like so:
```````php
$trophy = new \PSN\Trophy($tokens);
``````` 
You can now access methods inside the Trophy class by using `$trophy`.

### GetMyTrophies([ $Limit = 36 ])
This method is pretty self explanatory - it returns all of the trophies for the current logged in user. The method can take 1 options argument, which is the limit of trophies returned. By default, the API uses 36. To check out all the info the method returns, do a `var_dump` on it:
```````php
var_dump($trophy->GetMyTrophies());
```````

### GetGameTrophies($GameID)
The GetGameTrophies method will return all the trophies for a game, based on the game's ID. An example game ID is `NPWR07466_00`, which is for Rocket League. You can find these IDs by calling GetMyTrophies and looking at each game as that method will also return the game's ID. Otherwise you might be able to find this ID on the game disc or in the PlayStation Store.
```````php
var_dump($trophy->GetGameTrophies("NPWR07466_00"));
```````