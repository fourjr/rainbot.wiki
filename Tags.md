Permission level required: 6

# Commands
`tag create <tag> [value]` - leave value as blank to remove
`tag list`

# Variables
| Name     | Description |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| `invoked`| [Message](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Message) that invoked the tag            |
| `guild`  | [Guild](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Guild) that the member joined.             |
| `channel`| [TextChannel](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.TextChannel) the command is ran from |
| `bot`    | [ClientUser](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.ClientUser) of the bot.               |

Example: `tag add membercount We have {guild.member_count} members now!`

# Embeds
For embeds, you'd have to send the JSON representation of the embed.    
1. You can use [this tool](https://leovoel.github.io/embed-visualizer/) to generate JSON representations.
2. Copy the JSON from the left and paste it into [hastebin](https://hasteb.in/). Save it (`Ctrl` + `S` or the save button on the right)
3. Copy the URL and paste it into Discord
4. Your final command would then be `tag add tagname https://hasteb.in/theurl`.

##### If you want to use your own text saver thing instead of hastebin, send the raw URL.
For example: https://hasteb.in/raw/about.md
