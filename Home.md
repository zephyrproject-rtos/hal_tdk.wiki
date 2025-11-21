# Welcome to the hal_tdk wiki!

## Contributing guide

This repository is a synced fork of `upstream` https://github.com/tdk-invn-oss/zephyr.hal_tdk `main` branch, so that there is a 1:1 commit match with `upstream` repository.

Please submit any pull requests to https://github.com/tdk-invn-oss/zephyr.hal_tdk

Under no circumstances should this `fork:main` branch be diverged from its `upstream:main` branch. In that case, the branch will be brought back to track the upstream discarding the diverging commits.

<img width="1137" height="520" alt="image" src="https://github.com/user-attachments/assets/0dc19871-ca38-4c7f-a8d4-f9136ab3f020" />

## Emergency patch

In case of **extreme urgency** for a patch, if the maintainer is not available, you can push a new zephyr_<isodate> branch to this repository, and create a PR targeting that zephyr branch with a hotfix. Before merging that PR, you should test it using Zephyr's CI by creating a PR in Zephyr which points to that PR.
