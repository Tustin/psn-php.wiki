## Authentication
Now that you've setup the base of your project, you'll probably want to authenticate your PSN account. All the classes for this project are namespaced under `PSN`. The Authentication class also contains a custom exception class for catching errors during the login process. These can range from using invalid credentials to being banned/suspended from PSN.

````````php
try 
{
    $account = new \PSN\Auth("test@psn.com", "password");
} 
catch (\PSN\PSNAuthException $e)
{
    header("Content-Type: application/json");
    die($e->GetError());
}
``````
The example above will try to authenticate the credentials, but in the event of an exception, it will output the error to the page and kill the script. The GetError function returns a JSON object with an error code and a proper error message.

Ideally you would want to parse the error (either by error code or message) and display a proper error on the page rather than the JSON code.

## Auth Tokens
The PSN API uses a method of authentication called OAuth. OAuth basically allows an application (such as an API in this case) to authenticate a user without constantly needing to use a password. This obviously makes it much safer and easier to use. When you authenticate with PSN, you will be given two tokens: an authorization token (oauth token) and a refresh token. The authorization token is what is used when want to make an API call on someone's behalf. The refresh token allows an application to basically "renew" the tokens without requiring the user's login information again. A practical example of this is storing the user's refresh token in your database to keep them authenticated rather than requiring them to enter their PSN credentials each time. Lets take a look at some code:
````````php
$tokens = $account->GetTokens();
````````
This `GetTokens` method will return an array of both tokens I mentioned before. When the user logs in for the first time, you'll want to call this method and then store the refresh token like I mentioned before to keep them authenticated.

If you already have the user's refresh token, simply make a call to this static method:
````````php
$new_tokens = Auth::GrabNewTokens($tokens['refresh']);
````````
This method requires a refresh token, and with that it will give you a new authorization token and refresh token. You should be able to use these new tokens to make further requests with the API.


With that in mind, you can proceed to the next pages.