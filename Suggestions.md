# Invocation & Functionality
`/hbsuggest <string>`

Create an embed in a designated channel (see below) that contains the **suggestion author's Discord name** and **the string of text** provided in the invocation.

***

# main.py
**Function Name:** suggest(ctx, *, arg):
* ctx stands for **context**, which is the user who invoked the command in this case.
* (*, arg) are arguments that tell the bot to take every item provided after the invocation as the text string for the suggestion.

# Implementation
Identify the following line in the main.py function `channel = ctx.guild.get_channel(CHANNEL_ID)` where `CHANNEL_ID` is substituted for the numerical channel ID assigned by Discord.
