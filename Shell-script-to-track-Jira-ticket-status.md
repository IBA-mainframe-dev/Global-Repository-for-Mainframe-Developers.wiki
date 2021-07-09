## Description
- The **curlFunction** function sends a get request to get issue data in Jira and this data is stored in result.txt
- The functions **parsingFunctionFirstMethod** and **parsingFunctionSecondMethod** are parsing data functions (in different ways)
- The **sendMailToSlack** function sends a message about status change to the slack channel 
- The **sendMailToEmail** function sends an issue status change message to an email
- The **startApplication** function starts the application if the issue status changes
- An infinite loop is started that checks the status and takes action

## Examples for running the script:
### Slack
```sh
bash Script <JiraIdName> <JiraPassword> <NumberOfIssue> <DirectoryForFile> slack <HookSlack 
```

<T01DWK7PKCY/B01D70VUBMH/BfjzoOeNm64NrtR6mLuVfLfe> part of hooks url passed as parameter 													

### Email
```sh
bash Script <JiraIdName> <JiraPassword> <NumberOfIssue> <DirectoryForFile> email <EmailRecipient>
```

### Application
```sh
bash Script <JiraIdName> <JiraPassword> <NumberOfIssue> <DirectoryForFile> app <NameScriptOrApplication>
```

**`Script`**:

Before run specify `**EMAIL ADDRESS**` and `**PASSWORD**` in the script

```sh
email=$1
password=$2
issueNumber=$3
path=$4
optionSendMail=$5
to=$6

from=**EMAIL ADDRESS**
emailPasswordForSendMail=**PASSWORD**

function curlFunction {
        curl -L -D- -u $email:$password -X GET -H "X-Atlassian-Token: nocheck" https://jira.dc-iba.by/rest/api/2/issue/DVASS-$issueNumber?fields=status > /$path/result.txt
        value=`cat result.txt`
}

function parsingFunctionFirstMethod {
        value=`echo $value | sed 's/ /№/g'`
        my_arr=($(echo $value | tr "," "\n"))
        IFS='"' read -ra my_arr <<< "${my_arr[22]}"
        a=`echo "${my_arr[3]}"`
        status=`echo "${my_arr[3]}" | sed 's/№/ /g'`
}

function parsingFunctionSecondMethod {
        if grep -q "To Do" <<< "$value"; then
                status="To Do"
        elif grep -q "In Progress" <<< "$value"; then
                status="In Progress"
        elif grep -q "Done" <<< "$value"; then
                status="Done"
        fi
}

function sendMailToSlack {
        curl -X POST -H 'Content-type:application/json' --data "{\"text\":\"$msg\"}" https://hooks.slack.com/services/$to
}

function sendMailToEmail {
        {
                echo "From: \"Bot\" $from"
                echo "To: \"Alex\" $to"
                echo "Subject: Status has been changed"
                echo
                echo "$msg"
        } > mail.txt
        curl --ssl-reqd --url 'smtps://smtp.gmail.com:465' --user "$from:$emailPasswordForSendMail" --mail-from "$from" --mail-rcpt "$to" --upload-file mail.txt --insecure

}

function startApplication {
        echo `bash "$to" "$msg"`

	# Also we can started different applications
	# `libreoffice --writer`
}

for((;;))
do
        curlFunction
        parsingFunctionSecondMethod
        previosSt="$status"

        sleep 10

        curlFunction
        parsingFunctionSecondMethod

        if [[ "$previosSt" != "$status" ]]; then
                msg="Status of DVASS-$issueNumber ticket was changed from '$previosSt' to '$status'"
                # echo "$msg"
                if [[ "$optionSendMail" == slack ]]; then
                        sendMailToSlack
                elif [[ "$optionSendMail" == email ]]; then
                        sendMailToEmail
                elif [[ "$optionSendMail" == app ]]; then
                        startApplication
                fi
        fi
done

```