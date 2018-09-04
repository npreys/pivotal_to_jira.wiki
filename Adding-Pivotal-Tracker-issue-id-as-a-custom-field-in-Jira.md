## Issue

In many cases when we migrate from Pivotal to Jira we need to preserve original Pivotal Tracker issue id. Good example would be if we referenced issues in commits within our source control using these ids and would like to preserve the mapping in Jira.

## Solution

One proposed solution to this issue is to add custom filed in Jira and populate it with Pivotal original issue id. To do that we will use python script [add_pivotal_id_as_label.py](https://github.com/npreys/pivotal_to_jira/blob/master/add_pivotal_id_as_label.py).Following is a step-by-step walk through on how to accomplish this:

1. As a Jira admin and create custom field (we will name it Pivotal ID but you can call it whatever you like).
2. Next we need to find custom field id for our newly created field. To do that we call Jira REST API (you can use your browser)  Example: http://<jira url>/rest/api/latest/search?jql=project=%22<jira project id>%22 
3. 