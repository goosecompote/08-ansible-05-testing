### Домашнее задание к занятию 5 «Тестирование roles» Павлов Дмитрий  

![Задание](/pic/pic01.png)  
![Задание](/pic/pic02.png)  
![Задание](/pic/pic03.png)  
![Задание](/pic/pic04.png)  
![Задание](/pic/pic05.png)  
![Задание](/pic/pic06.png)  

```
WARNING  Driver docker does not provide a schema.
WARNING  Driver docker does not provide a schema.
INFO     default ➜ discovery: scenario test matrix: destroy, create, converge, verify, destroy
INFO     default ➜ prerun: Performing prerun with role_name_check=0...
INFO     default ➜ destroy: Executing
INFO     Sanity checks: 'docker'

PLAY [Destroy] *****************************************************************

TASK [Remove containers] *******************************************************
ok: [localhost] => (item=oraclelinux8)
ok: [localhost] => (item=ubuntu)

TASK [Remove network] **********************************************************
ok: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ destroy: Executed: Successful
INFO     default ➜ create: Executing

PLAY [Create] ******************************************************************

TASK [Create molecule network] *************************************************
changed: [localhost]

TASK [Create container] ********************************************************
changed: [localhost]

TASK [Create container2] *******************************************************
changed: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=3    changed=3    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ create: Executed: Successful
INFO     default ➜ converge: Executing

PLAY [Converge] ****************************************************************

TASK [ensure tmp exists] *******************************************************
ok: [ubuntu]
ok: [oraclelinux8]

TASK [install python3 on deb] **************************************************
ok: [ubuntu]
ok: [oraclelinux8]

TASK [install python3 on rpm] **************************************************
ok: [oraclelinux8]
ok: [ubuntu]

TASK [gather facts after python install] ***************************************
ok: [oraclelinux8]
ok: [ubuntu]

TASK [include vector role] *****************************************************
included: vector_role for oraclelinux8, ubuntu

TASK [vector_role : install deps] **********************************************
changed: [oraclelinux8]
changed: [ubuntu]

TASK [vector_role : download vector archive] ***********************************
changed: [oraclelinux8]
changed: [ubuntu]

TASK [vector_role : create temp dir] *******************************************
changed: [ubuntu]
changed: [oraclelinux8]

TASK [vector_role : unpack vector archive] *************************************
changed: [oraclelinux8]
changed: [ubuntu]

TASK [vector_role : find vector binary after unarchive] ************************
ok: [ubuntu]
ok: [oraclelinux8]

TASK [vector_role : fail if vector binary not found] ***************************
skipping: [oraclelinux8]
skipping: [ubuntu]

TASK [vector_role : install vector binary] *************************************
changed: [oraclelinux8]
changed: [ubuntu]

PLAY RECAP *********************************************************************
oraclelinux8               : ok=11   changed=5    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
ubuntu                     : ok=11   changed=5    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

INFO     default ➜ converge: Executed: Successful
INFO     default ➜ verify: Executing

PLAY [Verify] ******************************************************************

TASK [vector is installed] *****************************************************
ok: [oraclelinux8]
ok: [ubuntu]

TASK [show version] ************************************************************
ok: [oraclelinux8] => {
    "vector_version.stdout": "vector 0.37.1 (x86_64-unknown-linux-gnu cb6635a 2024-04-09 13:45:06.561412437)"
}
ok: [ubuntu] => {
    "vector_version.stdout": "vector 0.37.1 (x86_64-unknown-linux-gnu cb6635a 2024-04-09 13:45:06.561412437)"
}

PLAY RECAP *********************************************************************
oraclelinux8               : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
ubuntu                     : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ verify: Executed: Successful
INFO     default ➜ destroy: Executing

PLAY [Destroy] *****************************************************************

TASK [Remove containers] *******************************************************
changed: [localhost] => (item=oraclelinux8)
changed: [localhost] => (item=ubuntu)

TASK [Remove network] **********************************************************
changed: [localhost]

PLAY RECAP *********************************************************************
localhost                  : ok=2    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

INFO     default ➜ destroy: Executed: Successful
INFO     default ➜ scenario: Pruning extra files from scenario ephemeral directory
INFO     Molecule executed 1 scenario (1 successful)
```