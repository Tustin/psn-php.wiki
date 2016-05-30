## Users
After authenticating successfully, you can interact with the other classes in the project. The User class, which is namespaced under `PSN\Users`, lets you grab user information for yourself and others, along with grabbing a user's activity and eventually more. For now, you can use the class like so:
``````php
$user = new \PSN\Users\User($account->GetAccessToken());
``````
You will see the function `GetAccessToken` quite often. This is required for sending requests to the API as your PSN account. Much like any other private key, you **should not** give this out. The tokens expire pretty quickly, but while the token is still active, anyone can use it and do as they please.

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