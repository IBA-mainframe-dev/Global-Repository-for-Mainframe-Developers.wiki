Sometimes during SMP/e installing RECEIVE step can end with RC=12 and the following message:
```
GIM44013I    SYSTEM ABENO E37 OCCURRED WITH A REASON CODE OF '00000004'x AFTER S
             SMPPTS LIBRARY RAN OUT OF SPACE. THE LIBRARY IS NOT ELIGIBLE FOR RE
GIM48300S ** SYSMOD  sysmod COULD NOT BE SAVED IN THE SMPPTS LIBRARY BECAUSE IT 
GIM24801W    NO SYSMODS SATISFIED THE OPERANDS SPECIFIED ON THE RECEIVE COMMAND.
GIM20501I    RECEIVE PROCESSING IS COMPLETE. THZ HIGHEST RETURN CODE WAS 12.    

GIM20502I    SMP/E PROCESSING IS COMPLETE. THE HIGHEST RETURN COOE WAS 12
```

This happens because SMPPTS library ran out of space. So, you need to recreate it with grater space.

## Step 1. Find out SMPPTS library name

Go to **3.4** (DSLIST utility) and select your CSI

<img height="250" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/csi-ds.png">

Now you know SMPPTS library name

<img height="220" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/smppts-lib-name.png">

## Step 2. Create new SMPPTS library

Use **3.2** option (Data Set utility) 

<img height="330" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/primary-menu.png">

Enter current SMPPTS name

<img height="320" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/specify-smppts-name.png">

Press Enter and you will see Data Set Information

<img height="300" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/smppts-ds-info.png">

Press F3 and then enter new name and select “A” for allocate option

<img height="320" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/create-new.png">

You will see the same parameters for new library. You need to change **Primary quantity** and **Secondary quantity** to do they bigger.

<img height="320" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/specify-ds-parms.png">

## Step 3. Copy members from the current library to the new library

<img height="190" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/find-old-smppts-lib.png">

<img height="320" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/copy-members.png">

<img height="140" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/select-all.png">

<img height="250" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/copy-to-your-new-smppts.png">

## Step 4. Rename libraries

<img height="200" src="https://github.com/IBA-mainframe-dev/Global-Repository-for-Mainframe-Developers/blob/master/zOS%20System%20operating/SMPe/What%20should%20you%20do%20if%20RECEIVE%20ends%20with%20RC%3D12/img/rename-libs.png">

Now, you have SMPPTS library with the same name but bigger space. So, RECEIVE should end with RC=0.
