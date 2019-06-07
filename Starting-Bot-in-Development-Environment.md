The bot is built to work primarily on our server, and because of that, some paths/files may need to be temporarily adjusted on your computer.

## GitHub API Wrapper

Normally, you will need to comment out the `+report` command's code, and its GitHub API wrapper instance (defined somewhere in between the `import` statements and the `on_ready` function), as we aren't publishing our personal access token for [@RDILBot](https://github.com/RDILBot) for security reasons.

> Note: If you are not developing any features related to the `github` module, use the instructions above and skip to [here](#discord). Otherwise, read the next few sentences.

If you really must use it, instead of commenting it out, follow [this guide to creating a personal access token](https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line#creating-a-token) (make sure you add `gist` and `repo:public_repo` permissions at the very least), then paste the generated token into the **second line** of your `tokens.txt` file.

## Discord

You will need to create your own bot [here](https://discordapp.com/developers) (new application -> build a bot -> create bot) and generate/supply a token (which needs to be pasted on to the **first** line of your `tokens.txt` file).
