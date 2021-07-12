`changeJiraTicketStatus.sh` is intended to change a status to a Jira issue.

Please, make sure that the user has all the required access.

**Instructions:**

Execution format::
```
>./changeJiraTicketStatus.sh [baseJiraURL] [jiraProjectKey] [issueID] [newStatus] [comment] [JiraUser] [JiraPassword]
```

```
baseJiraURL                       host name of the Jira server. For example: jira.dc-iba.by
jiraProjectKey                    Jira project key. For example: DVASS
issueID                           key and number of the issue. For  example: DVASS-19
newStatus                         ID of new status (in different Jira’s ID’s differ)
comment                           comment to be added to Jira issue
JiraUser/JiraPassword		      auth information to connect to Jira
```

Example:
```
>./changeJiraTicketStatus.sh jira.dc-iba.by DVASS DVASS-19 31 'Bug has been fixed.' jiraUser JiraPwd
```

**`changeJiraTicketStatus.sh`**
```sh
echo "reading input parameters"
baseJiraURL=$1
jiraProjectKey=$2
issueID=$3
newStatus=$4
comment=$5
JiraUser=$6
JiraPassword=$7

echo "baseJiraURL=${baseJiraURL}"
echo "jiraProjectKey=${jiraProjectKey}"
echo "issueID=${issueID}"

curl -L --post301 -D -u ${JiraUser}:${JiraPassword} -X POST --data '{ "update": { "comment": [ { "add": { "body": "${comment}" } } ] }, "transition": { "id": "${newStatus}" } }' -H "Content-Type: application/json" http://jira/rest/api/2/issue/${issueID}/transitions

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
>./changeJiraTicketStatus.sh jira.dc-iba.by DVASS DVASS-19 21 'Bug fixing in progress' jiraUser JiraPwd
```