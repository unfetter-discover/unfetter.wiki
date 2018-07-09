This is a checklist of actions that need to be taken when upgrading Unfetter from one version from the previous release.  These checklists assume that UAC is configured for Unfetter.

0.3.8

1. Rerun the `unfetter-store/unfetter-utils/api_configuration_tool.py` script - The file structure and locations have changed, and a configuration for the UI has been added
2. In a MongoDB shell, run the following command: `db.getCollection('user').dropIndexes()`.  We have modified the indexes in the `user` collection
3. In a MongoDB shell, run the following command: `db.getCollection('stix').dropIndexes()`.  We have modified the indexes in the `stix` collection