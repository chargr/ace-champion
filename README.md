# ACE Champion
`ace-champ` is a quick rust wrapper for linux to execute and monitor AssettoCorsaEVOServer.

## Usage
```
ace-champ -S /path/to/server/install start cfg/
```
where `cfg/` is the a directory containing settings.json (`-configjson`) and season.json (`-seasonjson`)

`wine` will be used from $PATH

### Examples
```
# launch server installed in /data/steam/AC-EVO-Server using the configuration provided in ./example/
ace-champ start -S /data/steam/AC-EVO-Server/ ./example/

# stop server
ace-champ stop pcup-test/

# restart server
ace-champ restart pcup-test/
```

## Installation
```
make
make install
```
this will install to `~/.local/bin`.

To install other locations override PREFIX
```
make install PREFIX=/path/to/install
```

## Features
* launch via wine and fork to background
* redirect output to logfile
* pass SIGINT/SIGTERM to process

## TODO
* ServerLauncher.exe command conversion
* Parse output for race and change track
