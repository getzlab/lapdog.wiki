# Frequently Asked Questions

This FAQ is intended for users of the UI, however, some questions may be marked as specifically belonging to the module or CLI.

## I can't execute any jobs

If you're unable to execute any jobs, this is most often due to the Lapdog Engine not being initialized for a given namespace.

### Signs that Lapdog is not initialized for the current namespace
* [UI] When viewing a workspace, the `EXECUTE NEW JOB` button is greyed out, and displays "Lapdog is not initialized for this namespace" when moused over
* [UI] When viewing a workspace, the `Execution Status` reads "Not Ready. Contact Namespace Admin"
* [UI] When viewing a workspace, a popup opens which reads "Lapdog is not initialized for this namespace. Please contact an administrator"
* [Python] When creating a `WorkspaceManager` you receive the warning: "Gateway does not exist"
* [Python] When using a `WorkspaceManager` you see a message: "Lapdog Engine Project ld-{engine id} for namespace {namespace} does not support api version frozen"
* [CLI] When executing a job, the command crashes with the error "The project api for ld-{engine id} does not support submit version {version}. Please contact the namespace admin"

#### Solution for Uninitialized Engine

Lapdog requires a new Google Project to be created for each Firecloud Namespace. These projects are called "Engines". A Lapdog Engine manages job execution for all workspaces under that namespace. Only an administrator with access to the underlying Google Billing Account can perform the one-time initialization for a Lapdog Engine. Contact the administrator and ask them to run one of the following solutions:
* [CLI] `lapdog initialize-project`
* [Python] `lapdog.gateway.Gateway.initialize_lapdog_for_project(billing_account_id, firecloud_namespace)`