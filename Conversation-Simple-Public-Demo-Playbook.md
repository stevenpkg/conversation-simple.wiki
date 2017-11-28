

# DESCRIPTION
The IBM Watson Conversation Simple demo provides a conversational way to interact with a virtual car.
The user can issue commands to the virtual car, such as `turn on the wipers`, and the virtual car will respond with `I'll turn on the wipers for you`.
   
On the right hand side of the virtual car demo, the user can see the JSON code that is sent and received from the conversation service.

# DEPLOYMENT AND MAINTENANCE
The code lives at [https://github.com/watson-developer-cloud/conversation-simple](https://github.com/watson-developer-cloud/conversation-simple)
These demos are written using nodejs and have source published on GitHub.

* Submitting PRs to `master` will run tests via [Travis](href="https://travis-ci.org/watson-developer-cloud/conversation-simple">Travis).
If PRs come from a forked repo, the tests will not run.
* Once the code is merged into `master` will trigger a deployment to Bluemix via Travis.</li>

**`cf push` SHOULD NOT be used to deploy code.**

# TROUBLESHOOTING
* Check the demo to see if it's working: [http://conversation-simple.mybluemix.net/](http://conversation-simple.mybluemix.net/)

