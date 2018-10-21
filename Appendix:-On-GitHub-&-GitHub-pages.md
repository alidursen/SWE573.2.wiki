# Git
## Introduction

Most are, by now, familiar with Git, and even this meme: "Git is a DAG*". This of course is nonsensical: eventhough it _is_ one, this sentence doesn't tell us anything. Let us try this for newcomers instead:

### Git Is A Sophisticated (Version) Tracking System

by which we mean: you (and your teammates) can, upon demand, _log_ your version of **the state** of some folders. We call these logs _commit_'s and they are points in _time_* and *that is why* Git is a DAG: time is uni-directional and even if we're to undo what was done, we cannot go back in time.

This, of course, is a coarse over-simplification of an (allegedly) _sophisticated_ system: If model above was accurate, Git wouldn't be more than a line. A better analogy may be a river than time itself: Since we have logs of past versions available, we may visit that point in history _and create a new version, a **branch** accordingly!_ Git also uses this very same terminology. So now we have different versions branching from one another.

But this is still not accurate enough: Structure above is a _tree_, not an acyclic graph. In other words, on Git branches can meet again. Take this scenario: you were working solo on a project with a personal main branch and some forgotten side-branches. Then you hire some assistance and _at that point_ she needs her personal copy to work on. Now you have _2_ "main" branches; and at one point works need to combine. Then each adds what's been done, and voila! Back to a single branch.

* Directed Acyclic Graph: a graph has vertices (nodes) and vertices between the vertices. Directed means edge A->B doesn't imply edge B->A. Acyclic means there's no collection of connected edges so that we can't have vertex A as starting and ending points.
* Not really. They are more like points in history of tracked folders.

## Code Examples

Since Git is developed by GUI-hating CS-people, most interaction with Git is achieved via Terminal. For the more modern reader, a list of GUI Git clients can be found [here](https://git-scm.com/downloads/guis/). Assuming reader also hates GUI's, some essential code is provided below:

    git init                      // Sets Git to track current folder
    git a[dd] FILE/FOLDER_NAME    // Sets the given file/folder(s) to be logged
    git rm FILE/FOLDER_NAME       // ReMoves given file/folder(s) from both your folder and from being tracked
    git c[ommit] -m "some_string" // "Log"s whatever has been set, with message "some_string"
    git status                    // As name implies: compared to last active log, what has been changed, what's 
                                  // been set to be logged and so forth. Highly useful
    git push ALIAS BRANCH         // Whatever's on your active branch is on Git ALIAS's BRANCH branch.

Newcomers are encouraged to check the [Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf), for advanced users we have [Documentation](https://git-scm.com/docs) and a [Book](https://git-scm.com/book/en/v2) (Pro Git by Scott Chacon and Ben Straub) available.

# GitHub and GitHub Pages

GitHub is a webservice that primarily aims to solve 2 problems:
1. Not everyone knows how to use Git.
1. Not everyone has ready access to a server for remote Git repositories for collaborative projects.

Thus it offers a more user-friendly environment to store and track your files.
Of course, for best best results Git integration is encouraged, but not necessary.
More important are secondary aspects of GitHub environment.
Since it has collaborative projects in mind, it offers team communication and project documentation tools as well.
You can see an illustration of this in `Issues` (for communication of work items), `Pull Requests` (for external additions), `Projects`(for work item organization) and `Wiki`(for documentation) tabs at the top of the page.
Since this page itself is on Wiki of a Git repo(sitory) hosted on GitHub, no further explanation will be offered.

### GitHub Pages

One final tool GitHup provides is GitHub Pages. Every member is entitled to a domain `USERNAME.github.io`. This project will be hosted thusly as well. A couple of points of interest for newcomers to web hosting:
* If your folder has the file `index.html`, then `HOST_NAME/FOLDER_NAME/` will in fact display `HOST_NAME/FOLDER_NAME/index.html` though address bar will not reflect that.
* In general, and counter-intuitive as it might be, `HOST_NAME/FOLDER_NAME/` is not the same with `HOST_NAME/FOLDER_NAME` though GitHub Pages (and many other modern services) get around this. For example, https://alidursen.github.io/MockUp will redirect to https://alidursen.github.io/MockUp/ .