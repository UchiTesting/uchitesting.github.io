Pro Tips
========

## Aliases

A few aliases I like

```
alias glo='git log --oneline'
alias gg='git log --graph --pretty="%C(yellow) %h %C(blue)%ad %C(red) %s " --date=human'
```

## Dealing with code

### Stash

> **TODO** Try them out + maybe add example snippets

To be checked later
`git stash list` : Displays a list of available stashes
`git apply stash@{6} ` : Applies a numbered stash
`git stash --save 'save message'` : Allows to set the stash message. Handy when you want to get a better message then what VS does by default.
`git stash --save 'save message' Directory/To/File.extension` : Allows to set the stash message for a specific file
`git stash -m "Stash message" -- Directory/To/File.extension` : Stash a specific file with message alternative
`git stash show -p`
`git stash show -p --color=never > /Destination/Folder/File.patch` : Create a patch out of a stash
`git stash show -p stash@{0}` : Displays stash 0 content
`git stash show stash@{0}`: Check what is the diff compared to above

### Getting back an older version of a file

Overall 2 methods (I know of)

#### Patch

##### Straightforward method

`git show {revision_sha} -- {path_to_file}`
`git show {revision_sha} > {path_to_file}`

Produces a patch. I.e. the output a git diff would have.

##### Specific method

`git format-patch -n -o {output_folder}` with `n` the number of commits to take in the patch. Can be superior to actually available commits. Then, anything above is ignored.

###### Applying th patch

`git am {path_to_file}`

> <span style="color:dodgerblue;border-radius:50%;border:solid 2px">&nbsp;&nbsp;ℹ&nbsp;&nbsp;</span> When applying the patch, there may be messages about trailing white-spaces. As long as the message ends with "Applying", that's not an actual error.

> **TODO** Display a snippet as example

> <span style="color:yellow;border-radius:50%;border:solid 2px">&nbsp;&nbsp;⚠&nbsp;&nbsp;</span> In case of error when merging, do as usual. Edit files to resolve them, then type `git am --continue`

## Dealing with commits

### Amend

Amending allows mainly to fix the last commit message

`git commit --amend`

It will open a text editor to edit the new commit message.

`git commit --amend -m "My new commit message"`

Option `-m` allows to edit the message to apply from CLI.

> ⚠ it rewrites history so be sure to force push later to remote.

### Interactive rebase

> **TODO** write this section. Focus on fixup, squash, reword. Leave the rest for a later time.

### Stating

#### remove all files from staging

`git reset`
`git restore --staged .`

#### remove a file from staging

`git reset {path_to_file}`
`git reset HEAD {path_to_file}`
`git restore --staged {path_to_file}`
`git rm {path_to_file} --cached`

### Tagging

#### List tags

`git tag`

#### label tags

`git tag {tag_label} [revision_sha]`
`git tag -a {tag_label} -m "{tag_comment}" [revision_sha]`

#### Pushing tags

Tags needs to be pushed manually to remote

`git push origin {tag_label}`

To push every available tag. Not advised because it may push personal/not conforming tags which may become difficult to clean afterwards.

`git push --tags`

## Dealing with branches

### Maintaing branches

#### Deletetion

Branches deleted on the remote (after a merge request, manually deleted, ...) can be pruned in different manners

`git fetch --prune`, `git pull --prune` or `git remote prune origin`

They differ in the output they provide, yet basically gets to the same result.
The references to remote branches will be removed.
However local branches remain. We need an extra step to clean the local branches that once had a remote.

`git branch -vv | awk '/: gone]/{print $1}' | xargs -r git branch -d`

A dry run can be obtained by simply not piping to `xargs`.

If the branch never had a remote then simply delete the branch using `-D` switch on `git branch`.
`-d` would check if the remote got merged and will display a message warning about it.

`git branch -D my-safe-to-delete-branch`

### Getting intel about branches

#### Log

Displays the history of a branch

##### Lookup into a commit

`git log -S 'StringTobeSearched' --source --all`

#### Diff

Observe differences between 2 objects

`git diff {commit}` : Displays the changes in a commit
`git diff --[staged|cached]` : Display changes in staging area
`git diff HEAD` : Disply changes in the working area (not staged)

##### Diff between 2 folders

`git --no-pager diff --no-index path1 path2`
The `--no-index` allows doing such comparison outside of any repository. Any folder on the filesystem could be compared.

#### Displaying a commit

`git show {revision_sha}` Displays the commit diffs for every files
`git show {revision_sha}:{path_to_file}` : Same but focusing on a file

#### Knowing the branch origin

##### Using reflog

Many possibilities but one that is straight to the point is `git reflog`.
It usually states the origin branch to some given branch

```bash
$ git reflog lib-wip
0af639c (HEAD -> lib-wip, origin/lib-wip) lib-wip@{0}: commit: Add test to check amount formatting against invariant culture
682587a (lib-dev) lib-wip@{1}: branch: Created from lib-dev
```

There are other ways to investigate such matter but I'm currently still investig the available investigation tools. Stay tuned. ;) (Upcoming commit in XXII century)

##### Searching branches having a commit

Some times we may want to lookup the origin by commit

`git branch --contains {revision_sha}`