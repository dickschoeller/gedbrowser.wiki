# How we manage the project with GitHub issues

## Issues

The most basic object of project management in GitHub is an issue. Each issue describes a request to change the product. This can either be an enhancement or a defect description. When creating issues, please be attentive to titles and descriptions being sufficient to clarify what is requested. Besides title and description, issues are categorized with labels. Finally, issues that are currently planned are organized into milestones and projects.

### Labels

#### Type labels

* enhancement
* bug
* code smell
* devenv

#### Status labels

Status labels are useful to pick up status outside of the project board. Unfortunately, they are not automatically managed with the drag-and-drop actions of the project board (see below).

* Blocked
* duplicate
* help wanted
* in progress

#### Size labels (not currently much used)

* size:s
* size:m
* size:l
* size:xl

## Pull requests

Pull requests arise as changes are submitted. They often correspond to one or more issues. They are added to the active project and milestone when they are created. They may also be labeled similarly to issues.

## Releases

A release is a collection of changes that have been merged into the master branch and tagged. This results in a release build of the JARs of this project and the Docker images. Releases can be of 3 categories, milestone, release candidate, and production release. The management of issues leading up to each of these is done with GitHub Milestones. The series of milestones and release candidates ending with a production release is managed with the GitHub Projects.

## Milestones

There are a number of different philosophies for using Milestones. The approach used in this project is that each milestone describes the planned changes that will result in a release as described above. A series of milestones make up a project. The issues in a milestone are ordered by priority, highest to lowest. The last issue in a milestone is one that requests releasing the milestone. Ordering is done with drag-and-drop.

## Projects

The Project user interface allows us to manage issues with an Agile task board, which supports drag-and-drop. In a project, all of the issues of the component milestones should be present. The ordering of issues should correspond to the same priorities as in the milestones. Ordering is done with drag-and-drop.

*Note that the consistency of issue ordering in milestones and projects is not automatically maintained. This requires manually working in both pages.*
