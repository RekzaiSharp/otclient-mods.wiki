## Party Icons Installation

### data/events/events.xml

![image](https://github.com/RekzaiSharp/otclient-mods/assets/12533421/63a7e32b-3923-4fe6-92b9-c14c5b4dd2e5)

either use the **party.lua** I provided or insert the functions from the script into yours.

### data/creaturescripts/creaturescripts.xml - insert:
`<event type="think" name="partyUpdate" interval="3000" script="partyUpdate.lua" />`

where interval is the time between each position update

