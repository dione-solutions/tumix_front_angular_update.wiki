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

## ngx-sortablejs

[[/images/v16_2.png]]

### Solutions
- update to compatible dependency (npm i ngx-sortablejs-v16)


## AgmCoreModule

[[/images/v16_3.png]]

### Impacted Components

- tc-cargo-register-place.component
- tc-driver-dynamic-info.component

### Solutions
- this is just an initial analisys: it seems the alternatives would lead to some code refactoring since it's necessary a lib change. In this case, we might need some more work to update to some another "google maps" libs.

## Number(...) === NaN

[[/images/v16_4.png]]

### Solutions
- adjust condition! Example: isNan(...)
- reference: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN
