# My Salesforce Project

An empty Salesforce DX (SFDX) project structure, ready for source-tracked development.

## Structure

```
force-app/main/default/   → all metadata (classes, triggers, lwc, objects, etc.)
manifest/package.xml      → metadata manifest for retrieve/deploy
config/                   → scratch org definition
scripts/                  → apex and SOQL helper scripts
```

## Getting started

1. Install the Salesforce CLI: https://developer.salesforce.com/tools/salesforcecli
2. Authenticate to your org:
   ```
   sf org login web -a myOrgAlias
   ```
3. Create a scratch org (optional):
   ```
   sf org create scratch -f config/project-scratch-def.json -a myScratchOrg
   ```
4. Push/deploy source:
   ```
   sf project deploy start
   ```
5. Retrieve metadata from an org:
   ```
   sf project retrieve start -x manifest/package.xml
   ```

## Folder notes

- `.gitkeep` files are placeholders so Git tracks otherwise-empty folders. They can be deleted once real metadata is added to a folder.
- `.forceignore` controls what's excluded from retrieve/deploy operations.
