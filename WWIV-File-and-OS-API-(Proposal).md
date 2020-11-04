
# WWIV.FILE Api

package: wwiv.file

## Open File
opt = wwiv.file.open_options()
opt.loc = "gfiles"
- loc is one of:
  - "GFILES": anything allowed
  - "MENU": any *.ans, *.msg, *.b&w allowed 

wwiv.file.open(opt, NAME)
- name is filename
- returns value a wwiv.file.handle.

## Read lines of a file into collection.

l = list()
wwiv.file.readlines(handle, l)
- reads all of the lines from handle into l

## Get file info
info = wwiv.file.info(handle);
- returns  wwiv file info.

## Use file info
t = info.last_modified()
- returns the last modified time as a unix time_t value


# WWIV OS API

package wwiv.os

## Execute command

opt = wwiv.os.exec_options()
opt.type = "DOOR32"
- type is one of "DOOR32", "STDIO", "FOSSIL"
opt.dropfile = "chain.txt"
- dropfile is one of "CHAIN.TXT", "DOOR.SYS"
opt.dir = "TEMP"
- dir is one of
  - "TEMP": Temp directory for node
  - "BBS" : BBS Root Directory

wwiv.exec(opt, cmd)
- cmd is the commandline to execute.