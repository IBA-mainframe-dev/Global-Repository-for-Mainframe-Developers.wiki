# How to do some changes in each member of PDS?

For example we have some PDS with members like this:

![members-to-change](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/System%20operating%20scenarios/How%20to%20do%20some%20changes%20in%20each%20member%20of%20PDS/img/members-to-change.png)

And we need to change `CLASS=A` to `CLASS=E` in each of them.

![string-to-change](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/System%20operating%20scenarios/How%20to%20do%20some%20changes%20in%20each%20member%20of%20PDS/img/string-to-change.png)

From ISPF Primary Option Menu select **FMN** (File manager) and then **3.6**

Specify PDS and members:

![pds](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/System%20operating%20scenarios/How%20to%20do%20some%20changes%20in%20each%20member%20of%20PDS/img/pds-to-change.png)

In the command line type: 
```
c 'CLASS=A' 'CLASS=E'
```

Press **Enter**. You will see all changes:

![changes](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/System%20operating%20scenarios/How%20to%20do%20some%20changes%20in%20each%20member%20of%20PDS/img/changes.png)

Press **F3**

![save](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/System%20operating%20scenarios/How%20to%20do%20some%20changes%20in%20each%20member%20of%20PDS/img/save-changes.png)

Press **Enter** to complete

![saved](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/System%20operating%20scenarios/How%20to%20do%20some%20changes%20in%20each%20member%20of%20PDS/img/saved.png)

The result:

![result](https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/System%20operating%20scenarios/How%20to%20do%20some%20changes%20in%20each%20member%20of%20PDS/img/result.png)