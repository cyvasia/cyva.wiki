```console
user@pc:~$ mkdir projects
user@pc:~$ cd projects
user@pc:~/projects$ git clone --recursive https://github.com/cyvasia/cyva
user@pc:~/projects$ cd cyva
user@pc:~/projects$ mkdir -p cyva/build
user@pc:~/projects$ cd cyva/build
user@pc:~/projects/cyva/build$ cmake .. && cd ..
user@pc:~/projects/cyva$ make
```

The executable `cyvad` is responsible for syncing up with other nodes in the network and follow the established consensus. The other executable, `cli_wallet`, is used to manage the private keys and communicate with the blockchain with help of `cyvad`. Both, the blockchain data and the private data are stored in `~/.cyva` directory.
