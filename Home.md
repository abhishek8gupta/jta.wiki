Welcome to the jta wiki!

Executable scripts are located in `bin` folder

### Usage
```
./jta
usage: jta
 -d,--details        details of thread dump
 -i,--input <arg>    input file path (mandatory if PID is not specified)
 -o,--output <arg>   output file
 -p,--pid <arg>      jvm process id (mandatory if input file path is not
                     specified)
 -s,--summary        summary of thread dump
 -st,--stacktrace    stacktrace of thread dump
```

### Examples
```
./jta -p 21236 -s
Sep 07, 2020 10:50:05 PM com.aa.JVM.JTA main
INFO: command line arguments [-p, 21236, -s]
Sep 07, 2020 10:50:05 PM com.aa.JVM.ThreadDumpFileHandler writeToFile
INFO: writing thread dump to /tmp/jta/1599544205081/td_1599544205128.txt
+--------------------+--------------------+
|               GROUP|               COUNT|
+--------------------+--------------------+
|                GC t|                   8|
|              others|                  19|
+--------------------+--------------------+


+--------------------+--------------------+
|               STATE|               COUNT|
+--------------------+--------------------+
|                  NA|                  10|
|            RUNNABLE|                  12|
|             WAITING|                   4|
|       TIMED_WAITING|                   1|
+--------------------+--------------------+
|               TOTAL|                  27|
+--------------------+--------------------+
```