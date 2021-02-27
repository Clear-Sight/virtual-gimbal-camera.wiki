# Using feature branch and pull requests

This is a simple walkthrough of how to use a feature branch and pull requests. 
So that you work with our [feature branch work follow](https://www.youtube.com/watch?v=Lj_jAFwofLs).


### [branches](https://www.youtube.com/watch?v=oPpnCh7InLY&t)

![img](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fi.stack.imgur.com%2Fu8C1x.png&f=1&nofb=1)

### Major branches
* master || main
* develop || dev
* feature   

```bash
git checkout branch-name # go to the branch
git checkout -b new-branch-name # go to the new branch
git push --set-upstream remote-name new-branch-name # push the new branch
git branch -d branch-name # delete branch locally
git push origin --delete branch-name # delete branch remotely (GitLab, GitHub)
```
### feature branches work flow 

When you want to work on your part of the project you will need to start off by creating a new branch to work on. 

```bash
git checkout -b feature-branch-name # go to the new branch
git push --set-upstream remote-name feature-branch-name # push the new branch to GitHub
```
Your new feature branch is now created and on GitHub 
Now you can start doing your work using the commands: 

```bash
git add -A # add ALL new changes
git commit -m "some comment that tells me what this is about "
git pull # pull down new changes
git push # push up you new changes from current branch and remote
git log # to see some more ingo about commits
git status # shows info about changes
git reset --hard # removes all things to the latest commit that is local
```

## [Pull request](https://guides.github.com/activities/hello-world/#pr)

[Pull request video ](https://www.youtube.com/watch?v=_NrSWLQsDL4)

So when you have done all the work you think you need to do to the branch you will need to make a pull request. 

Go to the GitHub page for the repository and go to pull request. 

![PR on branch img](https://guides.github.com/activities/hello-world/pr-tab.gif)

this will take you to a new page where you will be able to create a pull request and you can select your branch.  

![branch select](https://guides.github.com/activities/hello-world/pick-branch.png)

Now make sure that all your changes have been pushed up on the branch, if not you can push them like normally to the branch.

![your changes img](https://guides.github.com/activities/hello-world/diff.png) 

Now you can make a pull request :partying_face:. 

![PR](https://guides.github.com/activities/hello-world/create-pr.png)

This will take you to the reveiw page were you code will need too pass the atomatic tests that hass been prepered. 
You pull request will need to bee rewied by a other developer if both the reveiwer 
and the test past the branch will be merged in to development branch. 

![can merge](https://guides.github.com/activities/hello-world/merge-button.png)

when you are finished and the pull requests have been merged to develop the branch will be removed from GitHub and you can delete that branch that you have locally. 
```
git branch -d feature-branch-name # delete branch locally
```