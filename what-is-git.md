# What is Git?

## Table of Contents

- [Introduction](#introduction)
- [Essential Concepts](#essential-concepts)
  - [Repository](#repository)
  - [Commits](#commits)
  - [Branches](#branches)
  - [Merging Branches](#merging-branches)
    - [Merge Commit](#merge-commit)
    - [Squash & Merge](#squash--merge)
    - [Rebase](#rebase)
    - [An Example](#an-example)
    - [Summary](#summary)
  - [`remote`](#remote)
  - [`.gitignore`](#gitignore)
  - [Working Directory](#working-directory)
  - [Stash](#stash)
  - [Leveling Up: States & Pointers](#leveling-up-states--pointers)
  - [Staging Area](#staging-area)
  - [`HEAD`](#head)
  - [An Illustration of Work Areas](#an-illustration-of-work-areas)
- [Working with Git](#working-with-git)

## Introduction

Git is:

- A version management tool for text-based files: You add files to be tracked
  and record their versions. Git stores these versions as snapshots in the
  history. You can save different versions of your files at different times.
  You can consult the git history to revert to a previous state or even rewrite
  the history. In a way, git is like the save and undo features in your text
  editor and spreadsheet program, but for a collection of files, called a repo.

- A distributed system: It lets you maintain copies of your code in multiple
  locations and has features to sync those copies in a robust manner. Sort of
  like Google Drive/iCloud/OneDrive/Dropbox for your repo.

- A collaboration tool: Git can record multiple timelines—alternate histories—
  for your files and it gives you ways to merge those histories, including ways
  to resolve conflicts. This feature, together with its distributed nature,
  allows you to collaborate with your team or others.

These things make Git an essential item in the software development toolkit.

## Essential Concepts

### Repository

A git repository, also called a repo, is a collection of files and the history
of changes they underwent. Over time, files can be added to the repo or removed
from it, but the history of removed files may remain in the repo. So it may be
possible to restore files from history even after they're removed from the repo.

### Commits

Commits are snapshots of the files in the repo that **you** record in the
git history. Imagine saving your thesis or project report or poster as v1, v2
or with date and time in the file name regularly, to be able to go back if you
are not happy with how it shapes up. Git does something similar, but in a very
efficient manner. As a direct result of how it efficiently stores the snapshots,
git is able to show the changes from one commit to another as a diff. But it is
important to understand that commits are snapshots, not diffs.

Commits can be identified using hashes. A hash is simply the output of a
mathematical function that takes a long input and reduces that into a small
string (also called a digest). Hashing functions work in such a fashion that
even a single character change in a very very long text will produce a vastly
different hash. Git generates hashes of the commits using the content of the
snapshot, the parent commit, information about the author, time, message of the
commit as inputs to its hashing function. Commit hashes are sometimes referred
to as the commit SHAs as well.

### Branches

Branches are basically alternate timelines. You can create a branch from a
commit and all the subsequent commits that follow it form the history of that
branch. But you can also go back to the original branch/timeline, create a new
branch from the same commit, and the subsequent commits that follow form the
history of this different branch. Both branches can coexist indefinitely. You
could also simply continue making changes on the original branch itself.

You could have a branch for complex features that take weeks and you could have
a branch for the hot-fix you do in a day.

Branches enable developers to work on different features at the same time. They
allow different versions of code to be tested in different environments at the
same time.

Of course, the purpose of branches is not to have different features in
different environments. The goal is to land all the features in production
eventually.

And this brings us to ...

### Merging Branches

Merging is simply bringing the work you did on a separate branch into the main
branch. Say you have an app with active users and you want to add a new feature. 
But development is incremental and the feature may not work as desired until it
is complete. And you do not want to release incomplete features to your users.
One common way to do this is to create a new branch from the main branch that's
currently deployed to production and then develop the new feature in the new
branch. When the feature is complete and tested in a different environment, you
can merge the feature branch into the main branch and release it to your users.

Given that the feature work may span a few commits, there are three strategies
for merging those commits into the main branch.

#### Merge Commit

Simply merge the feature branch into the main branch, with a new commit on the
main branch joining the feature branch to the main branch. All of the feature
branch commits retain their identity and their timestamps. After the merge,
they become part of the main branch and will remain so even if the feature
branch is deleted.

Illustration:

```
Branches:

- Main:      A---C
- Feature 1: A---B---E
- Feature 2: A---D---G---H

State after merge commit:

    f1
  B----E
 /      \
A---C----F--I
 \         /
  D---G---H
      f2

New commits:
- F: Merge commit of Feature 1 branch into Main
- I: Merge commit of Feature 2 branch into Main
```

#### Squash & Merge

All the commits of the feature branch are squashed into a single commit on the
main branch.

Illustration:

```
Branches:

- Main:      A---C
- Feature 1: A---B---E
- Feature 2: A---D---G---H

State after Squash & Merge:

A---C---F1---F2

New commits:
- F1: Commit of Feature 1, squashing B and E.
- F2: Commit of Feature 2, squashing D, G, and H.
```

#### Rebase

Commits of the feature branch are recreated after the latest commit of the main
branch, preserving their changes, but with different identities and timestamps.

Illustration:

```
Branches:
- Main:      A---C
- Feature 1: A---B---E
- Feature 2: A---D---G---H

State after Rebase:

A---C---B'---E'---D'---G'---H

New commits:
B', E', D', G', H' are all rebased commits of B, E, D, G, H, respectively — same
content, but different hashes and timestamps.
```

#### An Example

Imagine you are writing a book. Say you created the table of contents with the
list of chapters, saved it and committed to the main branch of the repo. Then
imagine you created a separate branch for each of those chapters and started
working on them in a staggered, but orderly fashion. Say you cycle through each
chapter, writing a little, saving the changes and committing them to that
chapter's branch and moving on to the next chapter the next day. Say you repeat
this, going back to chapter one the day after you worked on a little of the last
chapter.

Now if you merge each chapter's branch into the main branch as you complete it,
the commits in the main branch's history appear in a different order depending
on which merge strategy you adopt:

- If you merge commit, the commits on the main branch continue to reflect your
  actual progress on the book, with one additional commit for each of the
  chapter branches that are merged into the main branch. The order of the
  commits, their identities and their creation times do not change.

- If you squash and merge, the main branch will have just one commit for each
  chapter, in the order you merged the chapter branches.

- If you rebase and merge, the main branch will contain individual commits from
  each chapter, but they will be ordered as if you worked on the chapters one at
  a time over days. All the commits of the first chapter you merge will follow
  the table of contents commit, and they are followed by all the commits of the
  second chapter you merge, and so on.

#### Summary

| Strategy     | Branch Structure | Branch Commits | History    | Used for                       |
| ------------ | ---------------- | -------------- | ---------- | ------------------------------ |
| Merge        | Retained         | Retained       | Non-linear | Preserving full commit history |
| Squash Merge | Lost             | Lost           | Linear     | Keeping history consise        |
| Rebase       | Lost             | Rewritten      | Linear     | Keeping history linear         |

### `remote`

`remote` repos are copies of your repo that are on a remote machine. Git enables
you to synchronize changes between them. For example, you can push changes from
your local repo to a remote repo. You can also pull changes from your remote
repo to your local repo. This is what enables the distributed nature of git.

Some popular platforms to host your remote repos are GitHub, Codeberg, GitLab,
Bitbucket. But you could host a remote repo on your own machine too. Besides
hosting your remote repo, the aforementioned platforms have additional features
like Pull Requests, CI actions, bug trackers, and project management.

A repo can have multiple remotes. But usually, one remote repo is treated as the
canonical version—the source of truth. And by convention, that `remote` is
named `origin`. When you clone a repo i.e., set up a new copy, git automatically
adds the source as a `remote` named `origin`.

### .gitignore

Since git saves snapshots, a file deleted from the repo may still exist in the
history. It might be possible to restore such deleted files from older commits.
So it is very important to not commit any files with confidential information,
like SSH keys, `.env` files and configuration files containing passwords.

One way to achieve this is to list the names of the files and folders that you
do not want git to track to a special file called `.gitignore`.

> [!TIP]
> Folders (directories) aren't really a thing in Git. But git does track the
> path of the files added to it. You cannot add an empty folder to a git
> repository. So if you need an empty folder added to your repo, a trick is to
> add a `.gitignore` file ignoring everything except itself to the directory.

### Working Directory

Working directory is where you work. It is the folder you load in your code
editor or open in a file explorer to work on the files individually.

The state of the files in the working directory is determined by which git
branch is selected. If you select a different branch, the state of files in your
working directory will change too, including some files disappearing (if they
were in the branch you were on earlier, but not in the current branch) and some
new files appearing (if they were added to the current branch, but not to the
earlier branch). The content of the files that exist in both branches may be
different too.

### Stash

You may think of a stash as temporary storage for your changes that you aren't
ready to commit yet. Say you are working on a branch and need to switch to a
different branch. You can stash your changes and switch to the other branch.

> [!NOTE]
> Stashes are local. Unlike branches that you can synchronize with remotes, you
> cannot synchronize your stashes. If you delete your local repo, you can clone
> a remote and get back your last synchronized state, but you cannot get back
> your stashes.

Stashes are intended for temporarily holding changes before they are committed.
You could probably think of them as temporary commits that are not added to the
history. When you're ready to resume the work you were doing on the stashed
changes, you restore the stash and continue. When a stash is restored, its
changes are added to the working directory. But depending on how it is restored,
the stash itself may be retained or deleted.

### Leveling Up: States & Pointers

Building on top of what we have covered so far, one way of thinking about
commits and branches is: commits are snapshots of the repo state and branches
are moving pointers to those commits.

This brings us to something that's neither a state nor a pointer ...

### Staging Area

The staging area is a gate before commit. It is where you add the changes you
want to commit.

You start with a working directory, make changes, add the ones you want to
commit to the staging area and then commit. Staging is how you choose the
content for the next commit. The changes that are not added to the staging area
are not committed. They just remain in the working directory.

The staging area is also referred to as the Index.

### `HEAD`

`HEAD` is a pointer. When you select a branch to work on, git sets `HEAD` to
point at that branch (actually, to the branch's reference, strictly speaking).
When you select a commit to check out, git sets `HEAD` to point at that commit.
The latter is called "detached HEAD" mode as the `HEAD` is not attached to a
branch. Consequently, the former is called the "attached HEAD" mode.

In "attached HEAD" mode, if you make changes, stage and commit them, git
updates the branch to point at the new commit. `HEAD` continues to point at the
same branch (which in turn resolves to the new commit). Git updates `HEAD` only
when a different branch is selected or a commit is checked out.

In "detached HEAD" mode, if you make changes, stage and commit them, git
updates the `HEAD` to point at the new commit.

> [!CAUTION]
> The new commits created in "detached HEAD" mode will not be in any branch's
> history (unless you create one from them).

> [!TIP]
> What is the use of "detached HEAD" mode?
> Sometimes, you may want to view a previous version of your files. So you
> checkout a commit instead of selecting a branch. Git updates your working
> directory to match the state of that commit and you'll be able to see the
> files as they were.

### An Illustration of Work Areas

```
[Working Directory] ==stage content==> [Staging Area/Index] ==commit==> [HEAD]
```

## Working with Git

Understanding the above concepts gives you a good mental model to get started
with Git. Even if some of them are unclear, things will fall into place as you
work more.

---

Navigation:

- [↑ Go to top](#what-is-git)
- [↩ Return to Index](README.md)
