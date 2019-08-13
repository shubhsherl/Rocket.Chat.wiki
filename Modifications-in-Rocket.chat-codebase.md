{% capture pullNo %}8{% endcapture %}
## Articles package
`app/articles` contains the server-side modification code to integrate Ghost in Rocket.chat.

### Files Added
1. [app/articles/server/api/api.js](https://github.com/shubhsherl/Rocket.Chat/pull/{{pullNo}}/files#diff-aa988fb4587b4c3bdae5e1195c9562c7)  
Restivus for creating incoming callbacks for announcing post for published articles. Announcement token is used to verify the callbacks from the correct server(similar to the incoming callback in RC). `[processWebhookMessage](https://github.com/RocketChat/Rocket.Chat/blob/develop/app/lib/server/functions/processWebhookMessage.js)` is used to send message in the announcing room with the message received from Ghost server.

2. [app/articles/server/methods/admin.js](https://github.com/shubhsherl/Rocket.Chat/pull/8/files#diff-ac62746cd539de6e7e06a7b5b5eb084b)   
Meteor method used to set-up Ghost and navigate to admin panel of Ghost. 

3. [app/articles/server/methods/user.js](https://github.com/shubhsherl/Rocket.Chat/pull/8/files#diff-aff35d4ab156e8a53b9d6927b771140c)  
Meteor functions:
* redirectUserToArticles: To redirect the user if he/she is a member of Ghost. If not a member, try to create an account and then redirect.
* redirectToUsersArticles: To redirect to user's articles page where all the public published articles can be viewed.

4. [app/articles/server/lib/triggerHandler.js](https://github.com/shubhsherl/Rocket.Chat/pull/8/files#diff-7f189c589f7f1f99851e09c4e65ca6ad)  
> (Maybe deprecated)  

Similar to the [outgoing triggerHandler](https://github.com/RocketChat/Rocket.Chat/blob/develop/app/integrations/server/lib/triggerHandler.js) Outgoing callback is implemented which keep in sync the user deletion. 

5. [app/articles/server/logoutCleanUp.js](https://github.com/shubhsherl/Rocket.Chat/pull/8/files#diff-acab0a01186c56db1905dd5e96aee72c)  
To ensure that the ghost session is deleted after user logout from the RC.

6. [app/articles/server/settings.js](https://github.com/shubhsherl/Rocket.Chat/pull/8/files#diff-5f8b563707947f2c4b288c491c913dac)  
Add setting fields for articles in admin panel.

7. [app/articles/server/utils/ghostAPI.js](https://github.com/shubhsherl/Rocket.Chat/pull/8/files#diff-cd5bbad317f8acae7839ade37c133ab9)  
Class to interact with ghost API to create user, setup ghost, and executetrigger Url for outgoing callbacks.

8. [app/discussion/server/methods/createDiscussion.js](https://github.com/shubhsherl/Rocket.Chat/pull/8/files#diff-3ae54e741c65ef3f9e2492c26b3e51a4)  
Added a `t` parameter in API call which allows to create public discussion using API call.
