# Introduction to GitHub features
### 
GitHub has become an essential platform for developers and teams, providing a collaborative environment to manage projects efficiently. With a rich set of features designed to enhance productivity and streamline workflows, GitHub caters to both individual developers and large organizations. From code review and project management to automation and security, these features empower teams to collaborate effectively and maintain high-quality code. Here’s a look at ten key features that make GitHub a powerful tool for software development.

## Features
1. [Pull Requests](#PullRequests)
2. [Issues](#Issues)
3. [GitHub Actions](#GitHubActions)
4. [Code Review Tools](#CodeReviewTools)
5. [Projects](#Projects)
6. [GitHub Pages](#GitHubPages)
7. [Wiki](#Wiki)
8. [Branch Protection Rules](#BranchProtectionRules)
9. [Dependency Graph](#DependencyGraph)
10. [GitHub Marketplace](#GitHubMarketplace)
## PullRequests
###
Pull requests (PRs) are a core component of collaboration on GitHub. When a developer wants to propose changes to a repository, they create a pull request. This allows team members to review the changes, leave comments, and discuss the implementation before merging the code into the main branch. PRs also track the history of discussions and changes, making it easier to understand why specific decisions were made.

Key Benefits:

* Facilitates collaboration and code review.
* Enables discussions around proposed changes.
* Keeps a history of modifications and decisions.

### Understanding GitHub Pull requests
![](https://s3.ap-south-1.amazonaws.com/s3.studytonight.com/tutorials/uploads/pictures/1625208991-.png)

Use Cases:

* Code reviews where team members can provide feedback on proposed changes.
* Highlighting specific lines of code that require attention or clarification.
* Merging features incrementally while maintaining a stable codebase.
* Example: A developer adds a new feature to a web application and submits a pull request. Team members review the code, suggest improvements, and discuss the implementation before approving and merging.<br/>

Learn More about pull requests: [Pull Requests](https://docs.github.com/en/pull-requests)

```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/pulls
```


## Issues
Issues are a powerful way to track tasks, bugs, and feature requests. Each issue can have labels, assignees, and milestones, making it easy to categorize and prioritize work. Team members can comment on issues to discuss them, which keeps all relevant information in one place.

Key Benefits:

* Structured way to manage project tasks.
* Easy categorization and prioritization.
* Enhances communication among team members.

Use Cases:

* Reporting bugs or feature requests.
* Keeping track of tasks in a project.
* Using templates to standardize issue reporting.
* Example: A user discovers a bug in the application and creates an issue with a detailed description and steps to reproduce the error. The development team can then prioritize and assign the issue accordingly.<br/>

### GitHub issues: The what,why and how ?
![](https://www.7pace.com/wp-content/uploads/2022/06/01_Image_Track-Issues-scaled.jpg)<br>

Learn More about issues: [Issues](https://docs.github.com/en/issues)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/issues
```

## GitHubactions
GitHub Actions allows you to automate your development workflows directly within GitHub. You can create workflows that automatically run tests, build applications, or deploy code whenever specific events occur, such as pushing code or opening a pull request. This reduces manual work and helps maintain code quality.

Key Benefits:

* Streamlines CI/CD processes.
* Customizable workflows for different projects.
* Integrates seamlessly with GitHub repositories.

Use Cases:

* Automatically running tests when code is pushed to the repository.
* Deploying code to production after a successful pull request merge.
* Sending notifications to team members on build failures.
* Example: A workflow is created to automatically run unit tests whenever a pull request is opened. If any tests fail, the action can notify the team and prevent the merge until the issues are resolved.<br/>

Learn More about GitHub actions: [GitHub Actions](https://docs.github.com/en/actions)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/actions
```

## CodeReviewTools
GitHub provides robust tools for code review, making it easier to maintain high-quality code. Reviewers can leave inline comments, approve changes, or request further modifications. These tools not only enhance the code quality but also foster knowledge sharing among team members.

Key Benefits:

* Encourages collaboration and knowledge sharing.
* Helps catch issues before merging changes.
* Provides a platform for discussion and improvement.

Use Cases:

* Providing constructive feedback on coding practices and style.
* Ensuring adherence to project guidelines and standards.
* Encouraging pair programming and knowledge transfer.
* Example: A reviewer identifies a potential performance issue in the code during a review and suggests an optimization. The developer can then apply the feedback and update the pull request accordingly.<br/>

Learn More Code review tools: [Code Review](https://docs.github.com/en/pull-requests/reviewing-changes)

## Projects
GitHub Projects provides kanban-style boards that help teams organize their workflow visually. You can create cards for issues or pull requests, allowing team members to see what needs attention. Projects can be customized with columns and labels to match your workflow, making it a flexible tool for project management.

Key Benefits:

* Visual representation of project status.
* Customizable to fit team workflows.
* Enhances team coordination and transparency.
* GitHub Projects allow teams to create boards to visualize their work. Each project board can contain cards representing issues or pull requests, which can be moved between columns to indicate their status (e.g., To Do, In Progress, Done).

Use Cases:

* Managing sprints or release cycles using kanban boards.
* Visualizing the status of tasks across the team.
* Customizing views for different team workflows or projects.
* Example: A software team sets up a project board to track progress during a sprint, moving cards from "To Do" to "In Progress" and finally to "Done" as tasks are completed.<br/>

Learn More about projects: [Projects](https://docs.github.com/en/issues/organizing-your-issues/project-boards)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/projects
```

## GitHubPages
GitHub Pages allows users to create and host static websites directly from their repositories. This is particularly useful for project documentation, portfolios, or blogs. You can choose from various themes and customize the layout, making it easy to showcase your work.

Key Benefits:

* Free hosting for static websites.
* Easy integration with GitHub repositories.
* Simple setup and customization options.

Use Cases:

* Creating a project documentation site for users.
* Building a personal portfolio to showcase your work.
* Hosting blogs or informational sites.
* Example: A developer uses GitHub Pages to host a portfolio site showcasing their projects, using Jekyll to manage the content and layout easily.<br/>

### Setting up GitHub pages
This is the most straight forward thing, it’s all neatly illustrated here on [Github Pages](https://pages.github.com/)

We’ll start by creating a repository on Github:

1. Goto [Github.new](https://github.com/new/), a cooler way to create Github repositories (You’ll see).
Make sure your repo-name is <username>.github.io
The pages ending with <username>.github.io are called User Pages, where <username> could belong to an individual or an organization.

![](https://miro.medium.com/v2/resize:fit:828/format:webp/1*0Ozb5XoyfFn7DWZspAYuAg.png)
<br>

Note: It is important to make your repository Public, in order for your GitHub User pages to be accessible to all.<br>
<br>

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*no0kc3rdol3SWujmpJVKYg.png)<br>


2. First clone the repo to local machine:
Here, <[username](https://github.com/username/username.github.io)> is GitHub username
```bash
~$ git clone https://github.com/username/username.github.io

```
3. Create an index.html file inside this repository
```bash
~$ cd username.github.io
~$ echo “Hello World!!” > index.html

```
4. Add, commit and push your changes to Github remote
```bash

~$ git add *
~$ git commit -m “Initial commit”
~$ git push -u origin master

```
5. Type {<username>.github.io } in browser and you’re done publishing your first website to github pages.<br>

![](https://miro.medium.com/v2/resize:fit:640/format:webp/1*XOuM4EPcUp2T2pOOniPaYw.png)<br>

Learn More about GitHub pages: [GitHub Pages](https://docs.github.com/en/pages)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.wiki.git

```

## Wiki
The wiki feature on GitHub allows you to create comprehensive documentation for your project. It's easy to navigate and edit, enabling teams to collaboratively write and maintain documentation. Wikis can include multiple pages, making it a great resource for users and developers.

Key Benefits:

* Centralized documentation repository.
* Collaborative editing and version history.
* Easy navigation and organization of content.

Use Cases:

* Documenting project setup instructions and usage guidelines.
* Maintaining an FAQ section for user inquiries.
* Writing detailed technical documentation for developers.
* Example: A team creates a wiki for their open-source project, detailing installation instructions, usage examples, and contributions guidelines, making it easy for new contributors to get involved.<br/>
Learn More about wiki: [Wiki](https://docs.github.com/en/communities/documenting-your-projects-on-github/about-wikis)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki
```

## BranchProtectionRules
Branch protection rules are essential for maintaining the integrity of critical branches in your repository. You can enforce rules such as requiring pull request reviews before merging, restricting who can push to certain branches, and requiring status checks to pass. This ensures that the code in your main branches is always of high quality.

Key Benefits:

* Protects critical code from unreviewed changes.
* Customizable rules based on project needs.
* Enhances collaboration and code quality.

Use Cases:

* Preventing direct pushes to the main branch to enforce code reviews.
* Requiring specific status checks (like passing tests) before merging.
* Limiting who can push changes to sensitive branches.
* Example: A team sets up branch protection rules to require that all pull requests to the main branch receive at least two approvals before merging, ensuring multiple reviews for code quality.<br/>

Learn More about Branch protection rules: [Branch Protection Rules](https://docs.github.com/en/github/administering-a-repository/configuring-branch-protection-rules)

## DependencyGraph
The dependency graph provides an overview of the libraries and packages your project relies on. It highlights potential vulnerabilities and allows you to keep your dependencies updated. This feature helps maintain the security and stability of your applications by alerting you to outdated or insecure packages.

Key Benefits:

* Visualizes project dependencies.
* Alerts you to security vulnerabilities.
* Helps maintain up-to-date and secure code.

Use Cases:

* Monitoring dependencies for outdated versions.
* Identifying and addressing security vulnerabilities promptly.
* Understanding how different packages interact within your project.
* Example: A project maintainer regularly checks the dependency graph to identify outdated libraries and promptly updates them to mitigate security risks.<br/>

Learn More about Dependency graph: [Dependency Graph](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-dependency-graph)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/network/dependencies
```

## GitHubMarketplace
The GitHub Marketplace is a platform where you can find and integrate third-party tools that enhance your GitHub experience. Whether you need tools for project management, code quality, or CI/CD, the marketplace offers a variety of options to help streamline your workflow.

Key Benefits:

* Access to a wide range of integrations.
* Enhances productivity and collaboration.
* Easy installation and setup for various tools.

Use Cases:

* Finding tools for automated testing, project management, and continuous integration.
* Integrating third-party applications to streamline workflows.
* Discovering tools that enhance collaboration and productivity.
* Example: A team integrates a project management tool from the marketplace to automate task assignment and track progress more efficiently within their GitHub repository.<br/>

Learn More about Github market place: [GitHub Marketplace](https://github.com/marketplace)
