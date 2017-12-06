## [Home](Home) > Members

shootyepgp helps inform members of their loot priority as well facilitates bidding on items in raids.

#### Menu/Configuration
![shootyepgp icon](Media/AddOn/member_icon.png)
All the member / common settings for shootyepgp are accessible from the right-click menu on the minimap or FuBar shootyepgp icon.  
Showing the configuration menu with a right-click is also a way to force a refresh of the standings list.  
![shootyepgp member config](Media/AddOn/member_menu.png)

- Set Main : Enter the name of your main character in the guild. This is used for standby list if guild chooses to enact it.
- Enable Reserves : Checking it joins you to the guild standby channel and lets you respond to standby afk-checks.
- Raid Only : Controls if the EPGP standings tablet will show all guild members or just the current raid.
- *Raid Progress* : GP and EP multiplier. This works **only as a preview** for members. Only the admin setting affects actual points awarded. 
- *Offspec Price* : Offspec GP percent. This works **only as a preview** for members. Only the admin setting affects actual points given.

Both the last 2 settings will sync with the Guild Leader settings.

#### Standings
![shootyepgp standings tablet](Media/AddOn/standings.png)  
The EPGP list can be shown with 
 
 - Simple click on the minimap or FuBar icon.
 - `/shooty show` chat command (if the minimap icon is disabled or hidden).

Right-click on Standings Tablet allows selecting to show all guild members with points or just current raid as well group by class.  
Standings can be closed by clicking the icon or running the `/shooty show` command again or simply pressing ESC.  
The player's name is highlighted with (\*), as well if they are near the EPGP cap the amount of PR they would lose to Decay is shown.

 #### Tooltip
 ![shootyepgp item tooltip](Media/AddOn/member_item_tooltip.png) shootyepgp will add information to all item tooltips that have a GP value when you mouseover them in the bags, lootframe or clicking their link in chat.  
 Tooltip will show the GearPoints (GP) for mainspec and offspec as well as the PriorityRating (PR) cost and new value should the member win the item.  

 #### Bidding
 ![shootyepgp bid links](Media/AddOn/member_bid_links.png) When the Loot officer of the raid calls for bids on items shootyepgp will print convenient custom links in the chatframe that a member can click to send a mainspec or offspec bid to the LootMaster.  
 Members without the addon will have to manually whisper the LootMaster with + or - (or ms / os) to bid.

 #### Information
 ![shootyepgp chat notification](Media/AddOn/member_chat_notifications.png) shootyepgp will print a notification to the chatframe when a member is awarded EP or charged GP with their new points.  
 If the member is close to the EPGP cap and will start losing PR with decay the addon will also print the "free PR" for the week (amount of PR they can spend that they would lose to Decay anyway).  
 shootyepgp will also print a one time per session notice if a guild member logs on that has a more recent version with a link to the update.

| Legend | Applies To|
|--------|--------|
|<img src="Media/Newbie.png" alt="Member" height="30px" align="top"/>|Member|
|<img src="Media/Veteran.png" alt="Admin" height="30px" align="top"/>|Admin|