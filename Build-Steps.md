# Heroku Deployment

Push the local master to heroku

    git push heroku master 

or if the code is not the master branch

    git push heroku branchname:master



# Reverting git commits - ([Source Used](https://www.atlassian.com/git/tutorials/undoing-718cae15112a09e46db3e3f35867f54411eef391)) 

    git revert <commitName>
This creates a new commit - keeping the commit that was unwanted in the chain

    git reset <commitName>
Moves the current branch tip back to commitName - loses the changed made in the chain