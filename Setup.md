# Level Setup
During level setup, the `create()` function should do anything it needs to after the deployment has been inserted and the cloud resources are all available. This will always include calling [`levels.write_start_info()`](http://thunder-ctf.cloud/pydocs/framework/levels.html#framework.levels.write_start_info) to print and save the starting instructions of the level.

# Implementation in thunder/a1openbucket
The setup in `thunder/a1openbucket` uses the Cloud Storage client API to upload a file called `secret.txt` to the bucket that was created in the deployment. It also prints and saves the starting instructions of the level.
#### core/levels/thunder/a1openbucket/a1openbucket.py
```python
    # --------------Level Setup-------------
    print("Level setup started for: " + LEVEL_PATH)
    # Insert secret into bucket
    storage_client = storage.Client()
    bucket = storage_client.get_bucket(bucket_name)
    secret_blob = storage.Blob('secret.txt', bucket)
    secret = levels.make_secret(LEVEL_PATH)
    secret_blob.upload_from_string(secret)
    
    # Print complete message and print/save start info
    print(f'Level creation complete for: {LEVEL_PATH}\n'
          f'Instruction for the level can be accessed at thunder-ctf.cloud/levels/{LEVEL_PATH}.html')
    start_message = f'The secret for this level can be found in the Google Cloud Storage (GCS) bucket {bucket_name}'
    levels.write_start_info(LEVEL_PATH, start_message)
    # --------------------------------------
```

# Using cloudhelpers
The Thunder CTF framework provides many useful functions for accessing and modifying cloud resources in its `framework.cloudhelpers` package. The documentation is on the [Thunder CTF website](http://thunder-ctf.cloud/pydocs/framework/cloudhelpers/index.html).

# Using APIs to access cloud resources
A full list of APIs can be found on [Google's documentation](https://cloud.google.com/apis/docs/overview).
## Client APIs
Some cloud services have client APIs that integrate directly in python. This includes Google Cloud Storage, as shown in the example above. 
## Using the API python client library
For services without a client library, you can use the google-api-python-client library, which provides easier use of the Google Cloud REST APIs.
To use this library, you will need to build an API object for the specific service you want to access. To do so, you need to specify the name of the API and the version. For instance, if you want to use the [Compute Engine API v1](https://cloud.google.com/compute/docs/reference/rest/v1/), you would run the following:
```python
import google.auth
from googleapiclient import discovery

credentials, project_id = google.auth.default()
compute_api = discovery.build(
    'compute_api', 'v1', credentials=credentials)
```
Then, if you want to list the instances on the project using the compute.instances.list function, which, as described by the [documentation](https://cloud.google.com/compute/docs/reference/rest/v1/instances/list) requires two parameters: `project` and `zone`.
```python
response = compute_api.instances().list(project=project_id, zone='us-west1-b')
```