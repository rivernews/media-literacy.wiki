First of all you need a version manager. [tfenv](https://github.com/tfutils/tfenv) seems a good one.

```sh
brew install tfenv
tfenv install 1.0.2 # the first version that supports M1, see https://discuss.hashicorp.com/t/mac-m1-terraform-versions-missing-from-repo/35677
tfenv use 1.0.2
```

A couple other useful command

```sh
tfenv list-remote # for all official release versions
tfenv list # local machine
```