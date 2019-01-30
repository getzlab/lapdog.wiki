# Resources

Each Lapdog Engine is a Google Cloud Project with a number of resources allocated.

## Per-Engine

The following resources are allocated once, when the Engine is initialized:

* 7 Cloud Functions: Serve as the web API to interact with the Engine
* 2 Service Accounts: Divide the permissions and responsibility of the Engine between two service accounts
* 1 Cryptographic Signing Key: Used to sign and verify data on behalf of the Engine. Allows Engine to detect and prevent abuse
* 4 IAM Roles: Allow Engine to delegate permissions to its service accounts and users
* 1 Storage Bucket: For securely storing project metadata

## Per-User

The following resources are allocated when a user registers with the Engine:

* 1 Service Account: Allows the Engine to access data on behalf of the user

## Per-Submission

The following resources are allocated when a user submits a new job. These resources are freed when the job completes.

* 1 Compute Engine Instance: Runs a Cromwell Server to start and manage worker instances
* Additional Compute Engine Instances: Started by the Cromwell Server if necessary