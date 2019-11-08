# Setup

The first step in setting up an Epsilon instance is to checkout the code.

```console
$ git clone https://github.com/Shrubhog/Epsilon.git
Cloning into 'Epsilon'...
remote: Enumerating objects: 98, done.
remote: Counting objects: 100% (98/98), done.
remote: Compressing objects: 100% (53/53), done.
remote: Total 98 (delta 47), reused 85 (delta 36), pack-reused 0
Unpacking objects: 100% (98/98), done.
```

Epsilon is written in Python 3, and requires a lot of dependencies from pip. To install them, the following command should be sufficient.

```console
$ pip install bs4 discord.py numexpr numpy requests hurry.filesize
Processing /home/user/.cache/pip/wheels/a0/b0/b2/4f80b9456b87abedbc0bf2d52235414c3467d8889be38dd472/bs4-0.0.1-cp37-none-any.whl
Collecting discord.py
  Using cached https://files.pythonhosted.org/packages/06/93/1731277bf7e9d7a0154613d632693c90cc3cdf360a904df624c8932f9337/discord.py-1.2.4-py3-none-any.whl
Collecting numexpr
  Using cached https://files.pythonhosted.org/packages/2c/69/274c2b81b9bdf7783150461c8982f23248dc917402ed4c6f8aa4b90bb98e/numexpr-2.7.0-cp37-cp37m-manylinux1_x86_64.whl
[snip]
Processing /home/user/.cache/pip/wheels/e3/f0/13/d7c1c5cd76ef321fb635ce79232ca973cd0c91fabaaa71e1c7/yarl-1.3.0-cp37-none-any.whl
Collecting multidict<5.0,>=4.0
  Using cached https://files.pythonhosted.org/packages/88/f0/4d4cbd1a3744e3985efa49682352d0703df653ffa76b81f10fed86599a50/multidict-4.5.2-cp37-cp37m-manylinux1_x86_64.whl
Installing collected packages: soupsieve, beautifulsoup4, bs4, attrs, chardet, async-timeout, idna, multidict, yarl, aiohttp, websockets, discord.py, numpy, numexpr, certifi, urllib3, requests
Successfully installed aiohttp-3.5.4 async-timeout-3.0.1 attrs-19.3.0 beautifulsoup4-4.8.1 bs4-0.0.1 certifi-2019.9.11 chardet-3.0.4 discord.py-1.2.4 idna-2.8 multidict-4.5.2 numexpr-2.7.0 numpy-1.17.3 requests-2.22.0 soupsieve-1.9.5 urllib3-1.25.6 websockets-6.0 yarl-1.3.0
```

Epsilon runs off of a config file located in `config/config.json`, which is ignored by git so you don't have to worry about it being checked in. A sample config file can be found at `config/config.sample.json`. Copy the file to `config.json` and at the very least edit the `token` field to your Discord bot token. If you don't have one, follow [the next section](https://github.com/Shrubhog/Epsilon/wiki/Installation%3A-Discord-App-Setup) to set that up.

Run Epsilon by running `epsilon.py` with Python 3.x.
