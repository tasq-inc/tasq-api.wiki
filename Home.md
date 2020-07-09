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

**GET**
<br />
Parameters
None

<br />

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_get.png" alt="Tasq Icon" />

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

## /responses/{id}

<br />

**POST**
<br />

id Required
The ID of your tasq ID

***

mark_as_complete Optional 
Whether to mark this tasq as complete (defaults to true)

***

**response_data** _Required_

Mapping that details user response

       **user_id** _Required_

       Username of user who responded

       **node_id** _Required_

       Node ID of tasq

       **user_response** _Required_

       Details about the response

           **selection** _Required_

           Valid values: YES, DONT_KNOW, NO, WAIT_AND_SEE, ACTON_TAKEN

           **corrected_state_change_date** _Optional_

           If setting a response for a State Change, and the selection is "NO", you may enter a correct state change date

           **selection_details** _Conditionally Required_

           Provide a reason for the state change

           **reason** _Optional_

           Valid Values include: Hole in tubing 


<br />
<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_post.png" alt="Tasq Icon" />

**PUT**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_put.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_get_id.png" alt="Tasq Icon" />

**DELETE**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_delete_id.png" alt="Tasq Icon" />

<br />
<br />
<br />

# /tasqs

<br />

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_tasqs.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_post.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_get.png" alt="Tasq Icon" />

<br />
<br />

## /tasqs/{id}

<br />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_get_id.png" alt="Tasq Icon" />

**PUT**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_put_id.png" alt="Tasq Icon" />

**DELETE**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_delete_id.png" alt="Tasq Icon" />

<br />
<br />
<br />

# /tickets

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_tickets.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_post.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_get.png" alt="Tasq Icon" />

<br />
<br />

## /tickets/{id}

<br />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_get_id.png" alt="Tasq Icon" />

**DELETE**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_delete_id.png" alt="Tasq Icon" />

**PUT**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_put_id.png" alt="Tasq Icon" />

<br />
<br />
<br />

# /users

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_users.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_post.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_get.png" alt="Tasq Icon" />

<br />
<br />

## /users/{user}

<br />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_get_id.png" alt="Tasq Icon" />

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

**PUT**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_put_id.png" alt="Tasq Icon" />

<br />
<br />
<br />

# /workflows

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_workflows.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_post_fixed.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_get.png" alt="Tasq Icon" />

<br />
<br />

## /workflows/{id}

<br />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_get_id.png" alt="Tasq Icon" />

**PUT**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_put_id_fixed.png" alt="Tasq Icon" />

**DELETE**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_delete_id.png" alt="Tasq Icon" />