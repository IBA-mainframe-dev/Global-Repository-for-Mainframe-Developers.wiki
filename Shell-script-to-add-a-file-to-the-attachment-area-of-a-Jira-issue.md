`attachFileToJiraLin.sh` is intended to add a file from the Linux machine to the attachment area of a Jira issue.

**Instructions:**

Execution format::
```
$ sh attachFileToJiraLin.sh [baseJiraURL] [issueID] [pathToFile] [intranetUser] [intranetPassword]
```
```
baseJiraURL                       host name of the Jira server. For example: jira.dc-iba.by
issueID                           key and number ofthe issue. For  example: DVASS-22
pathToFile                        absolute or relative path to the file on the machine to be sent to Jira.
intranetUser                      username to access to Jira
intranetPassword                  password to access to Jira 
                                  Do not use spaces in the file path
```

Example:
```
$ sh attachFileToJira.sh jira.dc-iba.by DVASS-22 ..\README.txt
```

Output:

In the log you will recieve the response from Jira server with the response code and JSON object, that describes the attachment.
OK code is 200.
JSON object should be not empty.

**`attachFileToJiraLin.sh`**
```sh
#! /bin/bash

echo reading parameters
baseJiraURL=$1
issueID=$2
pathToFile=$3
intranetUser=$4
intranetPassword=$5

echo $baseJiraURL
echo $issueID
echo $pathToFile

echo sending post request to jira to attach a file to the issue
# -L = redirection from IBM authoritation services
# --post301 = keep sending the same post request after each redirection
# -H "X-Atlassian-Token: nocheck" = to avoid Atlassian XSRF check failure

curl -L --post301 -D- -u $intranetUser:$intranetPassword -X POST -H "X-Atlassian-Token: nocheck" -F "file=@$pathToFile" http://$baseJiraURL/rest/api/2/issue/$issueID/attachments

```