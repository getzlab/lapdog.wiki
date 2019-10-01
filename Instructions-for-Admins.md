# Initialization

Each FireCloud namespace will need to be individually initialized to enable the Lapdog Engine for that namespace. The initialization is a one-time operation which will create a new Google Cloud Project to act as the Lapdog Engine for that namespace. The user which runs the initialization step will have Owner access to the project, and is responsible for applying patches (see below) or granting permissions to other users to apply patches.

To initialize a namespace, you need to pieces of information:
1. The FireCloud namespace
2. The google billing account ID which will be billed for all Lapdog usage

## Billing Account

Billing accounts which you have access to will be listed on the [main billing page](https://console.cloud.google.com/billing). Alternatively, you can view the list of projects you have access to and the billing account they are linked to from the [billing projects page](https://console.cloud.google.com/billing/projects).

In either page, you should identify the billing account you want and copy the `Billing account ID`. You can also click on the name of the account which will display a page like below.



![Billing Account](https://storage.googleapis.com/cga-aarong-resources/public/http/Lapdog_billing.png)

## Initializing the project

### Using the CLI (easiest)
1. Run `lapdog initialize-project`
2. When prompted, enter the FireCloud namespace, Billing account ID, and your google account email

### Using the Python Module
1. Run `lapdog.Gateway.initialize_lapdog_for_project(billing_account_id, firecloud_namespace)`

The process can take up to 10 minutes regardless of the method used. Lapdog handles a variety of errors during this process, so as long as Lapdog does not crash, it's safe to ignore any error messages. If you do encounter a fatal error which halts the process, please report it to the [Lapdog Isuses Page](https://github.com/broadinstitute/lapdog/issues). Once the problem is resolved, it's safe to re-run the initialization. Lapdog will skip over steps which have been completed successfully.

You will have Owner access to the project, so consider any changes you make carefully. Lapdog has a built-in patching system which will allow you to automatically deploy updates to the project. Beyond patches and quotas, any changes you make to the project are not supported and may prevent the Lapdog Engine from functioning. Take extreme caution when making any changes to Functions, Cryptographic Keys, or IAM Policies.

# Adding other Administrators

By default only the user who initialized the project with `lapdog initialize-project` will have administrator access. Administrators are responsible for occasional maintenance on Lapdog projects (see the rest of this document). To grant administrator access to other users, you must add them as an `Engine_Admin` of the lapdog project.

**Note:** The custom `Engine_Admin` role was added with lapdog 0.16.4. If the role is not defined in your Engine
simply run the `lapdog apply-patch` command to setup the role and apply any other updates

1. Navigate to the [Google Cloud Console IAM page](https://console.cloud.google.com/iam-admin/iam)
2. Using the drop-down menu at the top, change to the Lapdog project for this namespace
    * In the modal window that pops up to change projects, if you do not see the project you're looking for, you may have to switch to the `ALL` tab to find it
    * The Lapdog project will start with `ld-` followed by the first few characters of the namespace
3. Select `Add` at the top of the screen to add permissions to a new user

|   |
|---|
|![add role](https://storage.googleapis.com/cga-aarong-resources/public/http/Lapdog_select_add.png)|

4. Enter the user's email, and then scroll down to the `Custom` group and select `Engine_Admin`

|   |
|---|
|![select editor](https://storage.googleapis.com/cga-aarong-resources/public/http/Lapdog_editor_custom.png)|

5. Click `Save`

**Warning:** The custom `Engine_Admin` role is recommended, because it only grants the user the required
permissions to patch the engine, without allowing them full access to the project

# Quotas

Each Google Cloud Project has a set of quotas which limit the usage of the project. These quotas are set by Google to prevent projects from accidentally using more resources than intended (and paying for it) or from interfering with the resources available to other Google Cloud customers. You may find it useful to increase the following quotas:

* Compute Engine CPUs: The maximum number of non-preemptible CPUs you can have running at one time in any given region. By default, Lapdog operates in `us-central1`
* Compute Engine Preemptible CPUs: The maximum number of preemptible CPUs you can have running at one time in any given region. By default, Lapdog operates in `us-central1
* Compute Engine In-use IP addresses: As of update 0.14.0, the Lapdog **UI** does not assign IP addresses. To avoid this quota in python, pass `private=True` to `lapdog.WorkspaceManager.execute`. 

Google generally does not increase quotas until you have hit at least 75% usage in the last seven days. You can view and increase quotas through the [Quota monitoring page](https://console.cloud.google.com/iam-admin/quotas)

# Compute Regions

As an administrator, you are in control of which [GCP Regions](https://cloud.google.com/compute/docs/regions-zones/) are available for your users. By default, Lapdog only uses `us-central1`.

## Reasons to enable additional regions
* Having more regions enabled allows your users to spread the compute load for your namespace
* Some GCP resources (such as certain CPU platforms or GPU models) are only available in select regions
* Cheeper to run jobs in the same region as your data (for data hosted in regional buckets)

## Changing available regions

The only way to change the available regions is using the python module:
1. Import lapdog
2. Create a Gateway object for the namespace
3. Assign a new list of compute regions to the gateway

#### Example
Setting the list of allowed regions to `us-central1` and `us-east4` for namespace `some-firecloud-namespace`

```python
import lapdog
gateway = lapdog.Gateway('some-firecloud-namespace')
gateway.compute_regions = ['us-central1', 'us-east4']
```

### Checking list of available regions

* [Python] Check the value of `lapdog.Gateway(namespace).compute_regions` or `lapdog.WorkspaceManager(namespace, workspace).gateway.compute_regions`
* [UI] Check the regions listed in the advanced options when submitting a job for any workspace in this namespace

# Patches

As an administrator, you may need to run occasional updates to your Lapdog Engine

Lapdog Engines have a set of Google Cloud Functions which provide the API for Lapdog Clients. Each cloud function serves one task, such as creating submissions or registering new users. However, as Lapdog is updated, the cloud functions may also need to be updated.

As your users update their lapdog clients, they may encounter errors about the API version of your Engine. This means that their updated version of lapdog is looking for a version of one of the cloud functions that hasn't been deployed to your Engine. Lapdog uses it's patching system to simplify updates to existing functions. As an admin, you will need to deploy each patch to your Engine so that your users can continue to use Lapdog as it's updated.

## Patch Contents

When a new version of Lapdog is released which changes one of the cloud endpoints, a new patch will be built. Each patch will contain the updated code for any modified cloud functions, and may also contain things like updated permissions for roles, or new service account definitions. Generally, patches are backwards compatible, and will retain older versions of the cloud functions so that older lapdog clients can continue to function. However, if a patch contains security updates, it may be necessary to remove older, less secure versions of the functions, in which case the patch may also delete those versions.

## Patching Process

**Note:** In version 0.18.0, Lapdog introduced an automatic update system. Make sure to patch your namespaces
to version 0.18.0 so they receive the latest updates

To apply a new patch, simply update to the latest version of lapdog, then run `lapdog apply-patch {namespace}` where `{namespace}` is the Firecloud Namespace for the Engine that needs to be patched. If the patch is backwards incompatible (deletes insecure functions), you will be prompted for confirmation before any of the incompatible changes are made.

In the event that an error occurs when patching, simply wait a few minutes and try the function again. Patches are entirely safe to redeploy. If the problem persists after re-trying, please open an issue.

Example:
```
$ lapdog apply-patch broad-firecloud-gtex
```

## Accessing logs

In Lapdog version 0.18.6, API logs were introduced. Cloud functions and Cromwell instances push logs to Stackdriver which can be accessed by an administrator.  To access the logs, visit the [Stackdriver Log Viewer](https://console.cloud.google.com/logs/viewer). This page displays logs from many Google Cloud services.

### API Function logs

These logs are written by all functions forming the cloud API of Lapdog. Logs include any unhandled errors, IP and other information from each request, as well as when any actions are taken by the function. To view the API logs for your project, follow the instructions below:

1. Make sure that your Lapdog engine project is selected in the project selection box in the top blue navigation bar, just left of the search box
2. Click on the small triangle in the log filter box, slightly above the main log display
3. Click "Convert to advanced filter"
4. Clear all text in the search box
5. Enter `logName = "projects/{project id}/logs/lapdog-api-logging%2Fcloud-functions"`, where `{project id}` id the is of the selected project
6. Click "Submit Filter"

Log entries with the message "Initialized logging with request" mark the start of a new API invocation, and will contain the request headers, payload, and requester IP used to make the API request.

You can also find the API logs in the basic mode by selecting "Cloud Function" in the left dropdown, then select either a specific function or "All function_name". Then from the "All Logs" dropdown, select `lapdog-api-logging/cloud-functions`

### Cromwell Logs

These logs are written by the Cromwell VM for a given submission. They contain submission data, unhandled exceptions, as well as metadata regarding each batch of workflows as they are launched. To view the Cromwell logs for your project, follow the instructions below:

1. Make sure that your Lapdog engine project is selected in the project selection box in the top blue navigation bar, just left of the search box
2. Click on the small triangle in the log filter box, slightly above the main log display
3. Click "Convert to advanced filter"
4. Clear all text in the search box
5. Enter `logName = "projects/{project id}/logs/lapdog-api-logging%2Fcromwell"`, where `{project id}` is the id of the selected project
6. Click "Submit Filter"

Log entries with the message "Cromwell Logging started" mark the start of a new submission, when Stackdriver logging first begins for the submission. The full Cromwell logs for each submission are saved in the workspace bucket, within the submission's folder.

### Combined logs

You can view the combined Lapdog logs for a specific project by using the following filter:
```
logName : "projects/{project id}/logs/lapdog-api-logging"
```