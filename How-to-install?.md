1. Download the release of the project from the online repository for the project. You will be able to see JAR files named MAS#1.jar and MAS#2.jar inside MAS 0.1.0 folder.

2. Make sure that you have java installed (JDK 8 or above) on your computer. To check that, open command prompt and type java as command. If command prompt shows error: ‘command not recognized’, install latest version of JDK.

3. The starter file of program is created (and should be created in future) such that MAS#n.jar will start customer#n, LSA#n, LMA#n, machine#n. There must be single instance of Global Scheduling Agent in overall system.

4. MAS can be run either by double clicking the jar file or via command line by typing the command java –jar fileName.jar. We recommend using command prompt as MAS is in development stage and command prompt gives visibility of error messages.

   [How to Run jar from CMD](http://stackoverflow.com/questions/5774970/run-jar-file-in-command-prompt)


5. Now you need to choose what all agents need to be run on the system. If you select all agents, all agents (2 instances of each agent except GSA) shall start. Similarly for Global scheduling agent, agents will start. For remaining cases, it will ask for an IP address and a port number. This IP and port correspond to the system where Global scheduling agent is running.
 
![JADE GUI on Global Scheduling Agent](http://s12.postimg.org/c265o3cz1/image.png)



6. As shown in screenshot, GSA is running on IP address 10.251.217.120 port number 1099. When you start any agent except GSA, IP configuration opens. Fill in IP address of GSA there (see screenshot).
 
![IP address input](http://s12.postimg.org/i0fdkl6jx/image.png)

All connected agents are listed below the ‘Main-Container’ tree as shown in screenshot.

**CAUTION :**

a.	If you enter wrong IP address or port number while starting any agent, whole MAS needs to be restarted. Pay attention to white spaces.

b.	You can send first order from customer only when all agents are connected. Adding/removing agents after sending first job will cause failure.