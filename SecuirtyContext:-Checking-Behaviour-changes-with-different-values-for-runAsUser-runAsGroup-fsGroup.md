Objservations:

The behaviour of "fsGroup" is different while using PVC's (NFS mount) from "Local".

[NFS mount]

Nexus container from image: sonatype/nexus3:3.38.0

Nexus:
      securityContext:
        runAsUser: 1000 (non-existing in container ]
        runAsGroup: 200 (nexus in /etc/group)
        fsGroup: 200    (nexus in /etc/group)

@host
Path:          /nexus-data/nexus

drwxrwxr-x 14 ubuntu ubuntu 4096 Mar 25 04:46 nexus

@container
$ ls -lrt /nexus-data/f2
-rw-r--r-- 1 1000 nexus 0 Mar 25 05:17 /nexus-data/f2



2) Without "runAsGroup"

      securityContext:
        runAsUser: 1000
        fsGroup: 200 (nexus @/etc/group)

@ container:

$ id
uid=1000 gid=0(root) groups=0(root),200(nexus)


$ ls -ltr f3
-rw-r--r-- 1 1000 root 0 Mar 25 05:40 f3

=====

Trying with ubuntu image with different values:



```
apiVersion: v1
kind: Pod
metadata:
  name: security-context-demo
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  volumes:
  - name: sec-ctx-vol
    emptyDir: {}
  containers:
  - name: sec-ctx-demo
    image: busybox
    command: [ "sh", "-c", "sleep 1h" ]
    volumeMounts:
    - name: sec-ctx-vol
      mountPath: /data/demo
    securityContext:
      allowPrivilegeEscalation: false

```


1)[ Local filesystem :emptryDir() ] Set runAsUser to a non-existing user in the container database:

security-context-demo:

  securityContext:
    runAsUser: 1000
    fsGroup: 100 (users @/etc/group)

@container:

$ id
uid=1000 gid=0(root) groups=0(root),100(users)
ls -l /data
total 4
drwxrwsrwx 2 root users 4096 Mar 25 05:25 demo

$ ls -ltr
total 0
-rw-r--r-- 1 1000 users 0 Mar 25 05:39 f1

===

with NFS mounts
================


```
apiVersion: v1
kind: Pod
metadata:
  name: security-context-demo
spec:
  securityContext:
    runAsUser: 1000
    fsGroup: 100
  volumes:
    - name: testvol
      persistentVolumeClaim:
        claimName: test-pvc
  containers:
  - name: sec-ctx-demo
    image: ubuntu:latest
    command: [ "sh", "-c", "sleep 1h" ]
    volumeMounts:
    - name: testvol
      mountPath: /ram
```



2) Set runAsUser to the one existing in the container OS:
  securityContext:
    runAsUser: 1 (daemon)
    fsGroup: 100 (users @/etc/group)

$ id
uid=1(daemon) gid=1(daemon) groups=1(daemon),100(users)

$ ls -l /ram
-rw-r--r-- 1 daemon daemon 0 Mar 25 06:53 f4

ls -l /ram
ls: cannot open directory '/ram': Stale file handle


Permissions on /ram:

drwxrwxrwx   2 1000 1000 4096 Mar 25 06:53 ram
===

3) Change permissions @host-path (host os level) to 700

  securityContext:
    runAsUser: 1 (daemon)
    fsGroup: 100 (users @/etc/group)


$chmod 700 test

$ls -l /nexus-data
drwx------  2 ubuntu ubuntu 4096 Mar 25 10:53 test


[ inside container.... ]

$$ id
uid=1(daemon) gid=1(daemon) groups=1(daemon),100(users)

$ls -l /ram
ls: cannot access '/ram': Stale file handle

d?????????   ? ?    ?       ?            ? ram


====

4) set to a non-existing container OS user & Change permissions @host-path (host os level) to 700


  securityContext:
    runAsUser: 1 (daemon)
    fsGroup: 100 (users @/etc/group)



$ id
uid=1000 gid=0(root) groups=0(root),100(users)


$ls -l /ram
ls: cannot access '/ram': Stale file handle

d?????????   ? ?    ?       ?            ? ram

====
5) Let the kubernetes create the sub-directory "test" @ host level (remove /nexus-data/test directory)

  securityContext:
    runAsUser: 1 (daemon)
    fsGroup: 100 (users @/etc/group)

@ OS level:

$ ls -l /nexus-data/
drwxr-xr-x  2 root   root   4096 Mar 25 11:21 test

$ id
uid=1(daemon) gid=1(daemon) groups=1(daemon),100(users)

$touch /ram/f1
touch: cannot touch '/ram/f1': Permission denied



====

6) 
  securityContext:
    runAsUser: 0
    fsGroup: 100


@ host level:
============

$ ls -l /
drwx------   3 ubuntu ubuntu  4096 Mar 25 11:31 nexus-data

$ ls -ltr
drwxr-xr-x  2 root   root   4096 Mar 25 11:40 test


@container:
===========

# id
uid=0(root) gid=0(root) groups=0(root),100(users)

drwxr-xr-x   2 root root 4096 Mar 25 11:40 ram

# ls -l /ram
total 0
-rw-r--r-- 1 root root 0 Mar 25 11:40 f1

=====

7) 

@host (before starting the container):

drwxrwxrwx   3 ubuntu ubuntu  4096 Mar 25 12:06 nexus-data

[ container ]
$ id
uid=1000 gid=0(root) groups=0(root),100(users)

d?????????   ? ?    ?       ?            ? ram


[ @host ]

$ ls -l /nexus-data/
total 8
drwxrwxrwx 14 ubuntu ubuntu 4096 Mar 25 10:23 nexus
drwxr-xr-x  2 root   root   4096 Mar 25 12:15 test

(change GROUP permissions)

$sudo chmod 770 /nexus-data/test


[ @container ]
$ls -l /

drwxrwx---   2 root root 4096 Mar 25 12:15 ram

$ ls -ltr /ram
total 0
-rw-r--r-- 1 1000 root 0 Mar 25 12:27 f1

=====

