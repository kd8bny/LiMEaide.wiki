## Options for LiMEaide
The general format is

`limeaide.py [OPTIONS] REMOTE_IP`

### With the following options
- Help
  - Show the help dialog
- Sudoer
  -  Execute memory grab as sudo user
- Output
  - Change name of output file
- Case Number
  - Append a case number before the output directory 
- Don't Compress
  - Do not compress RAM dump before transferring
- Don't Create Profile
  - Dont not create Volatility profile
- Force Clean
  - Force LiMEaide to clean up 


#### Help
Shows the help dialog

`-h, --help`

#### Sudoer
Execute memory grab as sudo user. This is useful when root privileges are not granted or if root login over SSH is not    allowed

`-s, --sudoer`

#### Output
Change name of output file. Default is dump.bin

`-o, --output`

#### Append Case Number
Gives you the ability to append a case number before the date in the output directory

`-c, --case`

#### Don't Compress
Do not compress memory file. By default memory is compressed on host. This may not be the most forensically sound option, however, I have seen a 60-80% reduction in file size. If you experience issues, toggle this flag

`-C, --dont-compress`

#### Don't Create Profile
Do not create a volatility profile and do not include files for volatility during transfer. Volatility profile is generated on local machine

`-V, --no-profile`


#### Force Clean
If LiMEaide fails for any reason clean the remote client before attempting again

`--force-clean`