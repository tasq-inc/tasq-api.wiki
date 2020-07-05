<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/tasq_wiki_icon.png" alt="Tasq Icon" />

<br />

# tasq-api
The Tasq REST API enables you to interact with Tasq programmatically. Use this API to build apps, script interactions with Tasq, or develop any other type of integration. This page documents the REST resources available in Tasq, including the HTTP response codes and example requests and responses.


## Version and URI
This documentation is for version 1 of the Tasq platform REST API, which is the latest version.

The URIs for resources have the following structure:

https://api.tasqinc.com/v1/<resource-name>



# Resources
### Authorization
* **[Create auth token](https://github.com/tasq-inc/tasq-api/wiki/Authorization)**
* **[Authorizing a request](https://github.com/tasq-inc/tasq-api/wiki/Authorization)**

### Path
* **[/responses](https://github.com/tasq-inc/tasq-api/wiki)**
* **[/tasqs](https://github.com/tasq-inc/tasq-api/wiki)**
* **[/tickets](https://github.com/tasq-inc/tasq-api/wiki)**
* **[/users](https://github.com/tasq-inc/tasq-api/wiki)**
* **[/workflows](https://github.com/tasq-inc/tasq-api/wiki)**

<br />
<br />

## Authentication and authorization
You can create a personal access token and use it in place of a password when performing operations over HTTPS with Tasq using the API

### Creating a token
1. Login to {OPERATOR}.tasqinc.com.
2. In the upper-right corner of the Ops tab, select the gear icon.
3. Scroll to the "Personal access tokens" section.
4. Click to "Generate token".
5. Give your token a descriptive name.
6. Click to copy the token to your clipboard. For security reasons, after you navigate off the page, you will not be able to see the token again.

### Headers
Please provide your personal access token in the header for each REST request:
```authorization: <TOKEN>```
<br />
<br />
<br />

## /responses

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/endpoints_responses_thin_two.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_post.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_get.png" alt="Tasq Icon" />

<br />

### /responses/{id}

<br />

**PUT**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_put.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_get_id.png" alt="Tasq Icon" />

**DELETE**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/responses_delete_id.png" alt="Tasq Icon" />

<br />
<br />
<br />

## /tasqs

<br />

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_tasqs.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_post.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tasqs_get.png" alt="Tasq Icon" />

<br />

### /tasqs/{id}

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

## /tickets

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_tickets.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_post.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/tickets_get.png" alt="Tasq Icon" />

<br />

### /tickets/{id}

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

## /users

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_users.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_post.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_get.png" alt="Tasq Icon" />

<br />

### /users/{user}

<br />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_get_id.png" alt="Tasq Icon" />

**PUT**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/users_put_id.png" alt="Tasq Icon" />

<br />
<br />
<br />

## /workflows

<br />


<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/endpoints_workflows.png" alt="Tasq Icon" />
<br />

**POST**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_post.png" alt="Tasq Icon" />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_get.png" alt="Tasq Icon" />

<br />

### /workflows/{id}

<br />

**GET**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_get_id.png" alt="Tasq Icon" />

**PUT**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_put_id.png" alt="Tasq Icon" />

**DELETE**

<img src="https://tasq-email-images.s3.us-east-2.amazonaws.com/public_api/workflows_delete_id.png" alt="Tasq Icon" />