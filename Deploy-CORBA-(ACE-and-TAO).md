1.	Before starting to deploy CORBA, Visual Studio should be installed. This demonstration is using Visual Studio 2010.

2.	Find out which version of Java Rhapsody supports and the corresponding eclipse then download them
Website to check CORBA (ACE and TAO) version Rhapsody supports (under Supported Software label):

https://www.ibm.com/software/reports/compatibility/clarity-reports/report/html/softwareReqsForProduct?deliverableId=BDAC1BF0926A11E5B5C4086A1F9700C5&osPlatforms=Windows

3.	Download CORBA (ACE and TAO). This demonstration is using ACE 6.1.2 and TAO 2.1.2
Latest version:
http://download.dre.vanderbilt.edu/
Older version:
http://download.dre.vanderbilt.edu/previous_versions/

4.	Unzip the file (ACE+TAO+CIAO-6.1.2.zip) into a folder , such as (C:\ACE_wrappers)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/114.png)

5.	Create a file (config.h) in C:\ACE_wrappers\ace
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/63.png)

6.	Open the file and type in configurations
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/64.png)

Explanation:

`a. #define ACE_HAS_WINNT4 1`

If the operation system is windows XP set to 0 and if the operation system is windows 7 or above set to 1.

`b. #define ACE_HAS_STANDARD_CPP_LIBRARY 1`

Using standard Visual Studio C++ library

`c. #define ACE_HAS_MFC 1`

Using MFC library

`d. #define ACE_USES_STATIC_MFC 1`

Using static MFC library

`e. #define ACE_NO_INLINE`

Prohibit inline function

`f. #include "ace/config-win32.h"`

Determine ACE is compiled on Win32 platform

Reference:
https://blog.csdn.net/shuiyuan2004/article/details/1621186

7. Open environment settings (click Start -> Control Panel -> System and Security -> System -> Advanced system settings -> Advanced -> Environment Variables)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/65.png)

8.	Create a new variable, name: ACE_ROOT , value: C:\ACE_wrappers
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/66.png)

9.	Create a new variable, name: TAO_ROOT , value: C:\ACE_wrappers\TAO
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/67.png)

10.	Add ACE and TAO path to PATH variable (select Path variable and click Edit, then add C:\Program Files\Microsoft Visual Studio 10.0\VC\bin;C:\ACE_wrappers\bin;C:\ACE_wrappers\lib;C:\ACE_wrappers\TAO\bin; then restart the computer)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/68.png)

11.	Start Visual Studio and open the ACT+TAO solution (start Visual Studio and find the solution under C:\ACE_wrappers\TAO, please note the suffix that vc9 is used for Visual Studio 2008 and vc10 is for Visual Studio 2010.)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/69.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/70.png)

12.	Select which version of solution will be compiled (debug or release, choose it from tool bar)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/71.png)

Note: The Rhapsody example for CORBA is using debug version by default. If right now build release version, the configuration of Rhapsody example should be changed.

13.	Select all projects and right click anyone then click Properties
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/72.png)

14.	Find Use of MFC under Configuration Properties -> General, change it to Use MFC in a Shared DLL
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/73.png)

15.	Click VC++ Directories
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/74.png)

16.	Add path to Executable Directories (click value of Executable Directories then click Edit, and type in or select C:\ACE_wrappers\bin then click OK)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/75.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/76.png)

Reference:
http://www.theaceorb.com/11a/releasenotes/bldgapps.html

17.	Add path to Include Directories (click value of Include Directories then click Edit, and type in or select 
C:\ACE_wrappers
C:\ACE_wrappers\TAO
C:\ACE_wrappers\TAO\tao
C:\ACE_wrappers\TAO\orbsvcs
C:\ACE_wrappers\TAO\orbsvcs\orbsvcs
then click OK)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/77.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/78.png)

Reference:
http://www.theaceorb.com/11a/releasenotes/bldgapps.html

18.	Add path to Library Directories (click value of Library Directories then click Edit, and type in or select 
C:\ACE_wrappers\ace
C:\ACE_wrappers\TAO\tao
C:\ACE_wrappers\TAO\orbsvcs\orbsvcs
then click OK)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/79.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/80.png)

Reference:
http://www.theaceorb.com/11a/releasenotes/bldgapps.html

19.	Start to build the solution (click Build -> Build Solution)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/81.png)

20.	After a very long time of compiling and building, get the result
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/82.png)

Reference:

ACE installation:

http://www.dre.vanderbilt.edu/~schmidt/DOC_ROOT/ACE/ACE-INSTALL.html#msvc

or

ACE-INSTALL.html under ACE installation folder

TAO installation:

http://www.dre.vanderbilt.edu/~schmidt/DOC_ROOT/TAO/TAO-INSTALL.html

or

TAO-INSTALL.html under TAO installation folder