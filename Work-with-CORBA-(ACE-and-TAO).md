1. Before running the Rhapsody example for CORBA, CORBA (ACE and TAO) should be deployed successfully without any errors and warnings.

2. Start Rhapsody for C++ software
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/83.png)

3. Open the CORBA example (in Rhapsody installation folder and find Sdm_Observers example, such as C:\ProgramData\IBM\Rational\Rhapsody\8.2.1\Samples\CppSamples\CORBA\Sdm_Observers)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/84.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/85.png)

4. If CORBA is using Release version, change the Build set for all three components in Rhapsody, (expand Component package and all three configurations and right click DefaultConfig then select Feature…), otherwise go to step 10
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/115.png)

5. Change Build set from Debug to Release then click OK
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/116.png)

6. Change the other two components
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/117.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/118.png)
 
7. Right click the project root and select Feature…
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/119.png)

8. Click Properties and change View from Common to All
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/120.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/121.png)

9. Find CORBA -> TAO -> CORBALibs and change the libraries to release version (remove all “d”s at the end of library name)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/122.png)

**Note:** Release version is not tested. It should work theoretically.

10. Expand Component package then compile the first component – alarmObserver (click Code -> Generate -> DefaultConfig)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/86.png)

11. Click OK if Rhapsody remind to create new folder and get the result
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/87.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/88.png)

12. Build it (click Code -> Build -> Build alarmObserver.exe and get result)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/89.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/90.png)

13. Set the second component - policeObserver to active (right click policeObserver then select Set as Active Component)

![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/91.png)

14. Compile the second component (click Code -> Generate -> DefaultConfig)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/92.png)

15. Click OK if Rhapsody remind to create new folder and get the result
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/93.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/94.png)

16. Build it (click Code -> Build -> Build policeObserver.exe and get result)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/95.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/96.png)

17. Set the third component - SDM to active (right click SDM then select Set as Active Component)

![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/97.png)

18. Compile the third component (click Code -> Generate -> DefaultConfig)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/98.png)

19. Click OK if Rhapsody remind to create new folder and get the result
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/99.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/100.png)

20. Build it (click Code -> Build -> Build SDM.exe and get result)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/101.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/102.png)

21. Execute SDM model (click the Run button)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/103.png)

22. Run SDM model (click Go button)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/104.png)

23. Open Windows Explorer and go to Sdm_Observer example folder
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/105.png)

24. Go to DefaultConfig under alarmObserver folder and run alarmObserver instance (double click alarmObserver.exe)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/106.png)

25. Go to DefaultConfig under alarmObserver folder and run policeObserver instance (double click policeObserver.exe)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/107.png)

26. There are three terminals without any content
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/108.png)

27. In Rhapsody, open Event Generator (click Event Generator)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/109.png)

28. Generate evNotify event (click Generate)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/110.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/111.png)

29. In terminals, some information are shown in different window.
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/112.png)

**Note:** Details in README.txt under Sdm_Observers folder.