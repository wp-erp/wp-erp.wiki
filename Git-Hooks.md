Git hooks are scripts that Git executes before or after events such as: commit, push, and receive. Git hooks are a built-in feature - no need to download anything. Git hooks are run locally.

### Installing a Hook
The hooks are all stored in the hooks subdirectory of the Git directory. In most projects, that’s `.git/hooks`. To enable a hook script, put a file in the hooks subdirectory of your .git directory that is named appropriately (without any extension) and is executable. From that point forward, it should be called. For more details and list of available git hooks visit [Git Hooks](http://githooks.com/).

### post-merge
Executes after every `git pull` command
```
#!/bin/sh

# run composer after every pull 
exec composer dump -o
```
