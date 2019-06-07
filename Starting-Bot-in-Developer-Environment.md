The bot is built to work primarily on our server, and because of that, some paths/files may need to be temporarily adjusted on your computer.

### GitHub API Wrapper

You will need to comment out the `+report` command's code, and its GitHub API wrapper instance (defined somewhere in between the `import` statements and the `on_ready` function), as we aren't publishing our personal access token for [@RDILBot](https://github.com/RDILBot) for security reasons.

### Discord

You will need to create your own bot [here](https://discordapp.com/developers) (new application -> build a bot -> create bot) and generate/supply a token (which needs to be pasted on to the **first** line of your `tokens.txt` file).
