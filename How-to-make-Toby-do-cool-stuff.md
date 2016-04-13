Toby is a chat bot that lives on a hosting service called Heroku, and connects to our Slack chat.

Hubot is extensible via *hubot scripts* that can be installed via NodeJS packages.

So you want Toby to learn a new trick, huh? Here's what you should consider (in a very particular order):

### 1. Check for an existing Hubot package/script

Hundreds of Hubot script packages have been written already. You should first check to see if someone else had already created the thing you want.

All hubot packages should be have the tag "hubot-scripts", so try browsing this site:

[http://npmsearch.com/?q=(hubot AND stuff) AND keywords:hubot-scripts](http://npmsearch.com/?q=%28hubot%20AND%20stuff%29%20AND%20keywords:hubot-scripts)

### 2. Create a ticket to add the feature

We can use the issue queue in our Toby code repository to track requests. [Create a new issue](https://github.com/CivicTechTO/hubot-toby/issues/new) to describe what you hope you or someone else can make Toby do!

### 3. Create a new script

The [documentation on writing scripts for Hubot](https://hubot.github.com/docs/scripting/) is pretty extensive, so feel free to check that out.

You can also convince someone else to help you, if you don't know where to start yet. (Try asking [@patcon](https://github.com/patcon) in Slack ;)