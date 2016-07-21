## Users
After authenticating successfully, you can interact with the other classes in the project. The User class lets you grab user information for yourself and others, along with grabbing a user's activity and eventually more. For now, you can use the class like so:
``````php
$user = new \PSN\User($account->GetTokens());
``````
The User class requires an array of tokens to be passed to the constructor. The tokens were explained in the Authentication part of the Wiki so please refer to that page for an explanation of the tokens.

### My PSN Info
Now that you've created a new user object, you can interact with the functions inside this class. Let's grab our user info and store it in a variable called `$me`:
``````php
$me = $user->Me();
``````
The `$me` variable now contains your user information. Try outputting it to the screen like this:
``````php
echo "<h1>Welcome, " . $me->profile->onlineId . "!</h1>";
``````
Assuming you logged in properly, this should output your PSN name. You should also note that the `$me` variable contains an object of your information. You can view the contents of this by using this code:
``````php
var_dump($me);
``````
You can use any of the properties in that object like how I grabbed the onlineId.