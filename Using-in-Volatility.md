## Great Job! you dumped the RAM
Now how to we use it in Volatility

### Easy as it can be 
Read better examples [here](https://github.com/volatilityfoundation/volatility/wiki/Linux#using-the-profile)

1. Copy the zip file to 
`[volatility dir]/volatility/plugins/overlays/linux/`
2. Test if Volatility can find it 
`python vol.py --info | grep Linux`
3. Use it!
`python vol.py -f [path/to/memimage] --profile=[profile name] [volatility plugin]`