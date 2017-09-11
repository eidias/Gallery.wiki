## Git
* Gives every developer their own local copy of the entire project
* You can add commits to your local repository and completely forget about upstream developments until it's convenient.
* Git branches are designed to be a fail-safe mechanism for integrating code and sharing changes between repositories
### Gitflow
* [Comparing Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows#!workflow-gitflow)

1) Before the developer can publish their feature, they need to fetch the updated central commits and rebase their changes on top of them.
2) When you clone a repository, Git automatically adds a shortcut called origin that points back to the “parent” repository, under the assumption that you'll want to interact with it further on down the road.
3) All local repositories are private.
4) The great thing about Git is that anyone can resolve their own merge conflicts.

### GitHub
GitHub short intro -> Repo / Gist, Staging, Push, Pull, Sync, Fork, Clone
Staging = Changes that will be committed
Amend previous commit
Repo names, repo layouts
Fowler, dotnetlayout.md https://gist.github.com/davidfowl/ed7564297c61fe9ab814
md = markdown
## MSBuild
Parameters in build definition for web application transformation  

    /p:UseWPP_CopyWebApplication=True
    /p:PipelineDependsOnBuild=False

## Continous integration
* AppVeyor
* Visual Studio Team Services
* GitLab CI
* TeamCity
* Jenkins
## Points of interest
* [Cake (C# Make)](https://cakebuild.net)
* [ILMerge](https://github.com/Microsoft/ILMerge)
