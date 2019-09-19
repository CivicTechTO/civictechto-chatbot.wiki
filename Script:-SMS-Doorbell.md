[`/scripts/sms-doorbell.coffee`](https://github.com/CivicTechTO/hubot-toby/blob/master/scripts/sms-doorbell.coffee)

The script that powers our SMS doorbell allows us to share a number publicly, to which texting it will share the message in a Slack channel of our choice. So if people are stuck outside an event, someone can see this in Slack and go rescue them :)

As a bonus, since it has it's own low-cost number, it won't leave anyone's private phone number open to abuse. (If you'd like to be disappointed in humanity, leave a phone number with a female name posted on a  sign at street level 😬)

Features:
- Share the text message and phone number in Slack.
- Drops two separate messages in a private and public channel, separating the sharing of phone number (assumed to be private) and text message (assumed less private).
- Encourages person responding to message to use reaction emoji to indicate they're on top of things.

## Setup

1. [**Register**](https://voip.ms/signup) an account with voip.ms
    - Account type shouldn't matter.
2. **Order** a new number (called a "DID" in their system)
    1. Select _DID Numbers > Orders DID(s)_
    2. Choose the country you want a local number in.
    3. Search for a number you like (can be blank).
        - Use [PhoneSpell](https://phonespell.org/) to figure out neat patterns.
        - **Important:** Only purchase a number with the little "mobile phone" icon next to it, as only these numbers support SMS.
        - Rates are very cheap. Ex: Canadian numbers as low as $0.40 setup & $0.85/mo, with $0.009/min incoming
            - Be sure to choose the "Per Minute Plan"
            - Since we're only using free SMS, this is essentially USD$0.85 per month.
    4. Complete and submit your order.
        - DID POP: Choose a city geographically closest to you.
        - Routing: `System > Hangup` recommended for our purposes.
3. Configure your new number to send SMS data to your hubot.
    1. _DID Numbers > Manage DID(s)_
    2. Click the "edit" icon on the number.
    3. Update settings and save
        - Short Message Service (SMS): ☑️ enable
        - SMS URL Callback: ☑️ enable and enter url for your hubot ℹ️ [voip.ms wiki](https://wiki.voip.ms/article/SMS#Configuring_the_SMS_service)
            - Format: `<HUBOT URL>/doorbell?to={TO}&from={FROM}&message={MESSAGE}&id={ID}&date={TIMESTAMP}`
            - Example: `https://myhubot.herokuapp.com/doorbell?to={TO}&from={FROM}&message={MESSAGE}&id={ID}&date={TIMESTAMP}`
4. Install and configure the hubot script in your hubot (see instructions in script file).
5. (Optional) Enable and configure Voip.ms API access
    - This will allow your chatbot to text a response when a Slack team user adds a reaction emoji to the doorbell message.
    - Follow [these instructions](https://voip.ms/m/apidocs.php).
    - If using the default proxy url (rather than hosting your own), then the _Enabled IP Addresses_ will be: `175.230.252,54.173.229.200`

Great! You're all done! Send a test message and confirm that it shows up in Slack!