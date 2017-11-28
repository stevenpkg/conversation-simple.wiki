<h2>DESCRIPTION</h2>
<p>The IBM Watson Conversation Simple demo provides a conversational way to interact with a virtual car.
The user can issue commands to the virtual car, such as "turn on the wipers", and the virtual car will respond with "I'll turn on the wipers for you".
   
On the right hand side of the virtual car demo, the user can see the JSON code that is sent and received from the conversation service.</p>

<h2>DEPLOYMENT AND MAINTENANCE</h2>
<p>The code lives at <a href="https://github.com/watson-developer-cloud/conversation-simple">https://github.com/watson-developer-cloud/conversation-simple</a></p>
<p>These demos are written using nodejs and have source published on GitHub.</p>
<ul>
<li>Submitting PRs to <code>master</code> will run tests via <a href="https://travis-ci.org/watson-developer-cloud/conversation-simple">Travis</a>. If PRs come from a forked repo, the tests will not run.</li>
<li>Once the code is merged into <code>master</code> will trigger a deployment to Bluemix via Travis.</li>
</ul>
<p><strong><code>cf push</code> SHOULD NOT be used to deploy code.</strong></p>

<h2>TROUBLESHOOTING</h2>
[check-the-demo-app-in-bluemix](https://github.ibm.com/watson-foundation-services/SRE-LASER/wiki/Language-Translator-Public-Demo-Playbook#check-the-demo-app-in-bluemix)
