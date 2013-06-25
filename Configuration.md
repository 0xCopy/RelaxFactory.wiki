

via: jim@keyframe:~/work/RelaxFactory$ grep -ir .getVar .|tee >(tr  _ .|tr [A-Z] [a-z])

| env        | default            | java -D property  |
| ------------- |:-------------:| -----:|
| RXF_REALTIME_CUTOFF | 3 |rxf.server.realtime.cutoff
| RXF_TIMEOUT_UNIT | SECONDS (HOURS in DEBUG_JSON_SEND MODE) | rxf.server.timeout.unit
| RXF_SERVER_CONTENT_ROOT | ./ | rxf.server.content.root
| RXF_ORGNAME| rxf_ | rxf.server.orgname

 