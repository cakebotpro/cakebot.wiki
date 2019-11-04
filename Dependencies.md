You will need to install dependencies (see section below) before you can start developing, so your IDE can assist you in development.

## Installing

> Note: you may want to [create a `virtualenv` first](https://github.com/cakebotpro/cakebot/wiki/Virtual-Environments#create-virtualenv).

Please run this in a terminal:
```none
python3.7 -m pip install --upgrade --user -r requirements.txt
```

If this fails, check that you have [pip](https://pip.pypa.io/en/stable/) installed for your [Python version](https://github.com/cakebotpro/cakebot/wiki/Python-Version).

## Adding

You can use this format to add it to our `requirements.txt`:
```none
name-of-package-on-pypi==version
```

## Staff Section

### `~/.pypirc`

> Only follow this section if you know what you are doing.
> Since we employ [our own private PyPI server](https://cakebot.mycloudrepo.io), you may need to create a [`~/.pypirc` file](https://truveris.github.io/articles/configuring-pypirc/) on your computer.

Here is a template:
```ini
[distutils]
index-servers =
  cakebot
  pypi

[cakebot]
repository: https://rdil.mycloudrepo.io/repositories/cakebot
```