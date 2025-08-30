# [Repositories, workspaces, packages, and targets](https://bazel.build/concepts/build-ref)
## Repos
* Repos - directory w/ MODULE.bazel, REPO.bazel
* main repo - repo where current bazel command is being run.
## Workspace
* This is some environment shared by bazel commands.
* contains main repo and all set? external repos
## Package
* collection of related files and instructions on how they can be used to
  produced output artifacts
* A package contains targets.
## Target
* two main kinds: files & rules.
    * Files of two kinds: source files, generated files.

### Rules
Each rule instance specifies the relationship between a set of input and a set of output files. The inputs to a rule may be source files, but they also may be the outputs of other rules.

They are the way to chain input and outputs together. Outputs will only be created in the rule's package.

## Package Group
Groupings to control access to packages.
# [Labels](https://bazel.build/concepts/labels)
label are identifiers for targets: `@@myrepo//my/app/main:app_binary`
* The double @@ means it is a canonical repo name which is unique within the
  workspace. 
## Canonical repo name
* Each repo has a single canonical name.
* The main repo has the empty string as the canonical name.
## Apparant repo names
