# ACE Champion
`ace-champ` is a rust wrapper for linux to execute and monitor AssettoCorsaEVOServer.

## Usage
```
ace-champ -S /path/to/server/install start cfg/
```
where `cfg/` is the a directory containing settings.json (`-configjson`) and season.json (`-seasonjson`)

`wine` will be used from $PATH

### Examples
```
# launch server installed in /data/steam/AC-EVO-Server using the configuration provided in ./example/
ace-champ -S /data/steam/AC-EVO-Server/ start ./example/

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
* SIGHUP to restart

## TODO
* ServerLauncher.exe config conversion
* Restart on server crash