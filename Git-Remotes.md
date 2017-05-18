# Git Remotes

## Why?

If you need to work with multiple repositories for a particular project you will need multiple remotes. This gives us the power to track changes between two separate repositories the same as branches. 

## Setup
1. `git remote add {name} {remote-url}`
   * Name is a shorthand for the remote url
2. `git fetch {name}` 
   * This will fetch all branches from remote
3. `git checkout --track {remote-name}/{remote-branch}`
4. remotes that have the same name
   * `git checkout --track -b {new-branch-name} {remote-name}/{remote-branch}
   * `git branch -u {remote-name}/{remote-branch}`

That's it. You can treat the remote branch the same as any origin branches. Merge changes between them and push!

## Setup Visual Studio
1. Open Team Explorer
2. Clone the repo
3. Select the repo
4. Select Settings
5. Under Remotes, select add
   * Name: {name}
   * Fetch: {remote-url}
   * Push: {remote-url}
6. Select home icon from Team Explorer
7. Select Branches
8. Under Remotes, select the remote name
9. Under Remotes Name, select the desired branch
10. Right click, select "New Local Branch From..."
11. Create Branch, everything should be selected by default

That's it. You can treat the remote branch the same as any origin branches. Merge changes between them and push!

## Try it out
1. Follow Setup or `git clone http://osu-tfs:8080/tfs/bsgcollection/_git/Test` 
2. Follow setup for osucass and/or osutfs
3. `git remote add github https://github.com/osu-cass/test.git`
4. `git branch --track -b github-master github/master`
5. `git branch -u github/master`
6. Modify Readme file, add, commit, push
   * github will have these changes
7. Switch branch, `git checkout master`
8. Merge github master with tfs, `git merge github-master`
   * github changes will be locally stored on tfs master
9. Push changes to tfs, `git push`
   * changes will now be on tfs

   
   




 



