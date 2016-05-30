## Authentication
Now that you've setup the base of your project, you'll probably want to authenticate your PSN account. All the class files are separated under namespaces, with the Authentication class being under `PSN\Auth`. The Authentication class also contains a custom exception class for catching errors during the login process. These can range from using invalid credentials to being banned/suspended from PSN.

````````php
try 
{
    $account = new \PSN\Auth\Auth("test@psn.com", "password");
} 
catch (\PSN\Auth\PSNAuthException $e)
{
    header("Content-Type: application/json");
    die($e->GetError());
}
``````
The example above will try to authenticate the credentials, but in the even of an exception, it will output the error to the page and kill the script. The GetError function returns a JSON object with an error code and a proper error message.

Ideally you would want to parse the error (either by error code or message) and display a proper error on the page rather than the JSON code.