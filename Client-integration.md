The chat bot is deployed on several public channels, and works fine, but the way it has to write the messages looks really ugly. But it is possible to conceal that by using client side plugins or modifications.


# Gitter

## [IRC-to-Gitter bridge bot integration](https://github.com/oprypin/userscripts#irc-to-gitter-bridge-bot-integration) userscript

![Screenshot](https://i.imgur.com/ir27Hd6.gif)

This prettifies messages of `FromIRC` by moving the nickname to where it belongs, properly grouping the messages, and even adding randomly generated avatars.

@-completion does **not** work, but you can click IRC nicknames to insert them into the message field.


# HexChat

## [Plugin for HexChat](https://gist.github.com/0e589bfba49c3845cc42b73fd822b7b1#file-bridgebot-real-prefixes-py)

Usage: `/addbot FromGitter @ <>`


# Quassel

## [Patch for Quassel core](https://gist.github.com/5c15d5bbde635196a66e340279423082#file-quassel-core-patch)

This replaces messages `FromGitter | <nickname> message` to `@nickname | message` and also adds fake nicknames to the buffer so that tab completion can work (note that starting nicks with `@` is completely optional).

This modifies only Quassel core (or monolithic), so if you have a separate client (incl. Quasseldroid), it will just work, as long as it connects to a modified core.


# Konversation

## [Patch for Konversation](https://gist.github.com/5c15d5bbde635196a66e340279423082#file-konversation-patch)

This replaces messages `<FromGitter> <nickname> message` to `<@nickname> message`. Tab completion does not work.

# irssi

## [Plugin for irssi](https://scripts.irssi.org/scripts/trigger.pl)

`/trigger add -rawin -regexp '(FromGitter)(.*).<(.*)>.\ (.*)' -replace '$3$2$4'`

This replaces messages `FromGitter | <nickname> message` to `nickname | message`

long messages are split and second part have `FromGitter| message`

Tab completion work

It sometimes put message on status window, don't know why

# weechat 

## gateway_rename.scm

Install script: `/script install gateway_rename.scm`

Edit script configuration `plugins.var.guile.gateway_rename.gateways`, append ` (freenode * FromGitter
.<NICK>.)`