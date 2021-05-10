#### Collect selected top statistics to a file for a hour

```
top -b -d 01:00 -n 3600 -p 1234,5678,91011 > /tmp/top.txt
```
* -b: Batch mode operation
* -d : Delay time interval as: -d ss.tt (seconds.tenths)
* -n : Number of iterations limit as: -n number
* -p : Monitor PIDs as: -pN1 -pN2 ... or -pN1,N2[,...]

See https://linux.die.net/man/1/top