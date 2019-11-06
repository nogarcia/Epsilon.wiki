# Configuration

Epsilon's config file is located at `config/config.json`.

A sample configuration is in the same directory at `config.sample.json`. The simple way to get a bare instance of Epsilon running is to copy the sample file to the config file, just fill out the `token` field and run Epsilon, but it's possible to configure more features.

## Config Fields

### Prefix

The prefix is configurable in the `prefix` field and defaults to `>`. If you want Epsilon to respond to commands prefixed with `<` or `&`, all you need to do is set the value.

### Cogs

Epsilon is organized with discord.py's Cogs extension. The `cogs` field is an array of paths in the format `folder.file` and points to cogs that Epsilon will load on startup. You can add more to point to a new cog.

### Kaomoji

Epsilon is able to send kaomoji after recieving the `kaomoji [kaomote]` command. Kaomoji are retrieved from the `kaomotes` dictionary by looking by key for the requested kaomoji.

To add a new kaomoji, add another item with the key of the name and a value of the actual kaomoji with markdown characters escaped.

### ICNDB

Epsilon is able to retrieve Chuck Norris ~~jokes~~ facts from the Internet Chuck Norris Database API.

The `include` field is an array of strings to limit responses to certain categories.

The `exclude` field is an array of strings to exclude certain categories from the results.
