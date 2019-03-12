## Guideline

- Always keep your `feature` branch up to date with `master`. Rebase is your friend.
- It is your responsibility to update your feature status to teammates.

## Workflow

You are about to work on a new feature, let's say, creating a new `Post` model.

```sh
# Alwasy make sure your `master` branch is up to date with remote
$ git pull

# Check out to a new feature branch, let's name it 'feature/add-post-model' or whatever make sense to you
$ git checkout -b feature/add-post-model

# Then do your things...

# Let's say your change is working and has been tested (maybe)
# Stash those files and commit your change
$ git add <...filenames...>
$ git commit -m 'someting meanningful'

# Before you push your new local branch and create a Pull Request (PR)
# You have to make sure there is no conflict with master
$ git fetch # This will fetch the change from remote without merging them
$ git rebase master
# In the case of any conflict shows up, resolve them manually
$ git add <conflicted_files> # stash them
$ git rebase --continue

# Now you are ready to push!
$ git push origin feature/add-post-model
# If you have published your branch prior to the rebase, also there was a conflict
# you need to do a `force push`
$ git push origin feature/add-post-model --force

## Then go Github and create a new PR
```