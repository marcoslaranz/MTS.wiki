# Welcome to the MTS wiki!

<!-- ### MTS Trainings 
> [Would you like some assistance to embark on your journey?](https://github.com/marcoslaranz/MTS/blob/main/trainings.md)

> #### [Check list](https://github.com/marcoslaranz/MTS/blob/main/checklist.pdf) -->


<h3>🚀 <span style="color:red">New</span> </h3>


* Automation, creating an AI Agent to generate 'route.cfg'
You can describe the route you want in chat, and the <span style="color:red">AI Agent</span> will create it for you. This will also create the test plan, which will be executed automatically.
Your repo will be updated, and MTS will be deployed and restarted. Then the transactions will be submitted and the results collected. As a result, a set of reports will be generated, including a summary of your request.
* This is a work in progress. I am testing the latest changes, so it isn't as complicated as it sounds. I will publish a link to the code very soon.

![image](https://github.com/marcoslaranz/MTS/blob/main/Adjust%20the%20diagramt.png)

## Some helpful documents:

[Read me first](https://github.com/marcoslaranz/MTS/blob/main/README.md)

[Running RGW as a container](https://github.com/marcoslaranz/MTS/blob/main/Running_RGW_as_a_container.md)

[Running MQ as a container](https://github.com/marcoslaranz/MTS/blob/main/Running_MQ_as_a_container.md)

[Debugging MTS Java on Linux](https://github.com/marcoslaranz/MTS/blob/main/debug_mts.md)

[Using route](https://github.com/marcoslaranz/MTS/blob/main/Route_cfg_How_to_read.md)

[Installing MTS in a VirtualBox](https://github.com/marcoslaranz/MTS/blob/main/Installing_MTS_in_a_VirtualBox_VM.md)



## Some helpful scripts:

### Script: getTrace.sh

Have you ever wondered if there is an easy way to track the routing of your messages in MTS? Whether the message originates from SWIFT, UPF (XML SOA), fmt, or the FTR record, having a single location to view the transaction number, the name of the process, and the routing details would be beneficial.
This can be achieved using the gettrace script, which combines shell scripts with two simple Java codes.

Please have a look at the document gettrace.pdf for more information. Here is an example of the output:

![image](https://github.com/user-attachments/assets/7c365a56-8266-4a45-8f05-dae30e969715)

### Scripts and Java
* getTrace.sh
* libShare.sh
* test_header.sh
* getTrace.java
* header.java
* test_header.java

### Compile: 
    These are very old and simple Java codes. To compile those, you need to follow the appropriate steps:
    Example:

  ` $ cd where_your_code_are`

   `$ javac -cp . getTrace.java`

 
  

