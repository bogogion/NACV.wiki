# Server setup/information

The server is the only current way to access data from the Pi and send it directly to the RoboRIO

FRC defines ports `5800-5810` as usable ports (ports may change, make sure to read game manual to double check) for any application

By default NACV uses port 5805 to communicate

## Java Side setup
There is a java code example inside the repo under `exp/`.

The basic idea is
- Setup a UDP receiving socket for the defined port (5805)
- Read bytes from the socket
- Process the bytes

## Byte layout
This is important in order to understand how this works

```
|-------------|
|0  1234 5678 |
|id dist angle|
|-------------|
```

- First byte is the id, has a range of 0-128 (ids used in 2023 are 1-8)
- The next 4 bytes are the distance, it's saved as a float
- The next 4 bytes after that are angle, it's saved as a float

## Raspberry Pi / Non RoboRio setup
Change the default ip address (under server/server_client.h under C_IP) to the ip address of the RoboRIO.

By default port `5805` is not going to be open, to open it run

```
sudo iptables -A OUTPUT -p udp -m udp --dport 5805 -j ACCEPT
sudo iptables-save
```

*Make sure port is type of UDP*

## Setup for testing
For windows:
- Open Firewall
- Add port 5805 UDP for input

For linux:

*By default, iptables DOES NOT SAVE. Run* `sudo iptables-save` *to save it after reboot*

```
sudo iptables -A INPUT -p udp -m udp --dport 5805 -j ACCEPT
```
