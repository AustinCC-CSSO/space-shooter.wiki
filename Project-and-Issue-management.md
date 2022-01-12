# Making Changes to the Project

## Why so Organized?

There are some very specific or extremely high priority changes that may at times be made directly to the code. Although this may happen more when a project gets started, the goal is to maintain a regular process for making changes to the code that will be most amenable to collaboration. When just one or two people are involved in a project, it's understandable to feel as though organized project management is not so important. However, you will always want to stay open to the possibility that you will do a very good job and that others will be attracted to the project. You will want to be ready for that time. Also, keeping your project organized will help you personally keep track of what's being done and why, give you tools for reviewing what has been done, provide incentive for centralized documentation, and many more benefits.

## The Agile Methodology

This project is organized in a manner strongly based on [Agile software development](https://en.wikipedia.org/wiki/Agile_software_development). You might even say very loosely based. In this case, the Projects are like Epics, the Issues are like Stories, and the Pull Requests are like Tasks.

A Project should be created to house all of the Issues and their related Pull Requests that pertain to a very large ambition. It's okay if the ambition seems too big as you go along. You can adjust any of these tools whenever your needs change, or perspectives evolve. The goal is to obtain more focus and predictability in your process overtime.

Issues should be created that relate to a particular feature to be added or a problem to be solved. The Issues will be underneath the Project.

Pull Requests should be created for Issues to define specific things that must be changed in the code on behalf of resolving the issue.

For example, in the Project (Epic) for making a more complete space shooter (an ambitious goal that very well may become more focused), many Issues have been created in the spirit of making our basic shooter more complete, such as adding a score, adding levels, adding music, more versatile input, etc. For each of these issues, at least one Pull Request will be made in order to address the issue. For instance, a PR #2 was made for Issue #1 to add a score. Since the PR successfully resulted in adding a score, both were closed. We might make another issue, either as part of this Epic or another, to improve the score feature. Maybe make the scoreboard look nicer, have a smarter scoring system, etc.

## Branching

Every team tends to have a slightly different strategy for creating branches and where they go. The primary strategy I have found to be most effective is called Forking Workflow and is [described in great detail by Atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow). This document outlines the gist of how branches should be managed for this project. Remember `upstream` is the main repo you want to get your changes into. `origin` is your own copy (fork) of the repo where you should push branches that contain the changes you want to get upstream.

Basically, you should first fork this repo. Then, in your copy of this repo is where you should make branches for pull requests.

It is recommended that you first make an Issue for the feature to add or problem to address if there is not already one for it. To communicate with others that you will commit to this issue, assign yourself to the issue, make sure it is associated with a Project, and set the Issue's Project status to "In Progress".

When you are ready to start making changes to the project, create a branch in your local repo. It helps to prefix the name of the branch with the issue number, followed by a hyphen-delimited set of words describing the change.

After pushing the branch up to your fork, you can make a Pull Request. You can either link the PR to the Issue through the PR or Issue settings, or use [certain keywords](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue) in the commits to link them.

## Who Should Do What?

This is a very loose and open kind of project. If an idea comes to you that would be really cool for this project, go ahead and add an issue! The maintainers will ultimately determine what direction this project goes, but if you have a really interesting idea, it is sure to be strongly considered.

If you have a really cool idea and also a plan to make it happen, then such a change is almost sure to be accepted. If you make an issue that is not getting much traction, providing a PR for it will certainly get our attention.

The ownership and direction of this project will change over time. Ideas for which there is little support now very well may gain traction eventually, especially if you are willing to take ownership of your ideas. Sometimes, you might not be so clear on a coding solution, but you might have a lot of art and conceptual work that spells out a plan.