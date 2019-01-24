As an administrator, you may need to run occasional updates to your Lapdog Engine

# Patches

Lapdog Engines have a set of Google Cloud Functions which provide the API for Lapdog Clients. Each cloud function serves one task, such as creating submissions or registering new users. However, as Lapdog is updated, the cloud functions may also need to be updated.

As your users update their lapdog clients, they may encounter errors about the API version of your Engine. This means that their updated version of lapdog is looking for a version of one of the cloud functions that hasn't been deployed to your Engine. Lapdog uses it's patching system to simplify updates to existing functions. As an admin, you will need to deploy each patch to your Engine so that your users can continue to use Lapdog as it's updated.

## Patch Contents

When a new version of Lapdog is released which changes one of the cloud endpoints, a new patch will be built. Each patch will contain the updated code for any modified cloud functions, and may also contain things like updated permissions for roles, or new service account definitions. Generally, patches are backwards compatible, and will retain older versions of the cloud functions so that older lapdog clients can continue to function. However, if a patch contains security updates, it may be necessary to remove older, less secure versions of the functions, in which case the patch may also delete those versions.

## Patching Process

To apply a new patch, simply update to the latest version of lapdog, then run `lapdog admin-apply-patch {namespace}` where `{namespace}` is the Firecloud Namespace for the Engine that needs to be patched. If the patch is backwards incompatible (deletes insecure functions), you will be prompted for confirmation before any changes are made.

In the event that an error occurs when patching, simply wait a few minutes and try the function again. Patches are entirely safe to redeploy. If the problem persists after re-trying, please open an issue