## Merging to master branch from staging

Here we detail what is the strategy to merge code to master branch from our development branch, staging:

* Each small piece of work is called a [milestone](https://github.com/Microsoft/Recommenders/milestones), which can be composed by one or several PRs. An example of a milestone is a new algorithm or a new utility function.
* When a milestone is finished, which should include having tests and updating the documentation, we do a PR to master.
* After a group of milestones are finished, we consider to do a release. The releases are tracked and planned on this [board](https://github.com/Microsoft/Recommenders/projects).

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
