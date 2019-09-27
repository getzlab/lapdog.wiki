# Automatic Updates

There are currently **9** namespaces which are too outdated to receive automatic updates

In release version 0.18.0, Lapdog introduced an automatic update system which allows Lapdog Engine projects to be updated to the latest version automatically. Prior to this change, these projects had to be updated manually by the project owners.

However, the patch for 0.18.0 still had to be applied manually to install the automatic update components to the project. Additionally, the automatic update system is based on a push service -- projects are informed of an update and they each download and apply it. Because of this, projects may miss out on updates if an automatic update event is pushed before the project was updated to 0.18.0. To minimize this impact and to encourage projects to be updated, an update release schedule is followed for each Lapdog release which includes API changes:

* 24 hours before an update:
    * An orange warning banner will be added to the Lapdog UI that an update is coming, and will include the number of projects which remain outdated
* When the update is released:
    * The warning banner will be upgraded to critical (red). Alert text will also appear when Lapdog is used in the terminal
    * The update will be pushed to all projects capable of receiving automatic updates
* On the 1st, 2nd, and 3rd days after the update:
    * The update will be pushed again **iff** there are any new projects capable of receiving the update
* 1 week after the update:
    * The alert banner will be removed. Warnings will continue to show when interacting with outdated namespaces
    * The update will be pushed again **iff** there are any new projects capable of receiving the update

## Wall of shame:

When the number of outdated namespaces drops to 5, a permanent warning banner will be added to Lapdog calling out those namespaces.

## Lapdog Release:

When Lapdog shifts into full release (1.0.0), the Lapdog Master Switch will begin rejecting outdated projects. This means that projects which were never brought up to 0.18.0 to receive automatic updates will fully cease to function. An alert banner will be added to Lapdog at least 2 weeks prior to the full release to give project owners time to update

## Updating your namespace

If you are the owner of a Lapdog Engine project for a namespace, make sure you have updated your local Lapdog client to at least 0.18.0, then you can follow [these instructions](https://github.com/broadinstitute/lapdog/wiki/Instructions-for-Admins#patches) to apply the update to your project