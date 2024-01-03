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

## User Location (Register/Unregister) Mode:

-U activates the usrloc mode. It is used to perform User Location testing. User Location is a fundamental aspect of SIP communication. It involves the registration and tracking of users' locations by a SIP registrar server.

Send REGISTER
```shell
sipsak -U -s sip:myusername@mysipserver
```
example
```shell
sipsak -U -s sip:5555@207.154.250.98
```

Send REGISTER with authentication 
```shell
sipsak -U -a mypass -u myusername -s sip:myusername@mysipserver
```
example:
```shell
sipsak -U -a mypass -u myusername -s sip:myusername@207.154.250.98
```

## INVITE mode:

-I Activates the Invites cycles within the usrloc mode. It should be combined with -U.  In this combination sipsak first registers a user, and then simulates an invitation to this user. First, an Invite is sent, this is replied to with 200 OK, and finally, an ACK is sent.

Send an INVITE to 6666 from user SIP User 5555 and SIP password bvyd1O2zpaLMpcI
```shell
sipsak -I  -s sip:6666@server_ip  -c sip:5555@127.0.0.1 -u 5555 -a bvyd1O2zpaLMpcI
```
-c ---> use the given URI as From in MESSAGE

## Adding a header: 
-j  adds additional headers to the request

```shell
sipsak -I  -s sip:1001@server_ip  -c sip:omid@127.0.0.1 -u omid -a KqXd1asg4X1q3GN -j 'P-Asserted-Identity: Alice <sip:alice@omid.blog>'
```
## Reading SIP message from the file 
 -f FILE           the file which contains the SIP message to send
