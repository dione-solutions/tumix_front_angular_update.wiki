# Updates to version 15

## References:
https://angular.dev/update-guide?v=14.0-15.0&l=2

Commands:

```
ng update @angular/core@15 @angular/cli@15 --force
```

# Identified Errors

## Deprecated parameter:
[[/images/v15_1.png]]

### Solutions
- To just make it work, we might remove it from the code. It's not sure yet if there's any possible side effect for that.

**From**:

[[/images/v15_solution_2.png]]

**To**:

[[/images/v15_solution_1.png]]

## Import errors:
[[/images/v15_2.png]]

### Solutions
- Update the imports to remove the `~` particle. Example:

**From**:
```
@import '~src/styles/_variables.scss';
```

**To**:
```
@import 'src/styles/_variables.scss';
```