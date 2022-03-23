https://kubernetes.io/docs/tasks/configure-pod-container/security-context/

A security context defines privilege and access control settings for a Pod or Container. Security context settings include, but are not limited to:

* Discretionary Access Control: Permission to access an object, like a file, is based on user ID (UID) and group ID (GID).

* Security Enhanced Linux (SELinux): Objects are assigned security labels.

* Running as privileged or unprivileged.

* Linux Capabilities: Give a process some privileges, but not all the privileges of the root user.

* AppArmor: Use program profiles to restrict the capabilities of individual programs.

* Seccomp: Filter a process's system calls.

* allowPrivilegeEscalation: Controls whether a process can gain more privileges than its parent process. This bool directly controls whether the no_new_privs flag gets set on the container process. 

** allowPrivilegeEscalation ** is always true when the container:

      * is run as privileged, or
      * has CAP_SYS_ADMIN

* readOnlyRootFilesystem: Mounts the container's root filesystem as read-only.

====================


1) What is the use of security context?

Basically, it determines  privileges/permissions to run a pod or containers with and also the owner of the file systems mounted in the pod etc.

A pod with its default security context will be running its containers  as per the "USER" directive given in those containers’ images. In a  Dockerfile, this is done using the USER directive. If it was omitted, it will run the container as "root" user, by default.

2) Why do you see some numbers instead of usernames and Group names while listing out files or with the output of ID?

It happens when the given values with runAsUser/runAsGroup/fsGroup in a Pod's SecurityContext do not exist with the container's image in its OS user/group.

2) How do you configure a pod to run its processes as a particular user/group?

  Use, runAsUser & runASGroup. runASGroup determines the primary group. if no runAsGroup provided, the primary group will be "root" only.

3) How do you check what is the primary/secondary set?

  Connect to the container and execute "id" command.


3) How filesystems' ownership/permissions will be provided/controlled?

  By providing GroupID to "fsGroup" for the Pod/Container. This does not affect owner/Group of the existing filesystems/files that came with the image of a container and they will remain the same. But, the filesystems getting mounted onto the container only will have the GroupID provided with "fsGroup".

4) How secondary/supplementary groups could be assigned to those processes of a Pod/container?

   Apart from changing group owner of those new filesystems being mounted on to containers, "fsGroup" is used to assign secondary/supplementary groups to the user/owner of the container(s).

5) Give an example of Security context configured at a pod level?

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

6) What will be set as a primary group ID when/if "runAsGroup" is omitted for a securityContext?

If this field is omitted, the primary group ID of the containers will be root(0).

7) What is the difference between setting "fsGroup" along with "runAsUser" & "runAsGroup" and not setting "fsGroup" at all?

If "fsGroup" is set, any NEW files/directories generated on the filesystem(s) mounted with a Pod will have groupID set as the one provided with the "fsGroup" and userID as in "runAsUser". Otherwise, they will have their groupID set as what is provided with the "runAsGroup".


8) List out security context for all the pod's.....

```
kubectl get pods --all-namespaces -o go-template --template='{{range .items}}{{"pod: "}}{{.metadata.name}}
    {{if .spec.securityContext}}
      PodSecurityContext:
        {{"runAsGroup: "}}{{.spec.securityContext.runAsGroup}}                               
        {{"runAsNonRoot: "}}{{.spec.securityContext.runAsNonRoot}}                           
        {{"runAsUser: "}}{{.spec.securityContext.runAsUser}}                                 {{if .spec.securityContext.seLinuxOptions}}
        {{"seLinuxOptions: "}}{{.spec.securityContext.seLinuxOptions}}                       {{end}}
    {{else}}PodSecurity Context is not set
    {{end}}{{range .spec.containers}}
    {{"container name: "}}{{.name}}
    {{"image: "}}{{.image}}{{if .securityContext}}                                      
        {{"allowPrivilegeEscalation: "}}{{.securityContext.allowPrivilegeEscalation}}   {{if .securityContext.capabilities}}
        {{"capabilities: "}}{{.securityContext.capabilities}}                           {{end}}
        {{"privileged: "}}{{.securityContext.privileged}}                               {{if .securityContext.procMount}}
        {{"procMount: "}}{{.securityContext.procMount}}                                 {{end}}
        {{"readOnlyRootFilesystem: "}}{{.securityContext.readOnlyRootFilesystem}}       
        {{"runAsGroup: "}}{{.securityContext.runAsGroup}}                               
        {{"runAsNonRoot: "}}{{.securityContext.runAsNonRoot}}                           
        {{"runAsUser: "}}{{.securityContext.runAsUser}}                                 {{if .securityContext.seLinuxOptions}}
        {{"seLinuxOptions: "}}{{.securityContext.seLinuxOptions}}                       {{end}}{{if .securityContext.windowsOptions}}
        {{"windowsOptions: "}}{{.securityContext.windowsOptions}}                       {{end}}
    {{else}}
        SecurityContext is not set
    {{end}}
{{end}}{{end}}'
```


