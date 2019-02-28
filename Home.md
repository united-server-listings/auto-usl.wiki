### ℹ️ About USL Cross-post

**Note:** The USL Cross-post bot has a few things to be worked on, don't expect 100% perfection.

USL Cross-post is a bot intended for United Server Listings and other listing servers. It allows users to submit a server on one server, and have it appear on others via the USL Cross-post bot. Servers that are submitted via the bot are currently approved by USL Invite Managers. **Servers not submitted via the USL Cross-post bot will not show up in other servers.** 

Servers that are submitted via the bot also use the USL Server Template in listings:

**`{server name}`**                              
`OWNER:` {owner}                                                               
`TOPIC:` {topic}

{invite link}

### 📜 USL Cross-post Policy

* Servers that are posted through USL Cross-post must comply with the **USL Server Policy**, which can be viewed [here](https://discord.gg/cZjehTs).

# ⚙️ Public Commands

* Example of a channel topic configured for the `topic-emotes` topic:
![](https://i.imgur.com/mFpoOPX.png)

## `usl.submit` 
* This command only works in Direct Messages!

The `usl.submit` command allows users to submit a server via the USL Cross-post bot. Once successfully submitted, the submission is sent to a private channel in the main United Server Listings server to be approved. Once approved, it is sent to the respective channels in other servers. (a server submitted to the discussion topic would then be sent to whatever channel is set as the `{topic-discussion}` channel) **Servers submitted via this bot are checked by USL Invite Managers and must comply with the USL Server Policy.**

## `usl.check <topic>` 
* This command requires the `Administrator` permission and must be used in a server!

The `usl.check` command will return a list of channels that have the `<topic>` in their topics (channel topic).

## `usl.topic <topic>` `<channel>`
* This command requires the `Administrator` permission and must be used in a server!

The `usl.topic` command will set the `<topic>` of the given `<channel>`. If the given channel already has that topic, it will remove it. You may use `usl.topic list` for a list of topics.

## `usl.origin` 

The `usl.origin` command sends you an invite to the main United Server Listings server.