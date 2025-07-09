<img width="701" alt="Architetture" src="https://github.com/user-attachments/assets/6694222e-1188-453b-967a-e29a78c5dcb6" />

The backend cloud development relies on the following AWS services:

- **AWS Lambda**
A serverless compute service provided by Amazon. Serverless means that the service abstracts away server management and configuration, allowing for automatic scaling to handle any number of requests simultaneously. In this project, Lambda functions were used to handle API requests and interact with internal cloud services such as API Gateway and S3.

- **API Gateway**
A service that enables the creation and publishing of secure APIs for the public internet. API Gateway handled the traffic by forwarding HTTP requests directly to specific Lambda functions, which acted as proxies for the APIs.

- **Lightsail**
A simpler alternative to hosted virtual machines, Lightsail provides pre-configured virtual private servers (VPS) that can easily integrate with container registries for quick website hosting. It offers low, predictable pricing with an initial 3 months free trial period.

- **Cognito**
AWS Cognito provides secure authentication, authorization, and user management. In this project, Cognito was essential for ensuring restricted access to cloud resources and managing user identities safely.

- **S3 (Simple Storage Service)**
An object storage service used to store various types of data, including files, images, and audio. S3 handles automatic scaling for both traffic and storage capacity. In this project, it was used to store and retrieve log files, which were later displayed on the frontend.

Let's now break down how where the services implemented.
## Cognito
As mentioned earlier, **Amazon Cognito** was used to handle authentication and authorization for interacting with the site.

We began by creating a _User Pool_ to register all users who are allowed to access the software. Since the software is intended exclusively for the **Bosch Future Mobility Challenge** team, self-registration from the client side was disabled. New users can only be added through AWS by an admin user, ensuring full control over data access and security.

For the login and authentication interface, we used the AWS-hosted client provided by Cognito. We applied minor customizations to align the user experience with our requirements, minimizing friction and avoiding unnecessary steps.

Regarding authentication technology, we chose JWT (JSON Web Token) authentication. This method uses JSON objects to define user attributes and roles, which are sent from the client. In return, the system generates a hashed token that can be used for subsequent authenticated requests.

## API Gateway
This service offers three different API Gateway options:
- **HTTP**:
The simplest and most barebones choice, providing basic routing and security. It is also the cheapest option among the three. However, we did not choose HTTP because it does not support fully handling requests with Lambda functions as proxies.

- **WebSocket**:
As the name suggests, this option supports cloud-hosted WebSocket connections. WebSockets enable continuous, bidirectional real-time communication, making them ideal for chat applications or streaming services. However, this is not suitable for our project’s use case.

- **REST**:
This is the option we selected. REST APIs come with extensive tools for security, monitoring, and allow full control of requests via Lambda functions. Although it has a slightly higher cost than the HTTP option, it still offers up to 1 million free API calls per month, which covers the expected traffic for our site.

The API is organized into three main routes, referred to as Resources in AWS:

- **/ (root)**:
A simple health check endpoint to verify if the service is online.

- **/data**:
Handles three HTTP methods (GET, DELETE, POST) for storing, retrieving, and deleting data in the S3 bucket.

- **/names**:
Provides a quick way to fetch all names stored in the backend bucket for display in the frontend interface. This separate endpoint avoids the overhead of requesting all objects in the database just to list their names. The current implementation downloads a specific file only when requested by the frontend to display the data.

All routes except the **root** are protected and require a valid JWT issued by the Cognito service. Request handling and business logic are delegated to different Lambda functions running in the infrastructure.

## Lambda
In this project, AWS Lambda functions act as proxies to handle all requests passing through the API and perform operations on the S3 Bucket. Each Lambda function can have its own attached set of policies that define precisely what actions it is allowed to perform and on which resources.

A policy is a JSON document specifying the allowed actions and the resources those actions can be applied to. Resources are identified by their ARN (Amazon Resource Name), a unique identifier automatically generated when a resource is created.

For example, here is the policy attached to the Lambda function responsible for retrieving files from the **S3 Bucket**:
``` json
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": [
				"s3:GetObject",
				"s3:ListBucket"
			],
			"Resource": [
				"arn:aws:s3:::esame-architetture-bucket",
				"arn:aws:s3:::esame-architetture-bucket/*"
			]
		}
	]
}
```
All policies in this project share a similar structure, differing only in the specific values under the **Action** and **Resource** fields, tailored to the needs of each Lambda function.

Beyond policies, Lambda functions often require external libraries that are not part of the Python standard library. To include these, we use Lambda **Layers**. A Layer is a read-only ZIP folder containing libraries, binaries, or other dependencies. When attached to a Lambda function, it provides access to everything inside the layer.

For example, when handling files to insert them in the S3 Bucket we used the `requests_toolbelt` library to handle multipart file decoding. Since this library is not included in Python's standard packages, it was provided through a Lambda layer attached to the function.

Let's now take a look at all the different lambda function implementations:
- **Health check function**
``` python
import json

def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'headers': {
            "Access-Control-Allow-Origin": "<Lightsail public url>",
            "Access-Control-Allow-Headers": "Content-Type, Authorization",
            "Access-Control-Allow-Methods": "OPTIONS, GET",
            "Access-Control-Allow-Credentials": "true"
                },
        'body': json.dumps('Hello from Lambda!')
    }

```

- **Get names function**
``` python
import json
import boto3

s3 = boto3.client('s3')

def lambda_handler(event, context):
    bucket_name = 'esame-architetture-bucket'
    query_parameters = event['queryStringParameters']
    cors_headers = {
        "Access-Control-Allow-Origin": "<Lightsail public url>",
        "Access-Control-Allow-Headers": "Content-Type, Authorization",
        "Access-Control-Allow-Methods": "OPTIONS, GET",
        "Access-Control-Allow-Credentials": "true"
    }

    if query_parameters is None:
        response = s3.list_objects_v2(Bucket=bucket_name)
        object_keys = [obj['Key'] for obj in response.get('Contents', [])]
        temp = {}
        for key in object_keys:
            date = key.split('/')[0]
            if date not in temp:
                temp[date] = []
            temp[date].append(key.split('/')[1])
        res = []
        for date in temp:
            res.append({
                "date": date,
                "files": temp[date]
            })
        return {
            'statusCode': 200,
            'headers': cors_headers,
            'body': json.dumps(res)
        }

    date = query_parameters.get('date', None) 

    directory = date + "/"

    response = s3.list_objects_v2(Bucket=bucket_name, Prefix=directory)
    object_keys = [obj['Key'] for obj in response.get('Contents', [])]
    if len(object_keys) > 0:
        res = {
            "date": date,
            "files": object_keys
        }
        return {
            'statusCode': 200,
            'headers': cors_headers,
            'body': json.dumps(res)
        }
    return {
        'statusCode': 404,
        'headers': cors_headers,
        'body': json.dumps('No files found')
    }

```

- **Get file function**
``` python
import json
import boto3
import base64

s3 = boto3.client('s3')

def lambda_handler(event, context):

    bucket_name = "esame-architetture-bucket"

    query_params = event.get("queryStringParameters", {})    
    date = query_params.get("date", "")
    time = query_params.get("time", "")
    cors_headers = {
        "Access-Control-Allow-Origin": "<Lightsail public url>",
        "Access-Control-Allow-Headers": "Content-Type, Authorization",
        "Access-Control-Allow-Methods": "OPTIONS, GET",
        "Access-Control-Allow-Credentials": "true"
    }

    key = f"{date}/{time}.csv"
    l = s3.list_objects_v2(Bucket=bucket_name, Prefix=f"{date}/")
    print(l)
    for obj in l["Contents"]:
        if obj["Key"] == key:
            response = s3.get_object(Bucket=bucket_name, Key=key)
            content = response['Body'].read()
            return {
                'statusCode': 200,
                'headers': {
                    'Content-Type': 'text/csv',
                    'Content-Disposition': f'attachment; filename={key.split("/")[-1]}',
                    "Access-Control-Allow-Origin": "*",
                    "Access-Control-Allow-Methods": "OPTIONS,POST,GET,DELETE",
                    "Access-Control-Allow-Headers": "Content-Type",
                },
                'body': content
            }

    return {
        'statusCode': 404,
        'headers': cors_headers,
        'body': json.dumps('File not found')
    }
```

- **Insert file function**
``` python
import json
import boto3
from datetime import datetime
from zoneinfo import ZoneInfo
from requests_toolbelt.multipart import decoder


s3 = boto3.client("s3")

def lambda_handler(event, context):
    cors_headers = {
        "Access-Control-Allow-Origin": "<Lightsail public url>",
        "Access-Control-Allow-Headers": "Content-Type, Authorization",
        "Access-Control-Allow-Methods": "OPTIONS, GET",
        "Access-Control-Allow-Credentials": "true"
    }
    bucket_name = "esame-architetture-bucket"
    body = event['body']
    if not body:
        return {
            "statusCode": 400,
            "headers": cors_headers,
            "body": "No body provided"
        }
    row_body = body.encode('utf-8')
    headers = event['headers']
    content_type = headers.get("Content-Type")
    multipart_data = decoder.MultipartDecoder(row_body, content_type)
    part = multipart_data.parts[0]
    now = datetime.now(ZoneInfo("Europe/Rome")).replace(microsecond=0)
    date = now.strftime("%d-%m-%Y")
    time = now.strftime("%H-%M-%S")
    file_name = f"{date}/{time}.csv"
    s3.put_object(Bucket=bucket_name, Key=file_name, Body=part.content, ContentType="text/csv")
    return {
        "statusCode": 200,
        "headers": cors_headers,
        "body": f"File inserted at {file_name}"
    }
    
```

- **Remove file function**
``` python
import json
import boto3

s3 = boto3.client("s3")

def lambda_handler(event, context):
    bucket_name = "esame-architetture-bucket"
    body = event['body']
    data = json.loads(body)
    date = data['date']
    time = data['time']
    cors_headers = {
    "Access-Control-Allow-Origin": "<Lightsail public url>",
    "Access-Control-Allow-Headers": "Content-Type, Authorization",
    "Access-Control-Allow-Methods": "OPTIONS, GET",
    "Access-Control-Allow-Credentials": "true"
    }
    if not body:
        return {
            "statusCode": 400,
            "headers": cors_headers,
            "body": "No body provided"
        }

    try:
        s3.delete_object(Bucket=bucket_name, Key=f'{date}/{time}.csv')
    except Exception as e:
        return {
            "statusCode": 404,
            "headers": cors_headers,
            "body": json.dumps(f'Error: {str(e)}')
        }
    return {
        'statusCode': 200,
        'headers': cors_headers,
        'body': json.dumps(f'succesfully removed {date}/{time}.csv')
    }

```

We use Lambda functions as proxies for the API Gateways because this allows us to directly access the query parameters embedded in the requested URL.

Since each Lambda acts as a proxy for the API endpoints, API Gateway does not handle **CORS** (Cross Origin Resource Sharing) automatically. Therefore, we manage CORS manually within each Lambda function, otherwise every call to the APIs would be rejected. This approach enables us to restrict accepted requests to only those coming from the Lightsail public URL.

## S3
In S3 buckets, data is associated with a unique key that identifies each file, much like a filepath in a traditional file system. This allows us to organize data as if we were storing files in a normal file **tree structure**.

With this in mind, we decided to store files according to the following rules:

- A new folder is created for each day on which files are saved.
- Inside the folder for a specific day, all files related to that day's tests are saved using the relative time of day as the filename. The only limitation of this approach occurs if multiple files are saved at exactly the same time by the same user. In such a case, the file saved last would overwrite the previous one. However, this situation is highly unlikely. And if it does occur, it probably means the two files contain the same piece of data.

Using this approach allows for easy file retrieve and lowers the overhead calculations that need to be computed inside of lambdas.

Initially, during development, the S3 bucket policy was very permissive, allowing public read access to all objects. Later, we moved to a more restrictive policy that only allows services under the same AWS account to perform actions on the bucket. The current policy is as follows:
``` json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowAccountOnlyAccess",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::<ARN AWS account>:root"
            },
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::esame-architetture-bucket",
                "arn:aws:s3:::esame-architetture-bucket/*"
            ]
        }
    ]
}
```

## Lightsail
Finally we chose this as a service because it allows us to easily host containerized applications without the need to set up load balancers or configure multiple instances. Since we do not expect high traffic on the site, we do not require these types of scaling capabilities. What we need is a robust and straightforward way to deploy simple website containers, and this solution meets those requirements.