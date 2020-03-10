### Branches

**Default Branch**: `dev`  
**Production Branch**: `master`


### Workflow
1. Create a user story by adding an issue describing your task in the following format:  

    ---
    🧑🏽‍💻As a [persona],  
    📝I want to [goal]  
    ✅so that [reason].  

    ([Additional instruction or request])

    ---
    
    The user story can be found within the _PDA "James"_ project board and within the _Issues_ board itself. Add 
assignee and tags accordingly.

2. Create a branch with the following naming convention:  
    `x-shorthand-issue-name` with `x` being the issue's ID without `#`
3. Switch to the newly created branch
4. Write productive code and test code and commit as you go.
5. When done, create a pull request with the following naming convention:  
    Close `x`: [Feature description], `x` being the previously created issue's ID including `#`.  
    This allows for the pull request to be automatically linked to the issue. When accepted, the issue will be closed automatically.
6. Wait for the pull request to be approved.

Generally, make sure to resolve one issue per branch and pull request in order to allow for quicker integration of new code into production. If applicable, include *all* issue IDs to branch and pull request names. **In case the change you are pursuing is not trivial (e.g. missing semicolon, typo, minor formatting change, etc.), make sure to always create an issue alongside your pull request!**

### Project Board
- **Backlog**: contains all tasks required to be done before project submission (added as we go)
- **To Do**: contains currently prioritized tasks to be finished during this week's sprint
- **Doing**: contains the activities in progress. **Make sure to only work at one goal at a time per person**.
- **Testing**: contains finalized tasks waiting to be integrated into production.
- **Done**: contains finalized and successfully integrated tasks.

### Labels
Label Naming convention: `<area> → <area>/<specification> `

### Dealing with package-lock.json conflicts
The following method should be chosen to resolve this conflict without errors:
1. Run `git pull origin dev` to pull the dev branch onto your feature branch
2. Resolve your package-lock.json merge conflict by keeping "theirs" (the one that is on dev)
3. Run `npm install`, this will update the package-lock.json to also contain your changes
4. Your version of the package-lock.json is now the one that should be chosen in the merge conflict of the pull request
