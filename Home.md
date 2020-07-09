<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/tasq_wiki_icon.png" alt="Tasq Icon" />

<br />

# tasq-api
The Tasq REST API enables you to interact with Tasq programmatically. Use this API to build apps, script interactions with Tasq, or develop any other type of integration. This page documents the REST resources available in Tasq, including the HTTP response codes, example requests and responses.


## Version and URI
This documentation is for version 1 of the Tasq platform REST API, which is the latest version.

The URIs for resources have the following structure:

https://api.tasqinc.com/v1/<resource-name>



# Resources
### Authorization
* **[Authentication and authorization](#authentication-and-authorization)**

### Path
* **[/responses](#responses)**
* **[/tasqs](#tasqs)**
* **[/tickets](#tickets)**
* **[/users](#users)**
* **[/workflows](#workflows)**

<br />
<br />

## Authentication and authorization
You can create an API access token and use it in place of a password when performing operations over HTTPS with Tasq using the API.

### Creating a token
1. Login to {OPERATOR}.tasqinc.com.
2. In the upper-right corner of the Ops tab, select the gear icon.
3. Scroll to the "API access tokens" section.
4. Click to "Generate token".
5. Give your token a descriptive name.
6. Click to copy the token to your clipboard. For security reasons, after you navigate off the page, you will not be able to see the token again.

### Headers
Please provide your API access token in the header for each REST request:
```authorization: <TOKEN>```
<br />
<br />
<br />

# /responses

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/endpoints_responses_thin_two.png" alt="Tasq Icon" />

<br />

## GET
<br />

Parameters

_None_

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_get.png" alt="Tasq Icon" />

<br />
<br />

Example Response

```
{
	"items": [{
		"id": "1a2b3c4d-5e6f-7g8h-9i1j-2k3l4m5n6o7p",
		"role": "Engineers",
		"workflow_details_id": "5a2b3c4d-5e6f-7g8h-9i1j-2k3l4m5n6o7p",
		"response_data": {
			"user_id": "user@email.com",
			"response_time": "2020-28-02T12:06:18",
			"node_id": "WellName ABH",
			"user_response": {
				"selection_details": {
					"reason": []
				},
				"selection": "DONT_KNOW"
			}
		},
		"node_id": "WellName ABH",
		"prediction_type": "Workflow",
		"completed": true,
		"actioned": false,
		"labeled": true
	   },
	...
     ]
}
```
<br />
<br />

## POST
<br />

**id** _Required_

The ID of your tasq

***

**mark_as_complete** _Optional_ 

Whether to mark this tasq as complete (defaults to true)

***

**response_data** _Required_

Mapping that details user response

> **user_id** _Required_

> Username of user who responded

> **node_id** _Required_

> Node ID of tasq

> **user_response** _Required_

> Details about the response

> **selection** _Required_

> > Valid values: YES, DONT_KNOW, NO, WAIT_AND_SEE, ACTON_TAKEN

> > **corrected_state_change_date** _Optional_

> > If setting a response for a State Change, and the selection is "NO", you may enter a correct state change date

> > **selection_details** _Conditionally Required_

> > Provide a reason for the state change

> > **reason** _Optional_

> > Valid Values include: Hole in tubing 


<br />
<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_post.png" alt="Tasq Icon" />

<br />
<br />

Example Response:
```
{
    "id": "db1aa4a6-cfae-4a85-a18a-ea21a8a6b006",
    "status": 200,
    "error": false,
    "error_msg": "Success",
    "mark_as_complete": true,
    "response_data": {
        "node_id": "Test",
        "response_time": "2020-08-10T10:00:00",
        "user_id": "user@email.com",
        "user_response": {
            "corrected_state_change_date": "2020-08-10T10:00:000Z",
            "selection": "YES",
            "selection_details": {
                "reason": [
                    "Pump Fillage"
                ]
            }
        }
    }
}
```

<br />

# /responses/{id}

<br />


## PUT

<br />

**id** _Required_

The ID of your tasq

***

**mark_as_complete** _Optional_ 

Whether to mark this tasq as complete (defaults to true)

***

**response_data** _Required_

Mapping that details user response

> **user_id** _Required_

> Username of user who responded

> **node_id** _Required_

> Node ID of tasq

> **user_response** _Required_

> Details about the response

> **selection** _Required_

> > Valid values: YES, DONT_KNOW, NO, WAIT_AND_SEE, ACTON_TAKEN

> > **corrected_state_change_date** _Optional_

> > If setting a response for a State Change, and the selection is "NO", you may enter a correct state change date

> > **selection_details** _Conditionally Required_

> > Provide a reason for the state change

> > **reason** _Optional_

> > Valid Values include: Hole in tubing 


<br />

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_put.png" alt="Tasq Icon" />

<br />



## GET

<br />

**id** _Required_

The ID of your tasq



<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_get_id.png" alt="Tasq Icon" />

<br />



## DELETE

<br />

**id** _Required_

The ID of your tasq to delete



<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_delete_id.png" alt="Tasq Icon" />

<br />



<br />
<br />
<br />

# /tasqs

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_tasqs.png" alt="Tasq Icon" />

<br />

## POST

<br />

**type** _Required_

The type of tasq.  Valid values are state change, no comms, failure prediction, failure, down well, proactive, label

***

**node_id** _Required_

The node id this tasq applies to

***

**assign_to_user** _Optional_

Who this tasq should be assigned to



<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_post.png" alt="Tasq Icon" />

<br />


## GET

<br />

**team** _Optional_

Show all tasqs by team

***

**username** _Optional_

Show all tasqs by username


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_get.png" alt="Tasq Icon" />

<br />
<br />

# /tasqs/{id}

<br />

## GET

<br />

**id** _Required_

ID of the tasq


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_get_id.png" alt="Tasq Icon" />

<br />


## PUT

<br />

**type** _Required_

The type of tasq.  Valid values are state change, no comms, failure prediction, failure, down well, proactive, label

***

**node_id** _Required_

The node id this tasq applies to

***

**assign_to_user** _Optional_

Who this tasq should be assigned to


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_put_id.png" alt="Tasq Icon" />

<br />


## DELETE

<br />

**id** _Required_

ID of the tasq to delete

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_delete_id.png" alt="Tasq Icon" />

***

<br />
<br />
<br />

# /tickets

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_tickets.png" alt="Tasq Icon" />

<br />


<br />

## POST

<br />

**username** _Required_

Username (user email) of the user submitting the ticket

***

**ticket_title** _Required_

Custom title of the issue

***

**description** _Required_

Detailed explanation of the issue

***

**issue_type** _Required_

Type of ticket you are submitting.  Valid values are performance, data issue, functionality not working, request, current sprint, bug

***

**page** _Optional_

The page affected by the issue

***

**operator** _Optional_

The page affected by the issue


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_post.png" alt="Tasq Icon" />

<br />


## GET

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_get.png" alt="Tasq Icon" />

<br />
<br />

# /tickets/{id}

<br />

## GET

<br />

**id** _Required_

Id of the ticket


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_get_id.png" alt="Tasq Icon" />

<br />


## DELETE

<br />

**id** _Required_

Id of the ticket to delete


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_delete_id.png" alt="Tasq Icon" />

***

## PUT

<br />

**id** _Required_

Id of ticket to update

***

**username** _Optional_

Username (user email) of the user submitting the ticket

***

**ticket_title** _Optional_

Custom title of the issue

***

**description** _Optional_

Detailed explanation of the issue

***

**issue_type** _Optional_

Type of ticket you are submitting.  Valid values are performance, data issue, functionality not working, request, current sprint, bug

***

**page** _Optional_

The page affected by the issue

***

**operator** _Optional_

The page affected by the issue


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_put_id.png" alt="Tasq Icon" />

<br />


<br />
<br />
<br />

# /users

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_users.png" alt="Tasq Icon" />
<br />

## POST

<br />

**user_email** _Required_

This will become your username

***

**phone_number** _Required_

Phone number must be in the following format: +15555555555

***

**roles** _Required_

What role will this user take on.  Valid values include "NormalGroup","AdminGroup","Engineers","Automation","Testing","FieldOperator","Intervention","Maintenance","NormalGroup","Operators","Optimizer","SafetyCritical"

***

**team** _Optional_

What team does this user belong to.  If team doesn't exist it will be created

***

**accepting_tasqs** _Optional_

If this user is accepting tasqs, defaults to false


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_post.png" alt="Tasq Icon" />

<br />


## GET

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_get.png" alt="Tasq Icon" />

<br />
<br />

# /users/{user}

<br />

## GET

<br />

**username** _Required_

The username (user email)

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_get_id.png" alt="Tasq Icon" />

<br />


Example Response:
```
{
    "username": "tasq@tasqinc.com",
    "user_id": "1a2b3c4d-5e6f-7g8h-9i1j-2k3l4m5n6o7p",
    "accepting_tasqs": true,
    "teams": [
        "Team_1"
    ],
    "user_phone_number": "+15555555555"
}
```

## PUT

<br />

**username** _Required_

The username (user email)

***

**user_email** _Optional_

This will become your username

***

**phone_number** _Optional_

Phone number must be in the following format: +15555555555

***

**roles** _Optional_

What role will this user take on.  Valid values include "NormalGroup","AdminGroup","Engineers","Automation","Testing","FieldOperator","Intervention","Maintenance","NormalGroup","Operators","Optimizer","SafetyCritical"

***

**team** _Optional_

What team does this user belong to.  If team doesn't exist it will be created


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_put_id.png" alt="Tasq Icon" />

<br />


<br />
<br />
<br />

# /workflows

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_workflows.png" alt="Tasq Icon" />

<br />

## POST

<br />

**username** _Required_

Username (user email) creating the workflow

***

**settings** _Required_

Settings specifying workflow criteria.  View https://github.com/tasq-inc/tasq-api/wiki/Workflow-Payload-Structure for payload details

***




<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_post_fixed.png" alt="Tasq Icon" />

<br />

## GET

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_get.png" alt="Tasq Icon" />

<br />
<br />

# /workflows/{id}

<br />

## GET

<br />

**id** _Required_

Id of the workflow you want to retrieve

***

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_get_id.png" alt="Tasq Icon" />

<br />

## PUT

<br />

**id** _Required_

ID of workflow to update

***

**username** _Required_

Username (user email) creating the workflow

***

**settings** _Required_

Settings specifying workflow criteria.  View https://github.com/tasq-inc/tasq-api/wiki/Workflow-Payload-Structure for payload details

***




<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_put_id_fixed.png" alt="Tasq Icon" />

<br />

## DELETE

<br />

**id** _Required_

Id of the workflow you want to delete

***

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_delete_id.png" alt="Tasq Icon" />