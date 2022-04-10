1. What does docker "create" do? Under what circumstances do you use it?

   It creates a writeable container layer over the specified image and prepares it for running the specified command. This is useful as it helps to start the container when required without any delay. This is similar to docker run -d except the container is never started at this point. Use the docker container start (or shorthand: docker start) command to start the container at any point.

   ```
   docker container create -i -t --name mycontainer alpine
   docker container start --attach -i mycontainer
   ```

   The above is equivalent to the below one with "run" command -

   ```
   docker run -it --name mycontainer2 alpine
   ```
   **Example2 (Initializing/Sharing Volumes between cotainers):**

   Container volumes are initialized during the docker create phase (i.e., docker run too). For example, this allows you to create the data volume container, and then use it from another container:

   ```
   docker create -v /data --name data ubuntu
   ```

   Use the "data" volume from different containers:
  
  ```

  ## Create a file named, /data/f1 and list it from another container
  ##########

  >> docker run -i --rm --volumes-from data ubuntu touch /data/f1
  >> docker run -i --rm --volumes-from data ubuntu ls -l /data
    total 0
    -rw-r--r-- 1 root root 0 Apr 10 06:34 f1
 
  ```


   
    ** NEED TO FIND OUT A USE-CASE FOR THIS.**


1. Can you access a volume of another container from a different container?






1. What is Docker "init" or What is advantage of Tini??

   https://github.com/krallin/tini/issues/8

