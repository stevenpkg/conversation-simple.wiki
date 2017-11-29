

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
1) [Check the demo's API](check-the-demos-api)
1) investigate more on your own, something else is wrong.

## Check if the service is OK
If you want to test to see if the service is OK and the demo should be able to get back
results after typing text in the source tab,
you can query it directly. We recommend using the Conversation tooling to do so. [conversation tooling](https://someurl.com)

If results come back alright, move on to the next troubleshooting step. If they don't,
something is wrong with the service instance so you will have to create a new service instance.
Check `#sre-wdc-incidents` in slack.

If the service is down, the demo will be down, fix the service and the demo will work again.

## Check the demo app in Bluemix
You'll see a bunch of demo apps. Don't mess with ones that aren't ours.
The one we're concerned with is language-translator-demo.
You can try restarting it if it seems like a restart situation.

* Check the CPU/Memory/Network graphs in Bluemix
* Check logs in Bluemix or through the CLI

## Check the demo's API
The demo presents its own API that you can use to make sure the system is responding correctly.
This same `curl` command is used to determine if the service is
working before completing the active deployment (zero-downtime).

`curl 'https://conversation-simple-green.mybluemix.net/api/message' --data 'output=good morning'`

That curl command should always work and produce a JSON response similar to:

<code>
{
    "intents":[

    ],
    "entities":[
 
    ],
    "input":{
 
    },
    "output":{
       "text":[
          "Hi. It looks like a nice drive today. What would you like me to do?  "
       ],
       "nodes_visited":[
          "Start And Initialize Context"
       ],
       "log_messages":[
 
       ]
    },
    "context":{
       "conversation_id":"1532e9d2-cde7-490f-b9db-4bc463cb5c48",
       "system":{
          "dialog_stack":[
             {
                "dialog_node":"root"
             }
          ],
          "dialog_turn_counter":1,
          "dialog_request_counter":1,
          "_node_output_map":{
             "Start And Initialize Context":[
                0,
                0
             ]
          },
          "branch_exited":true,
          "branch_exited_reason":"completed"
       },
       "AConoff":"off",
       "lightonoff":"off",
       "musiconoff":"off",
       "appl_action":"",
       "heateronoff":"off",
       "volumeonoff":"off",
       "wipersonoff":"off",
       "default_counter":0,
       "previous_cuisine":"",
       "previous_restaurant_date":"",
       "previous_restaurant_time":""
    }
 }
 </code>
 
 # Production
 * Account: Watson Platform Services System ID's Account
 * Region: US South
 * Organization: WatsonPlatformServices
 * Space: demos

