## Merging to master

Here we detail what is the strategy to merge code to the master branch:

1) In staging branch, we should generally put features of the current [milestone](https://github.com/Microsoft/Recommenders/milestone/1).
2) We merge from staging to master after a customer/user has reviewed the repo, we have made changes based on the feedback and all the tests are passing.
3) Except in rare cases, we should only merge to master from staging. 
4) If a developer starts working on a new feature that is not in the current milestone, it should work on an independent branch and not merge to staging. After the current milestone is finished and merged to master, the developer can start merging the new feature to staging.
5) We will create a tag and a stale branch every time after (2) completes

## Creating a Release
The process of creating a release in the Recommenders repo has the following steps:
1) Change the version number, that can be found in [reco_utils/\_\_init\_\_.py](https://github.com/Microsoft/Recommenders/blob/master/reco_utils/__init__.py).
2) Create a [tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging). A tag is just an annotated pointer to a commit. For creating a tag we can do:
```
git tag -a 0.1.0 -m "Recommenders version 0.1.0: first release"
git push origin 0.1.0
```
3) Create a [release](https://help.github.com/articles/creating-releases/). A release is how GitHub shows tags to users, in other words, it is the way to ship a project version to our users. To create a release:
* In the [Recommenders repo](https://github.com/Microsoft/Recommenders), go to releases. 
* Click on Draft a new release.
* Select the tag you just created. 
* Type a title and description that describes your release. 
* Press publish release
4) Create a new branch with the name of the version and push it to the repo. This is going to be a stale branch. 
