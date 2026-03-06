 Scenario 1 – Wrong Branch Commit

 Situation: Suppose We have to work on new branch eg. feature/login branch but by mistake We did work on main branch and commited on main branch . After seeing log We came to know that We done mistake then in that sistuation how to create commit on feature/login branch from main branch
 

 For this we will use  git cherry-pick commit hash code in reverse order on feature/login branch
Then switch to main branch and reset the commit from where mistake done
eg. git reset --soft HEAD~3

Then pushed the code git 