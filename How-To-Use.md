## Quick Guide

1) Install the latest Nano Node release: https://github.com/nanocurrency/nano-node/releases
2) Modify your [config.json](https://github.com/nanocurrency/nano-node/wiki/config.json).

2a) At minimum you will need to change 'rpc_enable' to 'true'

2b) Optionally change 'enable_control' to 'true' if you wish to enable send/recv/account create and other dangerous commands.

2c) Make sure your node rpc 'address' is listening only on your localhost address, especially if 'enable_control' is set as 'true'

3) Start the nano node
4) Download [nano-shell](https://raw.githubusercontent.com/VenKamikaze/nano-shell/master/nano-functions.bash)
5) Edit nano-functions.bash and search for 'NODEHOST'. Make sure it is set to the address and port of your node RPC so the script can communicate with the Nano Node. E.g. NODEHOST="localhost:55000" or NODEHOST="localhost:7076"
6) Source it into your shell, and start using it: source ./nano-functions.bash

For available functions and help, run:
```
nano_shell_help
```
and see the [API-Documentation](API-Documentation)
