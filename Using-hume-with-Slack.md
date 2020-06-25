Using slack with syslog is as boring as with remote-syslog, which is also enabled as easily as:

    humeconfig --rsyslog udp://remote-syslog-server:514

But, let's see something more useful.

You might be familiar with Slack (similar to Discord and other group-chat-with-integrations offerings, including open source ones like Mattermost which I am pretty sure will try to support next).

In Slack, you have Workspaces. People can join them, for instance, you could have your company's devops team workspace in slack. You can create different chat channels for different projects, sub-teams. You can integrate 3rd party apps into your workspace to integrate slack with different other systems (want to see commit messages in a channel? you can do it. Those kinds of things).

Imagine if you could have a #hume-messages channel that receives... well, hume messages.

These are the steps:

1. Create an app: https://api.slack.com/apps
2. Create the #hume-messages channel (name it whatever you want).
3. Add a Webhook to your App for the #hume-messages channel and take note of the Incoming Webhook URL.

Now that you have the webhook url:

    sudo humeconfig --slack $WEBHOOK_URL    # replace $WEBHOOK_URL with the actual url
    sudo systemctl restart humed
    

Presto, your hume messages will arrive in the designated channel!

I am working on adding level-based routing, so you could have channels for different error levels, with corresponding notification settings. You dont want to get notifications for informational messages, but you do for error, critical. That kind of things. Also, I need to work on how mentioning groups and users work from within webhook messages. This way you could force a notification to appear at the hume command level.

