Make sure that you have latest JDK version (8 or above) and follow following steps:
1.Download the release of the project from the online repository for the project. You will be able to see JAR files named MAS#1.jar and MAS#2.jar inside MAS 0.1.0 folder.
2.Make sure that you have java installed on your computer. To check that, open command prompt and type java as command. If command prompt shows error: ‘command not recognized’, install latest version of JDK.
3.The starter file of program is created (and should be created in future) such that MAS#n.jar will start customer#n, LSA#n, LMA#n, machine#n. There must be single instance of Global Scheduling Agent in overall system.
4.MAS can be run either by double clicking the jar file or via command line by typing the command java –jar fileName.jar. We recommend using command prompt as MAS is in development stage and command prompt gives visibility of error messages.
 
Running MAS.jar via command line
5.	Now you need to choose what all agents need to be run on the system. If you select all agents, all agents (2 instances of each agent except GSA) shall start. Similarly for Global scheduling agent, agents will start. For remaining cases, it will ask for an IP address and a port number. This IP and port correspond to the system where Global scheduling agent is running.
 
	Figure 38 : JADE GUI opened on GSA
	As shown in Figure 38, GSA is running on IP address 10.251.217.120 port number 1099. When you start any agent except GSA, IP configuration opens. Fill in IP address of GSA there (Figure 39).
 
Figure 39 : IP address input window 
All connected agents are listed below the ‘Main-Container’ tree as shown in Figure 38.

CAUTION: 
a.	If you enter wrong IP address or port number while starting any agent, whole MAS needs to be restarted. Pay attention to whitespaces.s
b.	You can send first order from customer only when all agents are connected. Adding/removing agents after sending first job will cause failure.
