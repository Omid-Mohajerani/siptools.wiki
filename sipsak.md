
## usrloc

-U activates the usrloc mode.
-U switch is used to perform User Location testing. User Location is a fundamental aspect of SIP communication. It involves the registration and tracking of users' locations by a SIP registrar server.

Send REGISTER
```shell
sipsak -U -s sip:myusername@206.189.58.17
```
Send REGISTER with authentication 
```shell
sipsak -U -a mypass -u myusername -s sip:myusername@206.189.58.17
```
