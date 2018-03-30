1.	Find out which version of Java Rhapsody supports and the corresponding eclipse then download them

Website to check Java version Rhapsody supports (under Supported Software label):
https://www.ibm.com/software/reports/compatibility/clarity-reports/report/html/softwareReqsForProduct?deliverableId=BDAC1BF0926A11E5B5C4086A1F9700C5&osPlatforms=Windows

Eclipse:
https://wiki.eclipse.org/Eclipse/Installation
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/28.png)
 
2.	Install Eclipse (unzip the eclipse file)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/29.png)

3.	Start Eclipse (double click the eclipse.exe, choose a workspace during start)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/30.png)

4.	Install Rhapsody plugin (click Help -> Install New Software…)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/31.png)

5.	(click Add and local)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/32.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/33.png)

6.	(choose Eclipse folder under Rhapsody installation and click OK twice)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/34.png)

7.	(select the plugins to install then click next)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/350.png)

8.	(view the installation details and click next)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/36.png)

9.	(select to accept the license and click Finish)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/37.png)

10.	(restart the eclipse)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/38.png)

11.	Install CVS integration plugin (click Help -> Eclipse Marketplace…)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/39.png)

12.	(search CVS and there are few plugins shown up then find CVS Integration then click Install)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/40.png)

13.	(confirm the feature which will be installed and click confirm)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/41.png)

14.	(select to accept the license then click Finish)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/42.png)

15.	(restart Eclipse)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/43.png)

16.	Install CVS
Installation reference:
http://www.avajava.com/tutorials/lessons/what-is-cvsnt-and-how-do-i-install-it.html?page=1

17.	Setup a CVS repository (click Start menu and find CVS folder then click )
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/44.png)

18.	(click Repository configuration then click Add to add new repository)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/45.png)

19.	(click … button to select a location or type in a location then click OK)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/46.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/47.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/48.png)

20.	Start a terminal (click Start menu and type in cmd then click the cmd.exe program)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/49.png)

21.	Go to CVS installation folder (in the terminal use windows command to go to CVS installation folder)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/50.png)

22.	Setup a user for CVS (type in command cvs -d “repository” passwd -a “user name” then type in password twice)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/51.png)

23.	In eclipse, create a Rhapsody project (click File -> Project … -> Rhapsody -> Rhapsody project click next then set a project and click finish)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/52.png)

24.	Create a model
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/53.png)

25.	Open view window to choose (click Window -> Show View -> Other…)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/54.png)

26.	Open unit view for Rhapsody model (expand Rhapsody folder and select Unit View then click OK)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/55.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/56.png)

27.	Start to upload to CVS (in Unit View right click the Rhapsody project and select Team -> Share Project …)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/57.png)

28.	Select type (select CVS then click next)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/58.png)

29.	Setup the CVS configuration (type in server name, repository path, user name and password, connection type should be pserver then click next)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/59.png)

30.	Type in a module name or use project name as module name (click next)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/60.png)

31.	Finish the process (de-select Launch the commit wizard then click finish)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/61.png)

32.	The project has been uploaded to CVS
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/62.png)
