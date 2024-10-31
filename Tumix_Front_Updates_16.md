# Updates to version 16

## References:
https://angular.dev/update-guide?v=15.0-16.0&l=2

Commands:

```
ng update @angular/core@16 @angular/cli@16 --force
```

Obs.: From here on, it's necessary to update node.js to minimum version v16.13

# Automatic Updates:
When running the update command, some updates were made automatically. The following files were updated.

[[/images/v16_automatic_changes.png]]

The code changes are exemplified below:

[[/images/v16_automatic_changes_ex.png]]

# Identified Errors

## NgModule entryComponents

[[/images/v16_1.png]]

### Solutions
- remove the entryComponents parameter

## SortablejsModule

[[/images/v16_2.png]]