# Updates to version 18

## References:
https://angular.dev/update-guide?v=17.0-18.0&l=2

Commands:

```
ng update @angular/core@18 @angular/cli@18 --force
```

Obs.: From here on, it's necessary to update node.js to minimum version v18.19

# Automatic Updates:
When running the update command, some updates were made automatically. The following files were updated.

[[/images/v18_automatic_changes.png]]

These updates refer mainly to `@angular/common/http` module.

# Identified Errors

## HttpClientModule

[[/images/v18_1.png]]

The automatic updates changed the HttpClientModule, but there was a remaining error on `share.module` file

### Solutions

- just to force it to run, it was tested to comment the module. But it's still necessary to test some other change.