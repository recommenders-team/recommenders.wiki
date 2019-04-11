## Merging to master

Here we detail what is the strategy to merge code to the master branch:

1) In staging branch, we should generally put features of the current [milestone](https://github.com/Microsoft/Recommenders/milestone/1).
2) We merge from staging to master after a customer/user has reviewed the repo, and then we have made changes based on the feedback and all the tests are passed.
3) Except for rare cases, we should only merge from staging to master. 
4) If a developer starts working on a new feature that is not in the current milestone, he/she should work on an independent branch. Codes in the developer's own branch will not be merged to staging in the current milestone. After the current milestone is finished and merged to master, the developer can start merging the new feature to staging.
5) We will create a tag and a stale branch every time after (2) completes

## Creating a Release
The release is a stable version of the codes in the repository.

The process of creating a release in the Recommenders repository has the following steps:
1) Change the version number - this can be found in [reco_utils/\_\_init\_\_.py](https://github.com/Microsoft/Recommenders/blob/master/reco_utils/__init__.py).
2) Create a [tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging). A tag is just an annotated pointer to a commit. For creating a tag we can do:
```
git tag -a 2019.02 -m "Recommenders version 2019.02: 6 new algos, new utilities, bug fixes and more"
git push origin 2019.02
```
3) Create a [release](https://help.github.com/articles/creating-releases/). A release is how GitHub shows tags to users. In other words, it is the way to ship a stable version to our users. To create a release:
* In the [Recommenders repo](https://github.com/Microsoft/Recommenders), go to releases. 
* Click on Draft a new release.
* Select the tag you just created. 
* Type a title and description that describes your release. 
* Press publish release
4) Create a new branch with the name of the version and push it to the repo. This is going to be a stale branch. 
