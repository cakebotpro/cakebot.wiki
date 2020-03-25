# Starting Bot in Development Environment

The bot is built to work primarily on our server, and because of that, some files may need to be adjusted on your computer.

## GitHub API Wrapper

Normally, you will need to not provide a token (used by the `+report` command, and its GitHub API wrapper instance), as we aren't publishing our personal access token for [@RDILBot](https://github.com/RDILBot) for security reasons.

If you really must use it (e.g. for testing), follow [this guide to creating a personal access token](https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line#creating-a-token) (make sure you add `gist` and `repo:public_repo` permissions at the very least), then paste the generated token into the "github" field of the "tokens" object in your `config.json`.

## Discord

You will need to create your own bot [here](https://discordapp.com/developers) (new application -> build a bot -> create bot) and generate/supply a token (which needs to be pasted into the "discord" value of the "tokens" object in the `config.json` file).
