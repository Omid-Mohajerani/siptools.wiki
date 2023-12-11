sipsak is a command-line tool used for SIP (Session Initiation Protocol) testing and diagnostics. It is designed to send various requests to a SIP server, allowing users to check the server's response and perform different SIP-related tasks.

## Ping a SIP Server:

```shell
sipsak -s sip:server_ip
```

This command sends a SIP OPTIONS request to the specified SIP server to check its availability.

```shell
sipsak -vvv -s sip:server_ip
```
-vvv Increase verbosity for detailed output.

## User Location (Register/Unregister):

-U activates the usrloc mode. It is used to perform User Location testing. User Location is a fundamental aspect of SIP communication. It involves the registration and tracking of users' locations by a SIP registrar server.

Send REGISTER
```shell
sipsak -U -s sip:myusername@206.189.58.17
```
Send REGISTER with authentication 
```shell
sipsak -U -a mypass -u myusername -s sip:myusername@206.189.58.17
```
