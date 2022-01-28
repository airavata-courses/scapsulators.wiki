## Roles

<ol>
<li><b>Author:</b> An author is responsible for the creation, assignment, pull requests, approvals, merging and closing of the issue.</li>
<li><b>Reviewer:</b> A reviewer provide feedback, reviews and approve the pull request to merge changes to the dev and main branch.</li>
<li><b>Contributor:</b> A contributor collaborates with Author and helps complete the task/issue/pull request after due diligence.</li>
<li><b>Release manager:</b> A release manager spearheads the project lifecycle management, tracking Jira Kanban boards for the activity tracking, and updating the lifecycle of each task as it progresses to the very end.</li>
</ol>

## Branching
As discussed in the lecture sessions, we'll be maintaining:
<ol>
<li>A single "main" branch with minimal commits</li>
<li>A small set of "release" branches for tracking milestones such as Project-1, Project-2, etc.</li>
<li>Multiple "development" branches for individual microservices written in Nodejs/Java/Python.</li>
<li>Parallel set of "development-<i>name</i>-feature" branches for enhancements or bug-fixes.</li>
</ol>
The "development" branches will be merged into the "release" branch for every milestone.

## Pull Requests
Pull requests have to be approved by at least one person before they can be merged into the corresponding "development" or "main" branch.


## Commit Restrictions
Each commit should have the issue number to which the commit belongs
No one can commit directly to the dev or the main branch. All commits must happen through PRs.
Note: There are a few initial commits made directly to the "main", "development" branches but were later cleaned up.


## Issues
A task for build, enhancement, or bug will be tracked as an issue. The following custom tags are for better intuition on issues: Frontend, Backend, CICD, Connectivity.