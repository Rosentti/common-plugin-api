# common-plugin-api
(name WIP) Protocol and tech specs to unite different game stores under one API, easily usable from any kind of UI

## Drafts
Look in the issues tab to see things still under discussion. To create an API, we need to consult various store's developers to make sure one unified API can fit their needs, while still being generic enough.

## Encoding 
Currently, we think Protobuf is the best solution for the encoding. It is widely available in various programming languages, easy to work with, typed, fast to serialize/deserialize, extremely simple to send over anything.

## Transport(s?)
Transports move data from the plugins to the host. Alternatively, if we integrate a daemon-based model, we could also use another transport for the hosts API.
The transport(s? are multiple transports reasonable?) should be, ideally, easy to work with in any programming language, both for plugin developers but especially for host developers. 

## Host
The host is something that loads the plugins. It may then take user interaction in some way (GUI, TUI, imagination's the limit)
This could also be a daemon, implemented once, which then provides another way to access the data from the plugins.

## Non-storefront plugins
Sometimes, people want more than just the basics. We should support for example, artwork, compat tool, game length etc.
