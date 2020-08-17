# Commands

## Hello

`/hello`

A basic hello world command. 

Requires permission `testplugin.hello`

## Launch

`/launch [velocity] [player]`

Launches either self or another player with a given velocity (default 2). To launch another player, velocity must be provided. 

Requires permission `testplugin.launch` to launch self, and `testplugin.launch.others` to launch others

## Doctor

`/doctor`

Generates a clickable text link which heals the command sender for 2 hearts. Free on the NHS.

Requires permission `testplugin.doctor`