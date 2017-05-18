# Git Remotes

## Why?

If you need to work with multiple repositories for a particular project you will need multiple remotes. This gives us the power to track changes between two separate repositories the same as branches. 


## Setup
1. `git remote add {name} {remote-url}`
   * Name is a shorthand for the remote url
2. `git fetch {name}` 
   * This will fetch all branches from remote
3. `git checkout --track {name}/{remote-branch}`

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



 



