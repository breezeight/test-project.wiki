
Issue templates: https://github.com/breezeight/test-project/tree/main/.github/ISSUE_TEMPLATE


# Milestone
we use Milestones to plan a Release

# Board Columns
- Backlog: ideas and issues that still requires further discussions
- To Do: issues candidates for development
- Next Sprint: issues planned for the next sprint, we are currently using 2 week sprints.
- Current Sprint: issues planned for the current sprint, we are currently using 2 week sprints.
- Done: tasks that have already been done;This column is useful to do "Sprint Review", after the review we could empty this column using "archive all cards"

# Labels
* NOTA: ho preso spunto da qua https://seantrane.com/posts/logical-colorful-github-labels-18230/#:~:text=Issue%2FPR%20labels%20should%20only,intuitive%20at%2Da%2Dglance. 

**Main types**: all issues should have ONE of these labels
* "epic"
It's a large story that can be broken down into smaller stories.
Captures a large body of work. It may take several sprints to complete an epic. It's not required that every story is connected to an epic. A story could become an epic when you understand that is too big to be implemented in a single sprint/milestone.
* "story"
Captures a description of a feature from an end-user perspective.
The user story describes the type of user, what they want and why. A user story helps to create a simplified description of a requirement. When you start working on a user story, implementation details could be added at the end of the story description or they could be broken up into individual tasks that make up the story (useful when you need to split the effort between sprints or developers, especially for more complex stories).
* "task":
tasks are the steps required to complete a Story/Bug or a chore. They help you organize design, development, and bug fixes before the Story release. Useful when
you need to split the effort between sprints or developers, especially for more complex stories
you need to assign an activity not connected to a story (ex: devops, documentation, maintenance, etc )
* "bug"

**Secondary types**: Additional labels to provide more detailed information

* "maintenance"
Refactor, security updates. Possibly not connected to a story.
* "breaking"
All stories or tasks which introduce breaking changes at API or UX level
REQUIRED LINK: link to the story/API you are breaking 
* "enhancement"
An enhancement of an existing story implementation.
REQUIRED LINK: link to the story/API you are enhancing
* "documentation"
 add it to documentation only tasks
* "design"
add it to stories/epic which requires design analysis

**Status**
* "status-help-wanted" 
added by the assignee who seek for help
* "status-wontfix"
add it when you close an issue without implementing it
* "status-duplicate"
REQUIRED LINK: link to the duplicated issue
* "status-blocked"
 it needs some action or decision until the development can start
REQUIRED LINK: link to the issues that are blocking
* priority-{low, medium, high, high}
* story-points-{1,2,3,5,8,13,21}



# Automation

* Automatically add repo issues to a project board:
Community github action https://github.com/srggrs/assign-one-project-github-action
L'ho testata qua: https://github.com/breezeight/test-project/blob/main/.github/workflows/auto-assign-issue-tp-project.yml, configurando il token qua: https://github.com/breezeight/test-project/settings/secrets/actions 




# Misc
To cross-link issues use the syntax "- [ ] #1"

