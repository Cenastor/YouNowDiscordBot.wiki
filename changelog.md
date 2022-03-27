<details markdown='1'><summary>YouNowBot Update 2.1.4.03/2.1.4.04 (minor)</summary>

### Please Note! 
Not all comments are logged in the changelog just for the simple fact they are such a small change like a spelling error or a miss placed action please keep this in mind when comparing the changelog to comments in the repository.
 
## **New Commands/Features**
 * `/info` - returns current information set in botsettins.json on github
## **Changes**
 * **Embeds Changed**
   * added version number to `!support`.
   * `/server` server icon is now the author icon and not at bottom of embed. (probley going to change later) 
   * added more informationton `!link` log. 
 * **Commands Changed** 
   * (on chat command) chat income changed to allow me to set the max recieved.
   * `!support` now pulls information from file on host this allows for easer updating and reading aslo shows bot version number in footer of embed. 
## **Open Issues**
 * `!getsub` - [Issue #1](https://github.com/Cenastor/YouNowDiscordBot/issues/1) and [Issue #7](https://github.com/Cenastor/YouNowDiscordBot/issues/7) 
 * `/dis-search` -  sometimes returns json errors instead of error msg I have set. [Issue #6](https://github.com/Cenastor/YouNowDiscordBot/issues/6)

</details>

<details markdown='1'><summary>YouNowBot Update 2.1.4.02 (minor)</summary>

Not much to add this update 2 new commands and some small fixes.
--------------------------------------
## **New**
* `/set-username` - Sets your discord nickname to your younow username.
* `/username-set @ping` - server staff can set a users nick name to there younow username. (premium command)
## **Open Issues**
* `!getsub` - Still currently bugged where non-subbed use crashes the bot. [Issue #1](https://github.com/Cenastor/YouNowDiscordBot/issues/1)
* `/dis-search` -  sometimes returns json errors instead of error msg I have set. [Issue #6](https://github.com/Cenastor/YouNowDiscordBot/issues/6)

</details>
<details markdown='1'><summary>YouNowBot Update 2.1.4.01 (minor)</summary>

--------------------------------------
Some small things ive channged and/or updated may not be listed here mostly because I forgot about it.
--------------------------------------
## **Done**
* `/say #channel message` - Send a msg with the bot to a mentioned channel
* `/edit-text messageID <New Message>` - Edits a plan message sent by the bot.
* Changed some commands to allow for easer commands search.
  * `/pann` -> `/ping-announce`
  * `/ann` -> `/announce`
## **Command Changes**
* `/ping-announce` - Has been set to require premium while `/announce` is still free for all.
* `/edit-text` - Has been added to the list of premium commands.
## **Open Issues**
* `!getsub` - Still currently bugged where non-subbed use crashes the bot. [Issue #1](https://github.com/Cenastor/YouNowDiscordBot/issues/1)
* `/dis-search` -  sometimes returns json errors instead of error msg I have set. [Issue #6](https://github.com/Cenastor/YouNowDiscordBot/issues/6)

</details>
<details markdown='1'><summary>YouNowBot Update 2.1.4.00 (major)</summary>

--------------------------------------
Some small things ive channged and/or updated may not be listed here mostly because I forgot about it.
--------------------------------------
## **Done**
* `/trending-users` - Trending user list.
* `/trending-tags` - Trending Tags list.
* `/dis-search user @ping` - Search users profile by Discord Ping
* Changed some commands to allow for easer commands search.
  * `!updateusername` -> `/update-username`
  * `!resetlink` -> `/reset-link`
  * `/getcode` -> `/get-code`
  * `/setembedcolor` -> `/embed-color`
  * `!getpremium` -> `!get-premium`
  * `!premium` -> `!premium-info`
  * `!setsuggention` -> `/suggestion-channel`
  * `/setticketcat` -> `/ticket-category`
  * `/ticketbutton` -> `/ticket-button`
* Updated alot of embeds to make them look nicer.
  * **Icons**
    * `/trending-tags`
    * `/trending-users`
    * All Premium commands
    * Ticket commands
  * **Text**
    * `/embed-color`
  
## **Issues**
* `!getsub` - Still currently bugged where non-subbed use crashes the bot. [Issue #1](https://github.com/Cenastor/YouNowDiscordBot/issues/1)
* `/dis-search` -  sometimes returns json errors instead of error msg I have set. [Issue #6](https://github.com/Cenastor/YouNowDiscordBot/issues/6)
</details>
