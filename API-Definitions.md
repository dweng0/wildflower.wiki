_This document is designed to give an overview of the REST interface style used in this project_

# Client Server Interactions

There are several interactions a client machine needs to make in order to load the correct assets and be placed in the correct game.

URL Layout

The url will be laid out in the following format:

`~/game/:object/:id`

With additional objects and their ids appended as needed (depending on the complexity of the object being queried)

### game
This is the url handler and will change based on what 'handler' is being used to handle the request

### :object
This is the that we require from the server, and may contain additional :objects and/or :ids depending on the request

### :id
This is the id for the unique object.

## Fetch a manifest for a game

`~/game/manifest/:id`

The manifest will contain all the necessary urls to load up the game, such as textures, models, skyboxes etc. This can be seen as the initial handshake

## Fetch assets for a map

_skybox_  - `~/game/map/:id/skybox/:id`

_texture_ - `~/game/map/:id/texture/:id`

_heightmap_ - `~/game/map/:id/heightmap/:id`


## Fetch assets for a commander (avatar)

_texture_ - `~/game/commander/:id/texture/:id`

