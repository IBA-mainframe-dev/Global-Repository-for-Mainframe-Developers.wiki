# OMEGAMON for Storage  - modify data sets from TEP

Data sets can be created/deleted/modified from TEP using Storage Toolkit actions.
1.	Run TEP using tso_userID.
2.	Go to one of the following workspaces:

Dataset Group Summary > Dataset Group Primary Datasets **or**

Dataset Attributes System Summary > Dataset Attributes Group Summary > Dataset Attributes Group Details.
3.	Select one of Dataset Actions for any data set:

![1](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/Modify%20data%20sets%20from%20TEP/img/1.png)

4.	Select some parameters for action:

![2](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/Modify%20data%20sets%20from%20TEP/img/2.png)

5.	Select Command Type

![3](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/Modify%20data%20sets%20from%20TEP/img/3.png)

6.	JCL for action will be created. Press OK and JCL will be submitted on LPAR where Storage agent is started.

![4](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/Modify%20data%20sets%20from%20TEP/img/4.png)

7.	The result will be placed in Storage Toolkit workspace. Also you can find it in SDSF.

![5](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/Modify%20data%20sets%20from%20TEP/img/5.png)

The same actions can be performed using RDM. 

RDM can be run from Dataset Attributes System Summary workspace after collection completed.

![6](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/Modify%20data%20sets%20from%20TEP/img/6.png)

Some of that actions can be performed for groups:

![7](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/Modify%20data%20sets%20from%20TEP/img/7.png)