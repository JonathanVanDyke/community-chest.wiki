# Summary
_[Original Discord thread](https://discord.com/channels/1078730917767553045/1206291758636466236)._

Tool to find just the filament you're looking for!

# Ideas

* Maybe we scrape or api w/ amazon until we get community entries– let users find the best deal/closest colorings.

<img src="https://github.com/JonathanVanDyke/community-chest/assets/3507263/a040900f-e305-41eb-8980-97339e17c262" alt="filament-finder" width="700">

<img src="https://github.com/JonathanVanDyke/community-chest/assets/3507263/43b718ed-9bb5-42eb-903a-0a5afdcef36c" alt="lending-tracker" width="700">
<br>

* We could use socket.io and have a chat room feature for borrower/lender so they can coordinate themselves (we don't need to build any map/location features), then close it out after the lending is done.
* Maybe encourage users to meet at a cafe or bar when making exchanges and explain their project to lender– might end up finding collaborators between lender/borrowers
* Also the dream would be to discord-bot interface with the app too so we can use it directly in one of the Discord channels.
* Maybe we can create meetups based on swaps.
* Explore this: https://widgetbot.io/
  * Could potentially have the bot spin up DMs between users but also track what's said so it can be reflected in the web app as well. And events should be easy to do - once we have a bot, we can pull the ids of users into a user model in postgres, and set up an event model as well. Event may have time/location etc. and can have a relationship with the user model. We can have the bot post the event in a channel and whoever reacts to it we map their ID in discord to ID in our postgres table and can track who's going/not going that way.

## DB Schema

![image](https://github.com/JonathanVanDyke/community-chest/assets/3507263/7d161f09-0bf6-4e89-8137-3428bc1a29bd)

https://drive.google.com/file/d/1ENikI3fd13KXGE0ohJgieNEojWGg96Lq/view?usp=sharing
