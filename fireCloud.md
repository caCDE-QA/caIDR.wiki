
#### Installation Notes

```xml

gjiang@cshare:~/firecloud/Workshop_Materials$ docker pull cbirger/hello-world:5.0
5.0: Pulling from cbirger/hello-world
a2295636c7aa: Pull complete 
3035387b9e83: Pull complete 
c394bf6e2527: Pull complete 
bbdb7053f3db: Pull complete 
29794a1c054d: Pull complete 
8647fc76cd62: Pull complete 
cef9688ea5fc: Pull complete 
d2e213519e75: Pull complete 
815005369d68: Pull complete 
d09a9159cbc6: Pull complete 
3fa53928c73f: Pull complete 
9393d0d45606: Pull complete 
5cb94af2f908: Pull complete 
9c223ada3869: Pull complete 
384b4740f142: Pull complete 
a56ebf481f4f: Pull complete 
7eaf2720a601: Pull complete 
Digest: sha256:00169316fc4f977c5a8c8555e7981723971b205e98b810a59753086152d262f1
Status: Downloaded newer image for cbirger/hello-world:5.0

gjiang@cshare:~/firecloud/Workshop_Materials$ docker images
REPOSITORY                     TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
cbirger/hello-world            5.0                 7eaf2720a601        6 days ago          875.2 MB
broadinstitute/firecloud-cli   latest              98206b4c8538        9 weeks ago         448 MB
hello-world                    latest              975b84d108f1        8 months ago        960 B
d2rqmapper/d2rq-mapper         latest              e64b626fa833        10 months ago       1.329 GB
gjiang@cshare:~/firecloud/Workshop_Materials$ docker run cbirger/hello-world:5.0 python hello_world/hello_world.py "workshop"
Hello workshop!
gjiang@cshare:~/firecloud/Workshop_Materials$ 

gjiang@cshare:~/firecloud/Workshop_Materials/HelloWorld$ ls
helloworld_inputs.json  hello_world.py  helloworld.wdl  participant_set_membership.tsv  participant.tsv
gjiang@cshare:~/firecloud/Workshop_Materials/HelloWorld$ cat helloworld.wdl

workflow helloWorldWorkflow {
	String name_WF
	call helloWorldTask
	{
		input: name_T=name_WF
	}
}

task helloWorldTask {
	String name_T

command <<<
# Note: 
#    (1) must provide full pathname because working directory is not the root of the file system
#    (2) python and hello_world.py are bundled into the docker image cbirger/hello-world:5.0
python /hello_world/hello_world.py ${name_T}
>>>

output {
	File Hello_World_OutputFile = "hello_world_output.txt"
}

runtime {
	docker: "cbirger/hello-world:5.0"
}

}
gjiang@cshare:~/firecloud/Workshop_Materials/HelloWorld$ 


```



#### self notes



```xml

gjiang@cshare:~$ docker run --rm -it -v "$HOME"/.config:/.config broadinstitute/firecloud-cli gcloud auth login
Unable to find image 'broadinstitute/firecloud-cli:latest' locally
latest: Pulling from broadinstitute/firecloud-cli
f7eef3e8d2a5: Pull complete 
f504bc93666d: Pull complete 
9e58b20b58ab: Pull complete 
97b492236f76: Pull complete 
1e4ce1496f97: Pull complete 
b3260a41280d: Pull complete 
a4e1f7d8ab53: Pull complete 
35100966404c: Pull complete 
cd524f73fb69: Pull complete 
8e79a0b09270: Pull complete 
28da14b495d6: Pull complete 
9f1f520b2c1e: Pull complete 
0c3c30778448: Pull complete 
15703bd58bba: Pull complete 
9cdfc2bdd61c: Pull complete 
269bac263f42: Pull complete 
f3f9ead5e108: Pull complete 
1d12e65d7605: Pull complete 
3bcc6b3deb75: Pull complete 
98206b4c8538: Pull complete 
Digest: sha256:40edefe39ed77deda0ba76fbcca4b483ab58987794fc2362f30d257f02f8eea9
Status: Downloaded newer image for broadinstitute/firecloud-cli:latest
Go to the following link in your browser:

    https://accounts.google.com/o/oauth2/auth?redirect_uri=urn%3Aietf%3Awg%3Aoauth%3A2.0%3Aoob&prompt=select_account&response_type=code&client_id=32555940559.apps.googleusercontent.com&scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.email+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcloud-platform+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fappengine.admin+https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fcompute&access_type=offline


Enter verification code: 4/g6OpoUhXZekcQiPPBHpFNRKFFLcSReA-crKLxxGrmVA
WARNING: Creating and activating new configuration [default].
Saved Application Default Credentials.

You are now logged in as [jiang.guoqian@gmail.com].
Your current project is [None].  You can change this setting by running:
  $ gcloud config set project PROJECT_ID


Updates are available for some Cloud SDK components.  To install them,
please run:
  $ gcloud components update


```