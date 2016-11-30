## Communities
The Communities class allows you to interact with the PSN communities API. This includes getting a list of your communities, getting details for a specific community, joining/leaving communities, and more. 

To begin, instantiate a new Communities object:
``````php
$community = new \PSN\Communities($tokens);
``````

Unlike all the other classes, the Communities class constructor does more than just set tokens. Because the communities API requires the use of another app (PlayStation Communities), the permissions required to use the communities API aren't present in the authentication for the regular PSN app. This means that a new OAuth token needs to be generated that has permission to use community functions. The constructor should generate a new token specifically for the communities API. Otherwise it'll throw a `PSNAuthException`.

Once the new object has been created, you can begin interacting with the communities API.


### GetCommunity($communityId, [ $limit = 100 ])
This method accepts a `communityId`, which is a unique GUID for the community. This id can be obtained by fetching your communities which will contain that community's GUID. `limit` is an optional parameter which limits how many members in the group get returned. By default, it is 100.

### GetMyCommunities([ $limit = 100 ])
This method will return a list of all your communities. The result will contain info such as community name, description, owner, moderators, list of members, and more. `limit` is an optional parameter which limits how many groups get returned. By default, it is 100. To see all of the properties, do something like so:
`````php
$mine = $community->GetMyCommunities();
var_dump($mine);
`````