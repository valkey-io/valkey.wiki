### Major/minor release
TBD

### New patch release

1. Merge all commits from the corresponding project. Example [7.2](https://github.com/orgs/valkey-io/projects/1).
2. Submit a new PR that updates the [version.h](https://github.com/valkey-io/valkey/blob/unstable/src/version.h) file along with updating the [release notes](https://github.com/valkey-io/valkey/blob/7.2/00-RELEASENOTES).
3. Push a new tag on the specific commit. This is the point of no return as we should never delete a tag. The tag should be of the form "major.minor.patch" like "7.2.5".
  1. To make a local tag, run `git tag 7.2.5 7.2`. "7.2.5" is the name of the tag, "7.2" is the name of branch. This is local. 
  2. To push the tag to remote `git push origin tag <tag_name>`
4. Cut a release here: https://github.com/valkey-io/valkey/releases/new. It should be based off of the target branch, e.g. "7.2", and the tag "7.2.5". 
5. Update the container registry - https://github.com/valkey-io/valkey-container
  1. This should theoretically be automated by kicking off a workflow based off the main project repo. It has not worked consistently though.