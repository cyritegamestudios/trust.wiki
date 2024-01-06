## Overview
Enables sending and receiving IPC (inter process communication) messages between Windower instances. Used to improve addon accuracy and speed when multi-boxing (see [Multi-Boxing](https://github.com/cyritegamestudios/trust/wiki/Multi-Boxing)).

## Values
| Value                  | Description                                                                                                                                                                                                        |
|------------------------|-------------------------|
| `Off`     | Does not send or receive IPC messages | 
| `All`     | Sends and receives IPC messages |    
| `Send`     | Sends but does not receive IPC messages | 
| `Receive`     | Receives but does not send IPC messages | 

## Roles
[Follower](https://github.com/cyritegamestudios/trust/wiki/Follower)