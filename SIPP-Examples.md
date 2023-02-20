Send 10 Call (INVITE) to 1001@192.248.181.211 with rate limit of 6 (-l 2 ) calls per second  - After Call answered pause for 20000 ms and Hangup (BYE)
```
./sipp -sn uac -d 20000 -s 1001 192.248.181.211  -m 12 -l 2
```

|      option                      | Description                   |
|:--------------------------------:|:----------------------------|
| -sd                              |Use a default scenario embedded in sipp |
| -d                              |Controls the length of calls. More precisely, this controls the duration of 'pause' instructions in the scenario, if they do not have a 'milliseconds' section. Default value is 0 and default unit is milliseconds|
| -s                             |Set the username part of the request URI. Default is 'service'. |
| -m                              |Stop the test and exit when 'calls' calls are processed |
| -l                              | Set the maximum number of simultaneous calls. Once this limit is reached,traffic is decreased until the number of open calls goes down. Default: (3 * call_duration (s) * rate).|

                      


                      
                        
