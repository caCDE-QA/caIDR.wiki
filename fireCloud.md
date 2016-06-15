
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

gjiang@cshare:~/firecloud/Workshop_Materials$ ls
bin         June15_Workshop_Materials.pdf  MiniMutCallingExercise                               Software-Installation-Instructions.pdf
HelloWorld  linear_chain_wdl               Slides_June15_FireCloudTool_Developers_Workshop.pdf  task_aliasing_wdl
gjiang@cshare:~/firecloud/Workshop_Materials$ java -jar bin/wedltool-0.4.jar validate HelloWorld/helloworld.wdl
Error: Unable to access jarfile bin/wedltool-0.4.jar
gjiang@cshare:~/firecloud/Workshop_Materials$ java -jar bin/wdltool-0.4.jar validate HelloWorld/helloworld.wdl

gjiang@cshare:~/firecloud/Workshop_Materials$ java -jar bin/wdltool-0.4.jar inputs HelloWorld/helloworld.wdl
{
  "helloWorldWorkflow.name_WF": "String"
}
gjiang@cshare:~/firecloud/Workshop_Materials$ java -jar bin/wdltool-0.4.jar inputs HelloWorld/helloworld.wdl > helloworld_input.json
gjiang@cshare:~/firecloud/Workshop_Materials$ vi helloworld_input.json 
gjiang@cshare:~/firecloud/Workshop_Materials$ ls bin
cromwell-0.19.jar  wdltool-0.4.jar

gjiang@cshare:~/firecloud/Workshop_Materials$ sudo java -jar bin/cromwell-0.19.jar run HelloWorld/helloworld.wdl helloworld_input.json
[sudo] password for gjiang: 
[2016-06-15 15:08:26,621] [info] Slf4jLogger started
[2016-06-15 15:08:26,688] [info] RUN sub-command
[2016-06-15 15:08:26,690] [info]   WDL file: HelloWorld/helloworld.wdl
[2016-06-15 15:08:26,691] [info]   Inputs: helloworld_input.json
[2016-06-15 15:08:26,803] [info] SingleWorkflowRunnerActor: launching workflow
[2016-06-15 15:08:29,471] [info] Running with database db.url = jdbc:hsqldb:mem:8ca867c5-b3f5-4d8c-beb6-188861f8b9da;shutdown=false;hsqldb.tx=mvcc
[2016-06-15 15:08:45,370] [info] WorkflowManagerActor submitWorkflow input id = None, effective id = c805e837-bc4e-46a6-aa5e-05aa5698f7eb
[2016-06-15 15:08:45,500] [info] WorkflowManagerActor Found no workflows to restart.
[2016-06-15 15:08:46,828] [warn] Failed to get application default credentials
java.io.IOException: The Application Default Credentials are not available. They are available if running in Google Compute Engine. Otherwise, the environment variable GOOGLE_APPLICATION_CREDENTIALS must be defined pointing to a file defining the credentials. See https://developers.google.com/accounts/docs/application-default-credentials for more information.
	at com.google.api.client.googleapis.auth.oauth2.DefaultCredentialProvider.getDefaultCredential(DefaultCredentialProvider.java:93)
	at com.google.api.client.googleapis.auth.oauth2.GoogleCredential.getApplicationDefault(GoogleCredential.java:213)
	at com.google.api.client.googleapis.auth.oauth2.GoogleCredential.getApplicationDefault(GoogleCredential.java:191)
	at cromwell.util.google.GoogleCredentialFactory.forApplicationDefaultCredentials(GoogleCredentialFactory.scala:125)
	at cromwell.util.google.GoogleCredentialFactory.fromCromwellAuthScheme$lzycompute(GoogleCredentialFactory.scala:64)
	at cromwell.util.google.GoogleCredentialFactory.fromCromwellAuthScheme(GoogleCredentialFactory.scala:61)
	at cromwell.engine.backend.io.filesystem.gcs.StorageFactory$$anonfun$cromwellAuthenticated$1.apply(StorageFactory.scala:20)
	at cromwell.engine.backend.io.filesystem.gcs.StorageFactory$$anonfun$cromwellAuthenticated$1.apply(StorageFactory.scala:20)
	at scala.util.Try$.apply(Try.scala:192)
	at cromwell.engine.backend.io.filesystem.gcs.StorageFactory$.cromwellAuthenticated$lzycompute(StorageFactory.scala:20)
	at cromwell.engine.backend.io.filesystem.gcs.StorageFactory$.cromwellAuthenticated(StorageFactory.scala:18)
	at cromwell.engine.backend.local.LocalBackend$$anonfun$14.apply(LocalBackend.scala:239)
	at cromwell.engine.backend.local.LocalBackend$$anonfun$14.apply(LocalBackend.scala:239)
	at scala.util.Try.orElse(Try.scala:84)
	at cromwell.engine.backend.local.LocalBackend.fileSystems(LocalBackend.scala:239)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor$$anonfun$cromwell$engine$workflow$MaterializeWorkflowDescriptorActor$$buildWorkflowDescriptor$1$1.apply(MaterializeWorkflowDescriptorActor.scala:89)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor$$anonfun$cromwell$engine$workflow$MaterializeWorkflowDescriptorActor$$buildWorkflowDescriptor$1$1.apply(MaterializeWorkflowDescriptorActor.scala:86)
	at scalaz.ValidationFlatMap.flatMap(Validation.scala:433)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor.cromwell$engine$workflow$MaterializeWorkflowDescriptorActor$$buildWorkflowDescriptor$1(MaterializeWorkflowDescriptorActor.scala:86)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor$$anonfun$cromwell$engine$workflow$MaterializeWorkflowDescriptorActor$$buildWorkflowDescriptor$2$$anonfun$apply$8.apply(MaterializeWorkflowDescriptorActor.scala:110)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor$$anonfun$cromwell$engine$workflow$MaterializeWorkflowDescriptorActor$$buildWorkflowDescriptor$2$$anonfun$apply$8.apply(MaterializeWorkflowDescriptorActor.scala:109)
	at scalaz.ValidationFlatMap.flatMap(Validation.scala:433)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor$$anonfun$cromwell$engine$workflow$MaterializeWorkflowDescriptorActor$$buildWorkflowDescriptor$2.apply(MaterializeWorkflowDescriptorActor.scala:109)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor$$anonfun$cromwell$engine$workflow$MaterializeWorkflowDescriptorActor$$buildWorkflowDescriptor$2.apply(MaterializeWorkflowDescriptorActor.scala:103)
	at scalaz.ValidationFlatMap.flatMap(Validation.scala:433)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor.cromwell$engine$workflow$MaterializeWorkflowDescriptorActor$$buildWorkflowDescriptor(MaterializeWorkflowDescriptorActor.scala:103)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor$$anonfun$receive$1.applyOrElse(MaterializeWorkflowDescriptorActor.scala:66)
	at akka.actor.Actor$class.aroundReceive(Actor.scala:467)
	at cromwell.engine.workflow.MaterializeWorkflowDescriptorActor.aroundReceive(MaterializeWorkflowDescriptorActor.scala:59)
	at akka.actor.ActorCell.receiveMessage(ActorCell.scala:516)
	at akka.actor.ActorCell.invoke(ActorCell.scala:487)
	at akka.dispatch.Mailbox.processMailbox(Mailbox.scala:238)
	at akka.dispatch.Mailbox.run(Mailbox.scala:220)
	at akka.dispatch.ForkJoinExecutorConfigurator$AkkaForkJoinTask.exec(AbstractDispatcher.scala:397)
	at scala.concurrent.forkjoin.ForkJoinTask.doExec(ForkJoinTask.java:260)
	at scala.concurrent.forkjoin.ForkJoinPool$WorkQueue.runTask(ForkJoinPool.java:1339)
	at scala.concurrent.forkjoin.ForkJoinPool.runWorker(ForkJoinPool.java:1979)
	at scala.concurrent.forkjoin.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:107)
[2016-06-15 15:08:46,948] [info] Updating WorkflowManager state. New Data: (c805e837-bc4e-46a6-aa5e-05aa5698f7eb,Actor[akka://cromwell-system/user/WorkflowManagerActor/WorkflowActor-c805e837-bc4e-46a6-aa5e-05aa5698f7eb#1760378816])
[2016-06-15 15:08:47,27] [info] WorkflowActor [c805e837]: Start(Some(Actor[akka://cromwell-system/user/SingleWorkflowRunnerActor#-881910110])) message received
[2016-06-15 15:08:47,664] [info] WorkflowActor [c805e837]: ExecutionStoreCreated(Start(Some(Actor[akka://cromwell-system/user/SingleWorkflowRunnerActor#-881910110]))) message received
[2016-06-15 15:08:47,665] [info] SingleWorkflowRunnerActor: workflow ID c805e837-bc4e-46a6-aa5e-05aa5698f7eb
[2016-06-15 15:08:48,124] [info] WorkflowActor [c805e837]: Beginning transition from Submitted to Running.
[2016-06-15 15:08:48,128] [info] WorkflowActor [c805e837]: transitioning from Submitted to Running.
[2016-06-15 15:08:48,142] [info] WorkflowActor [c805e837]: starting calls: helloWorldWorkflow.helloWorldTask
[2016-06-15 15:08:48,152] [info] WorkflowActor [c805e837]: persisting status of helloWorldTask to Starting.
[2016-06-15 15:08:48,267] [warn] Found unsupported keys for backend 'LOCAL': bootDiskSizeGb, cpu, disks, memory, preemptible, zones
[2016-06-15 15:08:48,505] [info] WorkflowActor [c805e837]: inputs for call 'helloWorldTask':
  name_T -> WdlString(Workshop)
[2016-06-15 15:08:48,522] [info] WorkflowActor [c805e837]: created call actor for helloWorldTask.
[2016-06-15 15:08:48,621] [info] WorkflowActor [c805e837]: persisting status of helloWorldTask to Running.
[2016-06-15 15:08:48,657] [warn] Found unsupported keys for backend 'LOCAL': bootDiskSizeGb, cpu, disks, memory, preemptible, zones
[2016-06-15 15:08:48,722] [info] LocalBackend [c805e837:helloWorldTask]: # Note: 
#    (1) must provide full pathname because working directory is not the root of the file system
#    (2) python and hello_world.py are bundled into the docker image cbirger/hello-world:5.0
python /hello_world/hello_world.py Workshop
[2016-06-15 15:08:48,889] [info] LocalBackend [c805e837:helloWorldTask]: command: "/bin/bash" "-c" "cat cromwell-executions/helloWorldWorkflow/c805e837-bc4e-46a6-aa5e-05aa5698f7eb/call-helloWorldTask/script | docker run --rm -v /home/gjiang/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow/c805e837-bc4e-46a6-aa5e-05aa5698f7eb/call-helloWorldTask:/root/helloWorldWorkflow/c805e837-bc4e-46a6-aa5e-05aa5698f7eb/call-helloWorldTask -i cbirger/hello-world:5.0 /bin/bash <&0"
[2016-06-15 15:08:49,641] [info] LocalBackend [c805e837:helloWorldTask]: Return code: 0
[2016-06-15 15:08:49,844] [info] WorkflowActor [c805e837]: persisting status of helloWorldTask to Done.
[2016-06-15 15:08:49,992] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_call_logs to Starting.
[2016-06-15 15:08:50,06] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_workflow_log to Starting.
[2016-06-15 15:08:50,25] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_workflow_outputs to Starting.
[2016-06-15 15:08:50,168] [info] WorkflowActor [c805e837]: no inputs for call 'helloWorldWorkflow.$final_call$copy_call_logs'
[2016-06-15 15:08:50,180] [info] WorkflowActor [c805e837]: no inputs for call 'helloWorldWorkflow.$final_call$copy_workflow_log'
[2016-06-15 15:08:50,197] [info] WorkflowActor [c805e837]: no inputs for call 'helloWorldWorkflow.$final_call$copy_workflow_outputs'
[2016-06-15 15:08:51,928] [info] WorkflowActor [c805e837]: created call actor for helloWorldWorkflow.$final_call$copy_call_logs.
[2016-06-15 15:08:51,955] [info] WorkflowActor [c805e837]: created call actor for helloWorldWorkflow.$final_call$copy_workflow_outputs.
[2016-06-15 15:08:51,984] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_call_logs to Running.
[2016-06-15 15:08:51,985] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_workflow_outputs to Running.
[2016-06-15 15:08:51,996] [info] WorkflowActor [c805e837]: created call actor for helloWorldWorkflow.$final_call$copy_workflow_log.
[2016-06-15 15:08:52,25] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_workflow_log to Running.
[2016-06-15 15:08:52,111] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_workflow_outputs to Done.
[2016-06-15 15:08:52,119] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_call_logs to Done.
[2016-06-15 15:08:52,201] [info] WorkflowActor [c805e837]: persisting status of helloWorldWorkflow.$final_call$copy_workflow_log to Done.
[2016-06-15 15:08:52,302] [info] WorkflowActor [c805e837]: Beginning transition from Running to Succeeded.
[2016-06-15 15:08:52,370] [info] WorkflowActor [c805e837]: transitioning from Running to Succeeded.
{
  "helloWorldWorkflow.helloWorldTask.Hello_World_OutputFile": "/home/gjiang/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow/c805e837-bc4e-46a6-aa5e-05aa5698f7eb/call-helloWorldTask/hello_world_output.txt"
}
[2016-06-15 15:08:52,463] [info] SingleWorkflowRunnerActor workflow finished with status 'Succeeded'.
gjiang@cshare:~/firecloud/Workshop_Materials$ ls
bin                     HelloWorld                     linear_chain_wdl                                     Software-Installation-Instructions.pdf
cromwell-executions     helloworld_input.json          MiniMutCallingExercise                               task_aliasing_wdl
cromwell-workflow-logs  June15_Workshop_Materials.pdf  Slides_June15_FireCloudTool_Developers_Workshop.pdf
gjiang@cshare:~/firecloud/Workshop_Materials$ cd cromwell-workflow-logs
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-workflow-logs$ ls
workflow.c805e837-bc4e-46a6-aa5e-05aa5698f7eb.log
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-workflow-logs$ cd ..
gjiang@cshare:~/firecloud/Workshop_Materials$ cd cromwell-executions/
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions$ ls
helloWorldWorkflow
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions$ cd helloWorldWorkflow/
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow$ ls
4ec71555-6dd3-4193-97ad-5e7d0ffaa63b  c805e837-bc4e-46a6-aa5e-05aa5698f7eb
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow$ cd ..
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions$ 

gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions$ ls
helloWorldWorkflow
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions$ cd helloWorldWorkflow/
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow$ ls
4ec71555-6dd3-4193-97ad-5e7d0ffaa63b  c805e837-bc4e-46a6-aa5e-05aa5698f7eb
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow$ cd 4ec71555-6dd3-4193-97ad-5e7d0ffaa63b/
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow/4ec71555-6dd3-4193-97ad-5e7d0ffaa63b$ ls
call-helloWorldTask
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow/4ec71555-6dd3-4193-97ad-5e7d0ffaa63b$ cd call-helloWorldTask/
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow/4ec71555-6dd3-4193-97ad-5e7d0ffaa63b/call-helloWorldTask$ ls
hello_world_output.txt  rc  script  stderr  stdout
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow/4ec71555-6dd3-4193-97ad-5e7d0ffaa63b/call-helloWorldTask$ cat hello_world_output.txt 
Hello Workshop!
gjiang@cshare:~/firecloud/Workshop_Materials/cromwell-executions/helloWorldWorkflow/4ec71555-6dd3-4193-97ad-5e7d0ffaa63b/call-helloWorldTask$ 


Saved Application Default Credentials.

You are now logged in as [jiang.guoqian@gmail.com].
Your current project is [None].  You can change this setting by running:
  $ gcloud config set project PROJECT_ID
root@dfdf737cfad8:/working# ls
HelloWorld		       Slides_June15_FireCloudTool_Developers_Workshop.pdf  cromwell-executions     linear_chain_wdl
June15_Workshop_Materials.pdf  Software-Installation-Instructions.pdf		    cromwell-workflow-logs  task_aliasing_wdl
MiniMutCallingExercise	       bin						    helloworld_input.json
root@dfdf737cfad8:/working# cd ..
root@dfdf737cfad8:/# cd .config
root@dfdf737cfad8:/.config# ls
configstore  gcloud
root@dfdf737cfad8:/.config# cd gcloud
root@dfdf737cfad8:/.config/gcloud# ls
active_config  application_default_credentials.json  configurations  credentials  gce  legacy_credentials  logs
root@dfdf737cfad8:/.config/gcloud# pwd
/.config/gcloud
root@dfdf737cfad8:/.config/gcloud# cd
root@dfdf737cfad8:/# cd working
root@dfdf737cfad8:/working# ls
HelloWorld		       Slides_June15_FireCloudTool_Developers_Workshop.pdf  cromwell-executions     linear_chain_wdl
June15_Workshop_Materials.pdf  Software-Installation-Instructions.pdf		    cromwell-workflow-logs  task_aliasing_wdl
MiniMutCallingExercise	       bin						    helloworld_input.json
root@dfdf737cfad8:/working# cd 
root@dfdf737cfad8:/# ls
bin  boot  dev	etc  firecloud-cli  home  lib  lib64  media  mnt  opt  proc  root  run	sbin  srv  sys	tmp  usr  var  working
root@dfdf737cfad8:/# cd working
root@dfdf737cfad8:/working# ls
HelloWorld		       Slides_June15_FireCloudTool_Developers_Workshop.pdf  cromwell-executions     linear_chain_wdl
June15_Workshop_Materials.pdf  Software-Installation-Instructions.pdf		    cromwell-workflow-logs  task_aliasing_wdl
MiniMutCallingExercise	       bin						    helloworld_input.json
root@dfdf737cfad8:/working# cd HelloWorld/
root@dfdf737cfad8:/working/HelloWorld# ls

root@dfdf737cfad8:/working/HelloWorld# firecloud -m push -s GJiang  -n helloworld -t Workflow -y "Hello World for Tool Demo" helloworld.wdl
Succesfully pushed. Reponse:
{
  "name": "helloworld",
  "createDate": "2016-06-15T15:27:44Z",
  "payload": "workflow helloWorldWorkflow {\n\tString name_WF\n\tcall helloWorldTask\n\t{\n\t\tinput: name_T=name_WF\n\t}\n}\n\ntask helloWorldTask {\n\tString name_T\n\ncommand <<<\n# Note: \n#    (1) must provide full pathname because working directory is not the root of the file system\n#    (2) python and hello_world.py are bundled into the docker image cbirger/hello-world:5.0\npython /hello_world/hello_world.py ${name_T}\n>>>\n\noutput {\n\tFile Hello_World_OutputFile = \"hello_world_output.txt\"\n}\n\nruntime {\n\tdocker: \"cbirger/hello-world:5.0\"\n}\n\n}",
  "url": "http://agora.dsde-prod.broadinstitute.org/api/v1/methods/GJiang/helloworld/1",
  "documentation": "",
  "synopsis": "Hello World for Tool Demo",
  "entityType": "Workflow",
  "snapshotId": 1,
  "namespace": "GJiang"
}
root@dfdf737cfad8:/working/HelloWorld# 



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

Enter verification code:
WARNING: Creating and activating new configuration [default].
Saved Application Default Credentials.

You are now logged in as [jiang.guoqian@gmail.com].
Your current project is [None].  You can change this setting by running:
  $ gcloud config set project PROJECT_ID


Updates are available for some Cloud SDK components.  To install them,
please run:
  $ gcloud components update


```