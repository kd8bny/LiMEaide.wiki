## Lets show some basic outputs and what to expect etc

### What to expect
- An output directory with the date and time *in LiMEaide/output/*
- A RAM dump with specified name *default:dump.bin*
- A Volatility profile *\<kernel version\>.zip*

### Example output
In the following example we connect to *192.168.234.130* with the *user* account. *user* only has sudo privileges.
```
user@ubuntu:~/LiMEaide$ python3 limeaide.py -s user 192.168.234.130

            .---.                                                     _______
            |   |.--. __  __   ___         __.....__              .--.\  ___ `'.         __.....__
            |   ||__||  |/  `.'   `.   .-''         '.            |__| ' |--.\  \    .-''         '.
            |   |.--.|   .-.  .-.   ' /     .-''"'-.  `.          .--. | |    \  '  /     .-''"'-.  `.
            |   ||  ||  |  |  |  |  |/     /________\   \    __   |  | | |     |  '/     /________\   |
            |   ||  ||  |  |  |  |  ||                  | .:--.'. |  | | |     |  ||                  |
            |   ||  ||  |  |  |  |  |\    .-------------'/ |   \ ||  | | |     ' .'\    .-------------'
            |   ||  ||  |  |  |  |  | \    '-.____...---.`" __ | ||  | | |___.' /'  \    '-.____...---.
            |   ||__||__|  |__|  |__|  `.             .'  .'.''| ||__|/_______.'/    `.             .'
            '---'                        `''-...... -'   / /   | |_   \_______|/       `''-...... -'
                                                         \ \._,\ '/
                                                          `--'  `
            by kd8bny v1.2.1 

LiMEaide is licensed under GPL-3.0
LiME is licensed under GPL-2.0

Attempting secure connection user@192.168.234.130
Password: 
sending LiME
done.
3.16.0-4-686-pae
building kernel module 3.16.0-4-686-pae
make -C /lib/modules/3.16.0-4-686-pae/build CONFIG_DEBUG_INFO=y M="/home/user/lime" modules
make[1]: Entering directory '/usr/src/linux-headers-3.16.0-4-686-pae'
make[1]: Entering directory `/usr/src/linux-headers-3.16.0-4-686-pae'
  CC [M]  /home/user/lime/disk.o
  CC [M]  /home/user/lime/main.o
  LD [M]  /home/user/lime/lime.o
  Building modules, stage 2.
  MODPOST 1 modules
  CC      /home/user/lime/lime.mod.o
  LD [M]  /home/user/lime/lime.ko
make[1]: Leaving directory '/usr/src/linux-headers-3.16.0-4-686-pae'
mv lime.ko lime-3.16.0-4-686-pae.ko
Installing LKM and retrieving RAM
 
done.
Changing permissions
 
Creating Bzip2...compressing the following

dump.bin
Beam me up Scotty
Transfer of 'dump.bin.bz2' is at 32768/603611362 bytes (0.0%)
Transfer of 'dump.bin.bz2' is at 60391424/603611362 bytes (10.0%)
Transfer of 'dump.bin.bz2' is at 120750080/603611362 bytes (20.0%)
Transfer of 'dump.bin.bz2' is at 181108736/603611362 bytes (30.0%)
Transfer of 'dump.bin.bz2' is at 241467392/603611362 bytes (40.0%)
Transfer of 'dump.bin.bz2' is at 301826048/603611362 bytes (50.0%)
Transfer of 'dump.bin.bz2' is at 362184704/603611362 bytes (60.0%)
Transfer of 'dump.bin.bz2' is at 422543360/603611362 bytes (70.0%)
Transfer of 'dump.bin.bz2' is at 482902016/603611362 bytes (80.0%)
Transfer of 'dump.bin.bz2' is at 543260672/603611362 bytes (90.0%)
Transfer of 'dump.bin.bz2' is at 603611362/603611362 bytes (100.0%)
Memory extraction is complete

dump.bin.bz2 is in ./output/2017-03-16T12:27:40.649393/
Attempting to grab files for volatility profile
Obtaining System.maps
 
done.
Obtaining symbols
done.
Profile complete place in volatility/plugins/overlays/linux/ in order to use
Profile generated
cleaning up...
  adding: 3.16.0-4-686-pae.dwarf (deflated 91%)
  adding: System.map-3.16.0-4-686-pae (deflated 75%)
 
Removing LKM...standby
 
Clean attempt complete
```