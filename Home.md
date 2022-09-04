Welcome to the Case4 wiki!


***

***
# Step 1: Build project and run in the browser

![Hello_Time_Webpage](https://github.com/jims6602/ImageForWiki/blob/main/DockerExamples/Case4/Hello_Time_Webpage.png)  

## Setup 2: Build images using the Dockerfile

**Sytax:** 
```
docker build -t <image-name> <location of dockerfile>
```
**Example:**

```
$ cd /Case4

$ docker build -t my-spring-mvc  .

Sending build context to Docker daemon    272MB
Step 1/3 : FROM tomcat:8.5
8.5: Pulling from library/tomcat
bc9ab73e5b14: Pull complete
193a6306c92a: Pull complete
e5c3f8c317dc: Pull complete
d21441932c53: Pull complete
fa76b0d25092: Pull complete
346fd8610875: Pull complete
3ca5d6af9022: Pull complete
c06cfa2cea32: Pull complete
205950a5a114: Pull complete
6332a55c669e: Pull complete
b5efe96df0e8: Pull complete
b4e0e542b56a: Pull complete
Digest: sha256:1fcb78083a88bc300d9fcb2ecfe4bcf1d20337db9196634c6c7a823bfc4da4ee
Status: Downloaded newer image for tomcat:8.5
 ---> ca9e2fccef98
Step 2/3 : LABEL "Maintainer"="Smith"
 ---> Running in 80ff486e6376
Removing intermediate container 80ff486e6376
 ---> 5b7ec6b7a201
Step 3/3 : COPY jim-1.0.0-BUILD-SNAPSHOT.war /usr/local/tomcat/webapps/jim-1.0.0-BUILD-SNAPSHOT.war
 ---> 945e009bd657
Successfully built 945e009bd657
Successfully tagged my-spring-mvc:latest

```   

## Step 3: List all the images
**Syntax:**   

```
docker images
```
**Example**  

```
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my-spring-mvc       latest              945e009bd657        55 seconds ago      467MB
tomcat              8.5                 ca9e2fccef98        5 days ago          463MB
```    

# Step 3: Running a container from the image
**Syntax:** 

```
docker run -itd --name <container-name> -p <host-port>:<port in container> image-name:tag

```
note in the above syntax:
*  -d : represents (detached mode), note that if you dont run this in detached mode, the life of the container will be the life of the terminal in which you are executing it.
*  -p : represents the host-port to container-port mapping, if you substitute it with -P you will get a random port allocated by docker
*  --name : represents the name of the container 


```
$ docker run -itd --name spring-mvc-container-1 -p 5555:8080 my-spring-mvc:latest
4f2de1c813e67c09c8711630a668919dfc170a1099dcf2efe71ab8200cfd04a4
```   

# Step 4: Open chrome and hit the webpage host in Docker container  

![Hitting Webpage](https://github.com/jims6602/ImageForWiki/blob/main/DockerExamples/Case4/Docker_hitting_webpage.png)    

# Step 5 : Remove all images and containers   

```
$ docker stop $(docker ps -a -q)

4f2de1c813e6
9c2a3b26a761
$ docker rm $(docker ps -a -q)

4f2de1c813e6
9c2a3b26a761
$ docker rmi $(docker images -q)

Untagged: my-spring-mvc:latest
Deleted: sha256:945e009bd657a69f3e0cdf97b09906144612398e1b2f3746dd2e174d305a3b23
Deleted: sha256:1ffb30f45e8ad1f0649f1d5937db2f04a839221947ee6d1d5fdf3c44b949fee0
Deleted: sha256:5b7ec6b7a2010e209f0ba59e0406c449cdb93414f011fa4937ca23d042110909
Untagged: tomcat:8.5
Untagged: tomcat@sha256:1fcb78083a88bc300d9fcb2ecfe4bcf1d20337db9196634c6c7a823bfc4da4ee
Deleted: sha256:ca9e2fccef98191f864f50ee803929ccfb72cec0f371b1d369d6a611e03ca122
Deleted: sha256:fbadc1eef16101fe2b1df1e1bd56db461beb2689725316ec9300e4a556a84f33
Deleted: sha256:0e5ef0d85099f107bbf8095f05502e6ce65986c1dc3ab05ad6da6f52925efefd
Deleted: sha256:6671d7a680f64c6ef8371ae6fdba7010486c7ce0e03486fdbf33631d642b68da
Deleted: sha256:15058148a37289bb4e0c10df4b2377c6da11f0d64d825a76add46cb7a211c46c
Deleted: sha256:14175690cfca6d76125c99090dcb59ca17135d506ef685951501b60d9fc99dfa
Deleted: sha256:3cead687579a47a06667a905db9bce64f996bb33a6229c4778f53010cfe85c92
Deleted: sha256:571fd6b7ec645eb401c3fe5178ba9a17730d9f659ca5dee33d474474681d279c
Deleted: sha256:9f3aa64a1fb51c4da81a114f3e979ab8462953fa9feaf9ded823d0935ea0e18f
Deleted: sha256:72d6e9063d5cf92d1e62da56542940b0010151929162c2c6f9ff62d2672f09d8
Deleted: sha256:fe28f3a8743dac2bbceea0d53a96cfce1512e7c9c862b1894cb8c55aa88ca528
Deleted: sha256:dd05337f7cfad305b293d633bd30b40b012a89d86b191decf0f5c1ee3bbf97ce
Deleted: sha256:f715ed19c28b66943ac8bc12dbfb828e8394de2530bbaf1ecce906e748e4fdff

```    