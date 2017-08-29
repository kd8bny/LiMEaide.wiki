## Options for LiMEaide
The general format is

`limeaide.py [OPTIONS] REMOTE_IP`

### With the following options
- Help
  - Show the help dialog
- User
  -  Execute memory grab as specified user (with sudo privileges)
- Profile
  - Skip the usage of the interactive profiler by providing the distribution, kernel version, and architecture of the remote client.
- No Profiler
  - Do *NOT* run profiler and force the creation of a new module/profile for the client.
- Don't Compress
  - Do not compress RAM dump before transferring
--delay-pickup
    Execute a job to create a RAM dump on target system that you will retrieve later.  The stored job
    is located in the scheduled_jobs/ dir that ends in .dat

-P, --pickup <path to job file .dat>
    Pick up a job you previously ran with the --delayed-pickup switch.
    The file that follows this switch is located in the scheduled_jobs/ directory
    and ends in .dat
- Output
  - Change name of output file
- Case Number
  - Append a case number before the output directory 
- Force Clean
  - Force LiMEaide to clean up if a deploy fails


#### Help
Shows the help dialog

`-h, --help`

#### User
Execute memory grab as specified sudo user. This is useful when root privileges are not granted or if root login over SSH is not allowed

`-u, --user`

#### Profile
Skip the profiler by providing the distribution, kernel version, and architecture of the remote client.

`-p, --profile`

#### No profiler
Do NOT run profiler and force the creation of a new module/profile for the client.

`-N, --no-profiler`

#### Don't Compress
Do not compress memory file. By default memory is compressed on host. This may not be the most forensically sound option, however, I have seen a 60-80% reduction in file size. If you experience issues, toggle this flag

`-C, --dont-compress`

#### Delay Pick-up
--delay-pickup
    Execute a job to create a RAM dump on target system that you will retrieve later.  The stored job
    is located in the scheduled_jobs/ dir that ends in .dat

#### Pick-up
-P, --pickup <path to job file .dat>
    Pick up a job you previously ran with the --delayed-pickup switch.
    The file that follows this switch is located in the scheduled_jobs/ directory
    and ends in .dat

#### Output
Change name of output file. Default is dump.bin

`-o, --output`

#### Append Case Number
Gives you the ability to append a case number before the date in the output directory

`-c, --case`

#### Force Clean
If LiMEaide fails for any reason clean the remote client before attempting again

`--force-clean`