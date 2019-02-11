# Operator Cache

Every Workspace Manager (`lapdog.WorkspaceManager`) maintains a cache layer between local resources and FireCloud. This cache, the "operator" is enabled for most calls to FireCloud, such as getting and updating entity metadata, methods, and configurations.

## Offline Mode

By default, the operator runs in "Online Mode", where all requested data is fetched live from FireCloud and all local changes to data are pushed out to FireCloud. However, an operator may switch to "Offline Mode" in any of the following conditions:

* The FireCloud API returns an unhandled error condition
* The FireCloud API takes too long to return any data:
    * 5 seconds if the requested data is already cached, but may be out of date
    * 30 seconds otherwise
* The user manually switches to offline mode with `lapdog.WorkspaceManager.operator.go_offline`

While in offline mode, the operator will attempt to resynchronize once per minute. This will attempt to push changes out to FireCloud but will not actually switch the workspace back online.

To switch back into online mode, you must call `lapdog.WorkspaceManager.sync()`