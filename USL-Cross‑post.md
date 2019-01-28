### ℹ️ About USL Cross-post

USL Cross-post is a bot intended for United Server Listings and other listing servers. It allows users to submit a server on one server, and have it appear on others via the USL Cross-post bot. Servers that are submitted via the bot are currently approved by USL Invite Managers. **Servers not submitted via the USL Cross-post bot will not show up in other servers.** 

Servers that are submitted via the bot also use the USL Server Template in listings:

**`{server name}`**                              
`OWNER:` {owner}                                                               
`TOPIC:` {topic}

{invite link}

### 📜 USL Cross-post Policy

* Servers that are posted through USL Cross-post must comply with the **USL Server Policy**, which can be viewed [here](https://discord.gg/cZjehTs).

# ⚙️ Commands

## `usl.set`

Currently, the `usl.set` command is used to set the category/topic of each channel. Each category corresponds to a channel on USL. Multiple topics can be on one channel.

* `usl.set {topic} {channel}` - sets the category/topic of each channel.
  * example: `usl.set discussion #community-servers`
  * example: `usl-set bot #topic-bot`

* Example of a channel topic configured for the `topic-emotes` topic:
![](https://i.imgur.com/mFpoOPX.png)

### **List of Topics:** 
* <img src="https://cdn.discordapp.com/emojis/390351385989873674.png?v=1" width="20" height="20"> {topic-discussion} - Lists discussion/community servers.
* <img src="https://cdn.discordapp.com/emojis/390351386115702784.png?v=1" width="20" height="20"> {topic-emotes} - Lists emote servers.
* <img src="https://cdn.discordapp.com/emojis/403336485496946737.png?v=1" width="20" height="10"> {topic-bot} - Lists bot-related servers, such as bot lists and support servers.
* <img src="https://cdn.discordapp.com/emojis/390351386203652096.png?v=1" width="20" height="20"> {topic-listings} - Lists advertising/listing servers.
* <img src="https://cdn.discordapp.com/emojis/390351386006650892.png?v=1" width="20" height="20"> {topic-politics} - Lists political servers.
* <img src="https://cdn.discordapp.com/emojis/390351386178748416.png?v=1" width="20" height="20"> {topic-gaming} - Lists gaming-related servers.
* <img src="https://cdn.discordapp.com/emojis/390351386270760960.png?v=1" width="20" height="20"> {topic-media} - Lists media-related servers; not including art or anime.
* <img src="https://cdn.discordapp.com/emojis/390351385868369930.png?v=1" width="20" height="20"> {topic-anime} - Lists anime-related servers.
* <img src="https://cdn.discordapp.com/emojis/390351386338000906.png?v=1" width="20" height="20"> {topic-rp} - Lists roleplay servers.
* <img src="https://cdn.discordapp.com/emojis/390351385746735105.png?v=1" width="20" height="20"> {topic-art} - Lists art-related servers.
* <img src="https://cdn.discordapp.com/emojis/390351386413498368.png?v=1" width="20" height="20"> {topic-shitposting} - Lists shitposting/meme servers; does not include NSFW servers.
* <img src="https://cdn.discordapp.com/emojis/390351386283474964.png?v=1" width="20" height="20"> {topic-misc} - Lists miscellaneous servers; servers that don't belong in any other topic.
* <img src="https://cdn.discordapp.com/emojis/390355271018348544.png?v=1" width="20" height="20"> {topic-tech} - Lists tech-related servers.
* <img src="https://cdn.discordapp.com/emojis/390356185557237763.png?v=1" width="20" height="20"> {topic-nsfw} - Lists **not-safe-for-work** servers.
* <img src="https://cdn.discordapp.com/emojis/390355588443406347.png?v=1" width="20" height="20"> {topic-sport} - Lists sports-related servers.
* <img src="https://cdn.discordapp.com/emojis/390351386304446464.png?v=1" width="20" height="20"> {topic-eu} - Lists European servers. 
* *Icons from https://materialdesignicons.com/.*

## `usl.check`

The `usl.check` command lists all channels that have been set with a topic.

![](https://i.imgur.com/lVoC5WY.png)

## `usl.submit` 
* This command only works in Direct Messages!

The `usl.submit` command allows users to submit a server via the USL Cross-post bot. Once successfully submitted, the submission is sent to a private channel in the main United Server Listings server to be approved. Once approved, it is sent to the respective channels in other servers. (a server submitted to the discussion topic would then be sent to whatever channel is set as the `{topic-discussion}` channel) **Servers submitted via this bot are checked by USL Invite Managers and must comply with the USL Server Policy.**
