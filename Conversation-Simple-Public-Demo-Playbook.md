

# DESCRIPTION
The IBM Watson Conversation Simple demo provides a conversational way to interact with a virtual car.
The user can issue commands to the virtual car, such as `turn on the wipers`, and the virtual car will respond with `I'll turn on the wipers for you`.
   
On the right hand side of the virtual car demo, the user can see the JSON code that is sent and received from the conversation service.

# DEPLOYMENT AND MAINTENANCE
The code lives at [https://github.com/watson-developer-cloud/conversation-simple](https://github.com/watson-developer-cloud/conversation-simple)
These demos are written using nodejs and have source published on GitHub.

* Submitting PRs to `master` will run tests via [Travis](https://travis-ci.org/watson-developer-cloud/conversation-simple).
If PRs come from a forked repo, the tests will not run.
* Once the code is merged into `master` will trigger a deployment to Bluemix via Travis.</li>

**`cf push` SHOULD NOT be used to deploy code.**

# TROUBLESHOOTING
1) Check the demo to see if it's working: [http://conversation-simple.mybluemix.net/](http://conversation-simple.mybluemix.net/)
1) Check if Bluemix is down:
    * Check the bluemix status website for mentions of cloudfoundry [https://status.ng.bluemix.net](https://status.ng.bluemix.net)
    * Check the `ibm-cloudplatform.slack.com` slack, specifically the `#conductors`, `#sre-support`, and `#bugs` channels [http://ibm.biz/cloudplatform-request](http://ibm.biz/cloudplatform-request)
    * If you need to talk to somebody from the cloud team go to `#conductors` slack channel and type `!oncall` and contact one of them.
    * If it is a bluemix bug, make an issue on the `alchemy-conductors` repo and link it in the `#conductors slack` channel [https://github.ibm.com/alchemy-conductors/team/issues](https://github.ibm.com/alchemy-conductors/team/issues)
    * There is a Pingdom uptime check that sends PD alerts if it can't reach the demo - if this alert goes off, it's probably that BM is down.
1) [Check the demo app in Bluemix](#check-the-demo-app-in-bluemix)



## Check the demo app in Bluemix
You'll see a bunch of demo apps. Don't mess with ones that aren't ours.
The one we're concerned with is language-translator-demo.
You can try restarting it if it seems like a restart situation.

* Check the CPU/Memory/Network graphs in Bluemix
* Check logs in Bluemix or through the CLI