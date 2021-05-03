# How to create user in TEP?

1.	For the first start use **sysadmin** for **Logon ID** field:

![1-logon](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/How%20to%20create%20user%20in%20TEP/img/1-logon.png)

2.	Select **Administer Users**

![2-enterprise](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/How%20to%20create%20user%20in%20TEP/img/2-enterprise.png)

3.	Select row with **sysadmin** and press **Create Another user** 

![another-user](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/How%20to%20create%20user%20in%20TEP/img/3-create-another-user.png)

4.	Insert **User ID** which you have for LPAR for z/OS and press **Find**

![specify](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/How%20to%20create%20user%20in%20TEP/img/4-specify-name.png)

5.	Select your UID from list and press OK. Change **User Name**.

![5-specify](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/How%20to%20create%20user%20in%20TEP/img/5-specify.png)

6.	Press OK. New user is created.

![created](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/Omegamon%20for%20Storage/How%20to%20create%20user%20in%20TEP/img/6-is-created.png)

Now you can run TEP using `tso_userID`. Only with `tso_userID` you can create, delete and modify datasets from TEP.