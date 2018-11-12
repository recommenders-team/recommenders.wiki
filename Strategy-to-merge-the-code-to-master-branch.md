Here we detail what is the strategy to merge code to the master branch:

1) In staging branch, we should generally put features of the current [milestone](https://github.com/Microsoft/Recommenders/milestone/1).
2) We merge from staging to master after a customer/user has reviewed the repo, we have made changes based on the feedback and all the tests are passing.
3) Except in rare cases, we should only merge to master from staging. 
4) If a developer starts working on a new feature that is not in the current milestone, it should work on an independent branch and not merge to staging. After the current milestone is finished and merged to master, the developer can start merging the new feature to staging.
5) We will create a tag and a stale branch every time after (2) completes
