`changeJiraTicketStatus.sh` is intended to change status to a Jira issue.

Please, make sure that the user has all the required access.

**Instructions:**

Execution format::
```
>./changeJiraTicketStatus.sh [baseJiraURL] [jiraProjectKey] [issueID] [newStatus] [JiraUser] [JiraPassword]
```

```
baseJiraURL                       host name of the Jira server. For example: jira.dc-iba.by
jiraProjectKey                    Jira project key. For example: TEST
issueID                           key and number of the issue. For  example: TEST-17
newStatus                         ID of new status (in different Jira’s ID’s differ)
JiraUser/JiraPassword		      auth information to connect to Jira
```

Example:
```
>./changeJiraTicketStatus.sh jira.dc-iba.by TEST TEST-17 31 jiraUser JiraPwd
```

**`changeJiraTicketStatus.sh`**
```sh
echo "reading input parameters"
baseJiraURL=$1
jiraProjectKey=$2
issueID=$3
newStatus=$4
JiraUser=$5
JiraPassword=$6

echo "baseJiraURL=${baseJiraURL}"
echo "jiraProjectKey=${jiraProjectKey}"
echo "issueID=${issueID}"

curl -L --post301 -D- -u ${JiraUser}:${JiraPassword} -X POST --data '{ "update": "transition": { "id": "${newStatus}" } }' -H "Content-Type: application/json" http://jira/rest/api/2/issue/${issueID}/transitions

```

## Example: Сhange Jira ticket status from `TO DO` to `IN PROGRESS`

The ID of each status, including the custom one, can be determined by viewing the html code of the Jira ticket page when selecting statuses. Because in different Jira’s ID’s differ, including for standard statuses. This is the fastest way to find them.

[ pic ]

We can save them in advance because they don't change:
```
def transitionToDo       = [ transition: [ id: '11' ] ] 
def transitionInProgress = [ transition: [ id: '21' ] ]
def transitionDone       = [ transition: [ id: '31' ] ]
```
To change a ticket status from `TO DO` to `IN PROGRESS`
```
>./changeJiraTicketStatus.sh jira.dc-iba.by TEST TEST-17 21 jiraUser JiraPwd
```