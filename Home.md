ntcan
===

sample c
---
1. `cd ~/esdcan-pci200-linux-2.6.x-x86-3.10.1/example`
2. create a sample c file [rcv_msg.c](rcv_msg.c), 
[tx_msg.c](tx_msg.c)
[inquire.c](inquire.c)
[dio.c](dio.c)

compile and link rcv_msg.c
---
1. `~/pci200_pci331_setup.sh 200`
2. `gcc -o rcv_msg rcv_msg.c -I../include/ -L../lib32/ -lntcan`

use make file
---
1. create a makefile named [make.example](make.example) in example directory.
2. `make -f make.example`

execute it
---
1. `./rcv_msg`


remarks
---
1. blocking -- canRead(), canWrite()
2. non-blocking -- canTake(), canSend()

