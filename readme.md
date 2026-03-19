# Overview
For this level, OvertheWire gives us the following information
```
There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost on the
port you specify as a commandline argument.It then reads a line of text from the connection and compares it to the
password in the previous level (bandit20).If the password is correct, it will transmit the password for the
next level (bandit21).
```
First we'll login to the OverTheWire server using the password of the previous level.
```
ssh -p 2220 bandit20@bandit.labs.overthewire.org
password: 0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO
```

If we execute the ```ls``` command we find the ```suconnect``` archive as the problems says.

To solve this level we need to create a port on listening mode that gives us the previous password and execute the ```suconnect``` archive on that port.

First we create the listening port (it can be any free port) with the following command:

```
echo '0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO' | nc -l -p 1234 &
```
Breaking it down
```
- echo '0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO': We want to receive the password from the previous level as a response when executing the suconnect binary on the port we are going to create. Therefore, we use this command to make the port return the previous password as a response.
- |: This symbol passes the output from the first command to the next command.
-nc: It's used to entablish a connection with the port that we need.
- -l: It indicates that the port we cant to create has to be on listening mode.
- p 1234: It indicates what's the number of the port we want to set as listening.
- &: This symbol indicates that the port we set as listening has to run on background, if we don't use this the connection will close as soon as we want to go back to execute the suconnect command.
```
Now that we have our listening port set on port 1234 we can execute the succonect file.
```
./suconnect 1234
```
And we get the flag (password) for the next level
```
Read: 0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO
Password matches, sending next password
EeoULMCra2q0dSkYj561DX7s1CpBuOBt
```
