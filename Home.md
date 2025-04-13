# Welcome to the MTS wiki!


![image](https://github.com/user-attachments/assets/a5334c35-848a-4f51-bd1b-e6c77c7a46d4)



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

 
  

