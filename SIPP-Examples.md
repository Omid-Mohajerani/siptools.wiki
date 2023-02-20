## Example 1
```
./sipp -sn uac -d 20000 -s 1001 108.61.211.191  -m 6
```
Send 6 concurrent Calls (INVITE) to 1001@108.61.211.191 . Pause for 20 seconds after Answer and then hangup (send BYE)
|      option                      | Description                   |
|:--------------------------------:|:----------------------------|
| -sd                              |Use a default scenario embedded in sipp |
| -d                              |Controls the length of calls. More precisely, this controls the duration of 'pause' instructions in the scenario, if they do not have a 'milliseconds' section. Default value is 0 and default unit is milliseconds|
| -s                             |Set the username part of the request URI. Default is 'service'. |
| -m                              |Stop the test and exit when 'calls' calls are processed |

![](https://github.com/Omid-Mohajerani/siptools/blob/main/SIPP/screenshots/SIPP01.png?raw=true)

***


Send 6 Call (INVITE) to 1001@108.61.211.191 with rate of 2 calls in 1 second ( at 5000 ms and 10000 ms it generates call)  - After Call answered pause for 20000 ms and Hangup (BYE)
```
./sipp -sn uac -d 20000 -s 1001 108.61.211.191  -m 6 -r 2
```

|      option                      | Description                   |
|:--------------------------------:|:----------------------------|
| -r                              | Set the call rate (in calls per seconds).  | 

***
Send 6 Call (INVITE) to 1001@108.61.211.191 with rate limit of 2 concurrent calls **in 10 second**  - After Call answered pause for 20000 ms and Hangup (BYE)

It sends call in Second 5 and second 10 to ensure we have 2 call in a time period of 10 seconds. 
```
./sipp -sn uac -d 20000 -s 1001 108.61.211.191  -m 6 -r 2 -rp 10000
```
|      option                      | Description                   |
|:--------------------------------:|:----------------------------|
| -sd                              |Specify the rate period for the call rate.  Default is 1 second and default unit is milliseconds.  This allows you to have n calls every m milliseconds |


                      
                        
