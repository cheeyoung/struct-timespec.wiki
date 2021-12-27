## Unix timestamp
Linux and Solaris 11.4
```
$ /usr/bin/date +%s.%N
1640601885.242854160
```
AIX 7.2
```
$ /usr/bin/date +%s
1629438250
```

## Format strings
Format (Linux), Field Descriptors (AIX), Conversion Specifiers (Solaris)  

Linux, HP-UX B.11.31, and SunOS 5.10  
```
$ /usr/bin/date +"%Y-%m-%d %H:%M:%S GMT%z (%Z)"
2021-12-27 22:21:46 GMT+0900 (KST)
```
```
$ /usr/bin/date +"%d-%b-%Y (%a) %H:%M:%S GMT%z (%Z)"
27-Dec-2021 (Mon) 22:29:07 GMT+0900 (KST)
```  
Linux and Solaris
```
$ /usr/bin/date -d @1548883934 +"%d-%b-%Y (%a) %H:%M:%S GMT%z (%Z)"
31-Jan-2019 (Thu) 06:32:14 GMT+0900 (KST)
```

The others: AIX, HP-UX 11.11 9000/800  
```
$ /usr/bin/date +"%Y-%m-%d %H:%M:%S %Z"
2021-12-27 22:25:38 KST
```  

## man pages  
[date Command](https://www.ibm.com/docs/en/aix/7.2?topic=d-date-command) in BOS - AIX 7.2  
[date(1)](https://www.mankier.com/1/date) in Package coreutils-common - Linux  
[date(1g)](https://docs.oracle.com/cd/E88353_01/html/E37839/date-1g.html), [date(1)](https://docs.oracle.com/cd/E88353_01/html/E37839/date-1.html) and [strftime(3C)](https://docs.oracle.com/cd/E88353_01/html/E37843/strftime-3c.html) - Solaris 11.4  