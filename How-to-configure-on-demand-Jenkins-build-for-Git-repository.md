1. On Jenkins Job Configuration, at the "Build Triggers" section, you need to select "Build when a change is pushed to GitHub". 

2. Go to "Jenkins/Configure Jenkins" page, on the "GitHub Web Hook", choose "Manually manage hook URLs". Click on the "?" icon, in the opened help topic, there is a URL in the format of " http://[host]/github-webhook/". Copy this URL link and use it in the next step;

3. Go to your Git repo, "Settings/WebHooks and Services", you can add a WebHook and use the above URL as "Payload URL", "Content type" to be "application/x-www-form-urlencoded", and select the event type to be "push" only. Note: according to this [bug report](https://issues.jenkins-ci.org/browse/JENKINS-22071), other events or combinations may not work. 

You are good to go! You can see the web hook get called at the Jenkins job("GitHub Hook Log" link just below the Configure link). 

Reference: It does not seem to need to follow the exact steps [here](http://fourword.fourkitchens.com/article/trigger-jenkins-builds-pushing-github) in my case. But it is a great tutorial. 