These are the validation results performed on Jun 8 on all 
[angular/angular.js](https://github.com/angular/angular.js)'s 
6816 commits.

Summary:
- 4575/6816 valid/total (with warnings: 248)
- 68% success rate and 4% warnings

Command used:

```sh
node bin/validate github -c test/resources/angular --extra-config '{"references": {"alwaysCheck": "never"}}' angular/angular.js -t <token> -l 7000 1>angular-valid.txt 2>angular-invalid.txt
```

- [Valid Commits](https://gist.githubusercontent.com/clns/d23ad83fbfe697c439d7/raw/angular-valid.txt)
- [Invalid Commits](https://gist.githubusercontent.com/clns/d23ad83fbfe697c439d7/raw/f323a39803cae4de87dab65c1930e333d4c02a94/angular-invalid.txt)