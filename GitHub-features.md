# Introduction to GitHub features
### 
GitHub has become an essential platform for developers and teams, providing a collaborative environment to manage projects efficiently. With a rich set of features designed to enhance productivity and streamline workflows, GitHub caters to both individual developers and large organizations. From code review and project management to automation and security, these features empower teams to collaborate effectively and maintain high-quality code. Here’s a look at  key features that make GitHub a powerful tool for software development.

## Features
1. [Pages](#Pages)
2. [Wiki](#Wiki)
3. [GitHub Copilot](#GitHub-Copilot)
4. [Copilot X](#CopilotX)
5. [Actions](#Actions)
6. [Projects](#Projects)
7. [Discussions](#Discussions)
8. [Issues](#Issues)
9. [Pull Requests](#Pull-Requests)

## Pages
Role : Host project website

GitHub Pages allows you to host static websites directly from your GitHub repositories. This means you can showcase your projects, create documentation or build personal websites without needing a separate hosting service.

**Steps to Host website on GitHub**

Step 1:  Create/ Sign into your GitHub account

Step 2:  Create a new GitHub Repository

* Go into your dashboard and find a “New Repository” button. Click on it to create a new repository and name it whatever you want and in description you can give some information about your repository.<br>

![](https://blogs.siliconorchid.com/images/newbie-coder/git-series/creating-new-repo-using-github/github-repo-details.png)

Step 3: Now we have to clone this repo on our local system, so for that click on the code and copy the url of this repository.<br>

Step 4: Now open git bash or any terminal in system, make sure that git is already installed and configured properly. Now write the command for cloning the repository this will create a folder on your local system with the same name as of your Github Repository.

```bash
git clone "url of repo that you have copied"
```
* Now go inside this folder, here you have to create your webpage or a whole website, lets make a simple webpage here and host it on Github.

* Make a index.html file and write “Hello World this is my first web page.” like this 

```bash
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GFG</title>
</head>
<body>
    <h1>Hello World this is my first web page.</h1>
</body>
</html>
```

Step 5: Now run some basic commands and push this file to Github.<br>

```bash
git add -A
git commit -a -m "first commit"
git push origin master
```
* Now the webpage is pushed to Github you can see this index.html file in your repository, now we are good to go to host our webpage.<br>

Step 6: Now just follow these steps carefully.

* Go to setting and scroll down to Github pages
* Click on “check it out here”
* Click on the dropdown currently showing none and select your branch in our case it is master.
* Click on save, you can see a url on the top of it in the format of https://<username>.github.io/<repo name>. This is url of your hosted webpage.<br>

* Congratulations you have hosted your first web page successfully for free.<br>

![](https://media.geeksforgeeks.org/wp-content/uploads/20220326010308/screencapturegithubarpit456jainfirstrepogfg20220326003141-300x88.png)


Key Benefits:

* Free hosting for static websites.
* Easy integration with GitHub repositories.
* Simple setup and customization options.
* Learn More about GitHub pages: [GitHub Pages](https://docs.github.com/en/pages).

Here's the  screenshot for the pages created.

![](https://private-user-images.githubusercontent.com/180589089/374424820-7a81e2b0-99b5-4d68-a84b-65e98e52728e.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNjY5NTksIm5iZiI6MTcyODM2NjY1OSwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDI0ODIwLTdhODFlMmIwLTk5YjUtNGQ2OC1hODRiLTY1ZTk4ZTUyNzI4ZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwNTUwNTlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00YzExMjc1ODY2ZTNiNzAxMjEwMzBmN2UzYjJmNDkzMDU0OGFlNmI1NDlmODkzY2Y5Njc4NmM2OWFhY2Y3OGUyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.7Xr6xfuBkICtUOtLjI5MErq_BrX-Wfw9bWogBHSSK_k)

```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.wiki.git

```

## Wiki
Role:Project documentation (SRS, overall architecture design, low-fidelity prototype)

GitHub wikis play an important role in hosting and managing project documentation, including Software Requirements Specifications (SRS), overall architecture designs, and low-fidelity prototypes. Here's an overview of how wikis can be utilized for these types of project documentation.

****Software Requirements Specification (SRS)****

* GitHub wikis provide an excellent platform for hosting and maintaining an SRS document.
* The wiki can contain a dedicated page or section for the SRS, allowing easy access and updates.
* You can use markdown formatting to structure the SRS with headers, lists, and tables for better readability.
* As requirements evolve, the wiki allows for easy updates and version tracking.

Screenshot for the SRS documentation.

![](https://private-user-images.githubusercontent.com/180589089/374453744-0bdc776b-70c4-4337-ab17-3a18acec074d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzI5NDAsIm5iZiI6MTcyODM3MjY0MCwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDUzNzQ0LTBiZGM3NzZiLTcwYzQtNDMzNy1hYjE3LTNhMThhY2VjMDc0ZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwNzMwNDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03OTJiZjc0YzU3OGU1NWJjYTU3MDdlZjY4ODE3ZWU0MzE3MzA5M2Q2NDI0YTczZTAwMTFjNzY0MzI2YjYxZmQ2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.-Zbpalnzey4FJCoH-A28NL3tIQnbvGNdDhLQ_SZQP2Q)

****Overall Architecture Design****

* Wikis are well-suited for documenting the overall architecture of a project.
* You can create separate pages for different components or layers of the architecture.
Diagrams and visual representations can be embedded directly into the wiki pages.
* The wiki's hierarchical structure allows for organizing complex architectural information logically.

Screenshot for the Overall Architecture Design.

![](https://private-user-images.githubusercontent.com/145173542/374251913-fd7a43f9-c72e-4371-90c0-f08b8c8bc47f.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzMxMTYsIm5iZiI6MTcyODM3MjgxNiwicGF0aCI6Ii8xNDUxNzM1NDIvMzc0MjUxOTEzLWZkN2E0M2Y5LWM3MmUtNDM3MS05MGMwLWYwOGI4YzhiYzQ3Zi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwNzMzMzZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT05YmNjZjFjNzJkMjkxMzhiMTI1N2ZlMTgwZDIwYzBjZTNlMjc5YjJiMTJlOWEyNTg1ZWNjM2FiODdkYWQ2NTI5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.uXx63WiTeBCgtiRp_kbi_dwwFXnkJbtPhEtZX9sCErs)

****Low-Fidelity Prototypes****

* GitHub wikis can effectively showcase and document low-fidelity prototypes.
* Images of wireframes or mockups can be uploaded and embedded directly into wiki pages.
* You can provide context and explanations alongside the prototype images.
* As the design evolves, you can easily update the prototypes and maintain a history of changes.

Screenshot for the Low fidelity prototype.

![](https://private-user-images.githubusercontent.com/47409476/369778223-3edf5359-99b6-4550-9800-6fe35c52d25c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzMxMTYsIm5iZiI6MTcyODM3MjgxNiwicGF0aCI6Ii80NzQwOTQ3Ni8zNjk3NzgyMjMtM2VkZjUzNTktOTliNi00NTUwLTk4MDAtNmZlMzVjNTJkMjVjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDEwMDglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMDA4VDA3MzMzNlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE5MGIyYmNiZjBlODZmMDk4ZGEwNjU0MmU4MjRiOGNkYTc5MDkyMjQzMTA0MTYxYTNjZmJhNzJmOWU1NzNmZmYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.6Q-jG0yMmw1RwtXQsXTLH4htonqxhUOnkWsxIv5y2bc)

****Editing wiki pages****
1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click  Wiki.<br>

![](https://private-user-images.githubusercontent.com/180589089/374457191-b0285cc8-ed5d-45fe-b1b4-15a3b0b6f6d8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzM1MTIsIm5iZiI6MTcyODM3MzIxMiwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDU3MTkxLWIwMjg1Y2M4LWVkNWQtNDVmZS1iMWI0LTE1YTNiMGI2ZjZkOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwNzQwMTJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00MTk2MzM1YTkzY2VlYmVjZjIzYjFjYWJhMTgxNjg5MjdmNmZlYzFiZmFiZDU3N2NmNTg5YzIwY2NlOWMwNzQyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.47cn_HCQlW-tAAKb_HX2lp6nhiO6D6ZvfEZj4X_Fil4)

3. Using the wiki sidebar on the right, navigate to the page you want to change. In the upper-right corner of the page, click Edit.

4. Use the text editor to edit the page's content.

5. In the "Edit message" field, type a commit message describing the new file you’re adding.

6. To commit your changes to the wiki, click Save Page.

### Cloning wikis to your computer
Every wiki provides an easy way to clone its contents down to your computer. Once you've created an initial page on GitHub, you can clone the repository to your computer with the provided URL
```bash
$ git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.wiki.git
# Clones the wiki locally
```

Once you have cloned the wiki, you can add new files, edit existing ones, and commit your changes. You and your collaborators can create branches when working on wikis, but only changes pushed to the default branch will be made live and available to your readers.

Key Benefits:

* Centralized documentation repository.
* Collaborative editing and version history.
* Easy navigation and organization of content.
* Example: A team creates a wiki for their open-source project, detailing installation instructions, usage examples, and contributions guidelines, making it easy for new contributors to get involved.

Learn More about wiki: [Wiki](https://docs.github.com/en/communities/documenting-your-projects-on-github/about-wikis)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki
```

## GitHub Copilot
Role:Real-time coding assistance

GitHub Copilot Chat provides real-time coding assistance to developers directly within their development environment. Here are the key roles and benefits of this feature.

****Code Generation and Suggestions****

* Copilot Chat can generate code snippets and provide suggestions in real-time as developers work.
* It can propose solutions to coding problems or implement requested functionality.
Developers can ask for code to perform specific tasks, and Copilot Chat will generate relevant snippets.

****Problem-Solving Assistance****

* The chat interface allows developers to get help with coding challenges:
* Developers can ask how to solve particular programming problems or implement certain features.
* Copilot Chat can propose code fixes and suggest improvements to existing code.

****Language Translation*****

* Copilot Chat can assist with translating code between different programming languages.
* It can help developers port code from one language to another, facilitating cross-language development.

**Features**
GitHub Copilot includes a suite of features.
* Get code suggestions as you type in your IDE.
* Chat with Copilot to ask for help with your code.
* Ask Copilot for help using the command line.
* Generate a description of the changes in a pull request.
* Create and manage collections of documentation, called knowledge bases, to use as a context for chatting with Copilot.

Copilot is available:

![](https://private-user-images.githubusercontent.com/180589089/374466228-c4565484-f238-4d77-9e47-7cf8002a20c6.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzUwMDEsIm5iZiI6MTcyODM3NDcwMSwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDY2MjI4LWM0NTY1NDg0LWYyMzgtNGQ3Ny05ZTQ3LTdjZjgwMDJhMjBjNi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwODA1MDFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hOWZhZWM1M2VmYTI1YTFlNDdmMWQwNDMyMmYwZDBlZmQ2ZjIzODZjMGY0MzJhM2NlODM0Nzg2ODFjYzczY2NiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.T90QO1VluwAbVYiS6BC_joRe4jS12b-W63YHlvek2lA)

* In your IDE.
* In GitHub Mobile, as a chat interface.
* On the command line, through the GitHub CLI.
* On the GitHub website.

****Setting up GitHub Copilot****
Prerequisites
* A [GitHub account](https://www.geeksforgeeks.org/creating-repository-in-github/) (Free, Pro, or Enterprise).
* One of the supported IDEs: Visual Studio Code, Neovim, or JetBrains IDEs.
* Basic familiarity with using plugins/extensions in your preferred IDE.

### Installing GitHub Copilot
1. Visual Studio Code:

* Open the Extensions view (Ctrl+Shift+X).
* Search for “GitHub Copilot”.
* Click “Install” to add GitHub Copilot to your IDE.<br>

### Enabling GitHub Copilot in Your IDE
After installing, sign in to your GitHub account through the IDE when prompted

* Authorize GitHub Copilot to access your GitHub account and repositories.
* Enable Copilot by following the setup prompts within the IDE.

### Using GitHub Copilot
**Basic Usage**
GitHub Copilot operates within your IDE as a coding assistant.

* As you type, Copilot will suggest code snippets inline.
* You can cycle through suggestions using arrow keys and accept a suggestion by pressing Tab.

Screenshot for the Github Copilot Chat.

![](https://private-user-images.githubusercontent.com/180589089/374466846-303a712d-ab6e-4a54-9c18-42178fd282d4.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzUxMjksIm5iZiI6MTcyODM3NDgyOSwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDY2ODQ2LTMwM2E3MTJkLWFiNmUtNGE1NC05YzE4LTQyMTc4ZmQyODJkNC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwODA3MDlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00YWE1YTYwYTdjY2ZlMzNkNDJmYmUyODJmOTU4NGMwMzZkYWM1MzRlZTk4YjE4NzJjMjFjYWUwYjNkMDBjZDI2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.azp1egPXrN8a6KcDufF-7LJs5Q5k8hHJ6BEqyhXU9WY)

learn more about GitHub copilot: https:[GitHub Copilot](https://docs.github.com/en/copilot)

## CopilotX
Role:Code completion

GitHub Copilot X enhances the code completion capabilities of the original Copilot, offering more advanced and context-aware suggestions to developers. Here's an overview of the role of code completion in GitHub Copilot X.

****Enhanced AI-Powered Suggestions****
* Copilot X provides more sophisticated code completion by leveraging advanced AI models.
* It uses OpenAI's GPT-4 model, which offers improved understanding of context and more accurate code suggestions.
The system analyzes patterns and project requirements to offer tailored code snippets that align with the developer's coding style.

****Real-Time Assistance****
* Copilot X offers real-time code suggestions as developers type.
* It provides context-aware completions and suggestions for numerous programming languages, with particularly strong support for Python, JavaScript, TypeScript, Ruby, Go, C#, and C++.
* Developers can receive suggestions by writing natural language comments describing the desired functionality.

****Getting started with Copilot X****
1. Prerequisites
Before you can use GitHub Copilot X, ensure that you have

* A GitHub Account: You need to have an active GitHub account. If you don’t have one, you can sign up at [GitHub](https://github.com/).
* Copilot Subscription: Ensure you have access to GitHub Copilot X. This may require a subscription or an invitation if you are part of a private beta.
* VS Code or Codespaces Setup: Copilot X is available within Visual Studio Code or GitHub Codespaces. Make sure you have one of these environments read.

2. Installing GitHub Copilot X in Visual Studio Code
 1. Install VS Code:

 * If you don’t already have VS Code installed, download and install it from [here](https://code.visualstudio.com/).
 2. Enable GitHub Copilot X Extension:

 * In VS Code, open the Extensions panel (Ctrl + Shift + X).
 * Search for GitHub Copilot and install it. The latest version should include Copilot X features if you have access.
 3. Sign In to GitHub:

 * After installing the extension, click on the GitHub icon in the bottom-left corner of VS Code.
 * Log in to your GitHub account to authenticate Copilot X.
 4. Enable Copilot X:

 * Once logged in, you may need to enable Copilot X from the GitHub Copilot settings or join the beta program if it’s still in a limited release.
3. Using GitHub Copilot X in Codespaces
 1. Accessing a Codespace:

 * Navigate to your repository in GitHub.
 * Click the Code button and choose Create Codespace on main.
 * This will open your repository in GitHub Codespaces with VS Code-like functionality.
 2. Enable Copilot X:

* Similar to VS Code, once inside the Codespace, ensure the GitHub Copilot extension is installed.
* Log in to GitHub within the Codespace to start using Copilot X.

****Troubleshooting****
Here are some common issues and troubleshooting tips for GitHub Copilot X:

1. Issue: Copilot X is not making any suggestions.

* Solution: Make sure you are logged into your GitHub account, and the Copilot extension is enabled. If using Codespaces, check your internet connection and GitHub subscription.
2. Issue: Poor code suggestions.

* Solution: Copilot X may sometimes provide inaccurate or incomplete suggestions. If this happens, rephrase your code or ask for alternative suggestions.
3. Issue: Copilot X is unavailable in my environment.

* Solution: Ensure that your subscription or access includes GitHub Copilot X features. It may still be in a limited beta in some regions.
This documentation provides a comprehensive overview of GitHub Copilot X and how to use it effectively in your development environment.

Learm more about copilot x: https:[GitHub Copilot](https://docs.github.com/en/copilot)

## Actions
Role:
GitHub Actions allows you to automate your development workflows directly within GitHub. You can create workflows that automatically run tests, build applications, or deploy code whenever specific events occur, such as pushing code or opening a pull request. This reduces manual work and helps maintain code quality.

### Choosing and using a workflow template
1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click  Actions.<br>

![](https://docs.github.com/assets/cb-12958/mw-1440/images/help/repository/actions-tab-global-nav-update.webp)<br>

3. If you already have a workflow in your repository, click New workflow.

4. The "Choose a workflow" page shows a selection of recommended workflow templates. Find the workflow template that you want to use, then click Configure. To help you find the workflow template that you want, you can search for keywords or filter by category.

5. If the workflow template contains comments detailing additional setup steps, follow these steps.

6. There are guides to accompany many of the workflow templates for building and testing projects. For more information, see "[Building and testing](https://docs.github.com/en/actions/automating-builds-and-tests)."

7. Some workflow templates use secrets. For example, ${{ secrets.npm_token }}. If the workflow template uses a secret, store the value described in the secret name as a secret in your repository. For more information, see "[Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions)."

8. Optionally, make additional changes. For example, you might want to change the value of on to change when the workflow runs.

9. Click Start commit.

10. Write a commit message and decide whether to commit directly to the default branch or to open a pull request.

### Running a workflow
1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click  Actions.<br>

![](https://docs.github.com/assets/cb-12958/mw-1440/images/help/repository/actions-tab-global-nav-update.webp)<br>

3. In the left sidebar, click the name of the workflow you want to run.<br>

![](https://docs.github.com/assets/cb-60473/mw-1440/images/help/repository/actions-select-workflow-2022.webp)<br>

4. Above the list of workflow runs, click the Run workflow button.<br>

![](https://docs.github.com/assets/cb-52943/mw-1440/images/help/actions/actions-workflow-dispatch.webp)<br>

5. Select the Branch dropdown menu and click a branch to run the workflow on.

6. If the workflow requires input, fill in the fields.

6.Click Run workflow.

### getting Started with GitHub Actions
1. Enabling GitHub Actions in Your Repository
* To start using GitHub Actions, you don’t need to install any additional software. GitHub Actions is built into GitHub, and all you need is a GitHub repository.

1. Navigate to the repository:

* Go to your GitHub repository where you want to set up the Actions workflow.
2. Create a .github/workflows directory:

* In the root of your repository, create a .github/workflows directory if it doesn’t already exist.
3. Add a new workflow file:

* Inside the .github/workflows directory, add a YAML file (e.g., ci.yml) to define your workflow.

### Creating custom actions
You can create custom actions to meet the specific needs of your workflows. Custom actions are typically stored in a GitHub repository and can be reused across different workflows or even shared publicly.

1. Creating a Custom Action
**Custom actions can be written in**

* JavaScript (or any other programming language using Docker)
* Composite actions (which combine existing actions into a reusable unit)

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

## Discussions
GitHub Discussions is a collaborative communication forum for the community around an open source or internal project. Discussions are for conversations that need to be transparent and accessible but do not need to be tracked on a project and are not related to code, unlike GitHub Issues. Discussions enable fluid, open conversation in a public forum.

Discussions give a space for more collaborative conversations by connecting and giving a more centralized area to connect and find information.

### Enabling GitHub Discussions on your repository

Repository owners and people with write access can enable GitHub Discussions for a community on their public and private repositories. The visibility of a discussion is inherited from the repository the discussion is created in.

When you first enable GitHub Discussions, you will be invited to configure a welcome post.

1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click  Settings.<br>

![](https://docs.github.com/assets/cb-51103/mw-1440/images/help/discussions/public-repo-settings-global-nav-update.webp)<br>

3. Scroll down to the "Features" section and click Set up discussions.<br>

![](https://docs.github.com/assets/cb-36396/mw-1440/images/help/discussions/setup-discussions-button.webp)<br>

4. Under "Start a new discussion," edit the template to align with the resources and tone you want to set for your community.

5. Click Start discussion.

### Enabling GitHub Discussions on your organization

1. On GitHub, navigate to the main page of your organization.

2. Under your organization name, click  Settings.<br>

![](https://docs.github.com/assets/cb-49309/mw-1440/images/help/discussions/org-settings-global-nav-update.webp)<br>

3. Under "Discussions", select Enable discussions for this organization.

4. Use the dropdown menu to select a repository to use as the source repository for your organization discussions.

5. Click Save.

### Creating a new discussion
Any authenticated user who can view the repository can create a discussion in that repository. Similarly, since organization discussions are based on a source repository, any authenticated user who can view the source repository can create a discussion in that organization.

1. On GitHub, navigate to the main page of the repository or organization where you want to start a discussion.

2. Under your repository or organization name, click  Discussions.<br>

![](https://docs.github.com/assets/cb-51242/mw-1440/images/help/discussions/repository-discussions-tab-global-nav-update.webp)<br>

3. On the right side of the page, click New discussion.

4. Select a discussion category by clicking Get started.<br>

![](https://docs.github.com/assets/cb-39943/mw-1440/images/help/discussions/new-discussion-select-category-dropdown-menu.webp)<br.

5. Under "Discussion title", type a title for your discussion, and under "Write", type the body of your discussion.<br>

![](https://docs.github.com/assets/cb-64280/mw-1440/images/help/discussions/new-discussion-title-and-body-fields.webp)<br>

6. Click Start discussion.

### Creating a new poll
Any authenticated user who can view a repository can create a poll. Similarly, since organization discussions are based on a source repository, any authenticated user who can view the source repository can create a poll in that organization.

1. On GitHub, navigate to the main page of the repository.

2. Under your repository or organization name, click  Discussions.<br>

![](https://docs.github.com/assets/cb-51242/mw-1440/images/help/discussions/repository-discussions-tab-global-nav-update.webp)<br>

3. In the list of categories, click Polls.<br>

![](https://docs.github.com/assets/cb-29999/mw-1440/images/help/discussions/poll-category.webp)<br>

4. On the right, click New discussion.

5. Under "Discussion title", type a title and optionally, under "Write", type a body for your poll.<br>

![](https://docs.github.com/assets/cb-58100/mw-1440/images/help/discussions/new-poll-title-and-body-fields.webp)<br>

6. Under "Poll question", type a question for your poll.

7. Under "Poll options", type at least two options for your poll.

8. Optionally, to add an extra poll option, click  Add an option.<br>

![](https://docs.github.com/assets/cb-11533/mw-1440/images/help/discussions/new-poll-add-option.webp)<br>

9. Click Start poll.

Learn more about Discussions:[Discussions](https://docs.github.com/en/discussions)

## Issues
Issues are a powerful way to track tasks, bugs, and feature requests. Each issue can have labels, assignees, and milestones, making it easy to categorize and prioritize work. Team members can comment on issues to discuss them, which keeps all relevant information in one place.

### Opening a blank issue
First, create an issue. There are multiple ways to create an issue; you can choose the most convenient method for your workflow. This example will use the GitHub UI. For more information about other ways to create an issue, see "[Creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue)."

1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click  Issues.<br>
![](https://docs.github.com/assets/cb-51267/mw-1440/images/help/repository/repo-tabs-issues-global-nav-update.webp)<br>

3. Click New issue.

4. In this example, we will start with a blank issue. Your repository may use issue templates and issue forms to encourage contributors to provide specific information. If your repository uses issue templates, click Open a blank issue.

### Adding labels
Add a label to categorize your issue. For example, you might use a bug label and a good first issue label to indicate that an issue is a bug that a first-time contributor could pick up. Users can filter issues by label to find all issues that have a specific label.

You can use the default labels, or you can create a new label. For more information, see "[Managing labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels)." <br>

![](https://docs.github.com/assets/cb-120194/mw-1440/images/help/issues/issue-with-label.webp)<br>

### Adding milestones
You can add a milestone to track the issue as part of a date based target. A milestone will show the progress of the issues as the target date approaches. For more information, see "[About milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones)."

![](https://docs.github.com/assets/cb-120118/mw-1440/images/help/issues/issue-milestone.webp)<br>

### Assigning the issue
To communicate responsibility, you can assign the issue to a member of your organization. For more information, see "[Assigning issues and pull requests to other GitHub users](https://docs.github.com/en/issues/tracking-your-work-with-issues/assigning-issues-and-pull-requests-to-other-github-users)." <br>

![](https://docs.github.com/assets/cb-119861/mw-1440/images/help/issues/issue-assignees.webp)<br>

### Adding issue to the project
You can add the issue to an existing project and populate metadata for the project. For more information about projects, see "[About Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)." <br>

![](https://docs.github.com/assets/cb-120012/mw-1440/images/help/issues/issue-project.webp)<br>

### Submitting the issue 
Click Submit new issue to create your issue. You can edit any of the above fields after creating the issue. Your issue has a unique URL that you can share with team members, or reference in other issues or pull requests.


Key Benefits:

* Structured way to manage project tasks.
* Easy categorization and prioritization.
* Enhances communication among team members.

Use Cases:

* Reporting bugs or feature requests.
* Keeping track of tasks in a project.
* Using templates to standardize issue reporting.
* Example: A user discovers a bug in the application and creates an issue with a detailed description and steps to reproduce the error. The development team can then prioritize and assign the issue accordingly.<br/>

Learn More about issues: [Issues](https://docs.github.com/en/issues)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/issues
```

## Pull Requests
###
Pull requests (PRs) are a core component of collaboration on GitHub. When a developer wants to propose changes to a repository, they create a pull request. This allows team members to review the changes, leave comments, and discuss the implementation before merging the code into the main branch. PRs also track the history of discussions and changes, making it easier to understand why specific decisions were made.

### Git Pull Request

A pull request is a request to merge changes from one branch into another branch in a Git repository. Typically, pull requests are used in collaborative workflows where multiple developers work on different features or fixes in separate branches. A pull request allows the team to review and discuss the proposed changes before they are merged into the main branch.

Pull requests can be created on platforms like GitHub, GitLab, Bitbucket, and others, where they are often combined with code review tools and CI/CD pipelines.

Pull requests offer several benefits:

* Code Review: They provide peer reviews, allowing team members to review code, suggest improvements, and catch bugs before code is merged.
* Collaboration: Pull requests provide a space for discussion, where developers can give feedback, discuss design choices, and agree on changes.
* Ensuring Code Quality: Automated tests and CI/CD pipelines can be integrated with pull requests to ensure that only passing code is merged.
* Tracking Changes: Pull requests provide a history of changes, making it easy to track why and when certain changes were made.

### Working of Pull Requests 
* Create a Feature Branch: Developers create a new branch from the main branch (e.g., main or master) to work on a specific feature or fix.
* Develop and Commit Changes: Code changes are made and committed to the feature branch.
* Push the Branch to the Remote Repository: The feature branch is pushed to the remote repository (e.g., GitHub).
* Create a Pull Request: A pull request is created to merge the feature branch into the target branch (often main).
* Review and Discussion: Team members review the changes, suggest modifications, and discuss the code.
* Address Feedback: The author makes the requested changes and updates the pull request.

### Creation of a Pull Request 
**Step 1: Creating a Pull Request on GitHub**
1. Push Your Feature Branch to GitHub:
```bash
 git push origin feature-branch

```
2. Navigate to Your Repository on GitHub:

* Go to the repository page where you pushed your branch.

3. Click on “Pull Requests” Tab:

* On the repository’s page, click the “Pull Requests” tab.

4. Click “New Pull Request”:

* GitHub will suggest comparing your feature branch with the base branch (e.g., main). Click “New Pull Request.”

5. Select Base and Compare Branches:

* Base branch: The branch you want to merge into (e.g., main).
* Compare branch: The branch you want to merge (e.g., feature-branch).
6. Review Changes and Add Details:

* Review the changes, add a title and description for the pull request, and include relevant context.

7. Submit the Pull Request:

* Click “Create Pull Request” to submit it. Team members can now review, discuss, and approve your pull request.

**Step 2: Creating a Pull Request on GitLab**

In GitLab, pull requests are called “Merge Requests.”

1. Push Your Feature Branch to GitLab:
```bash
 git push origin feature-branch

```
2. Navigate to Your Repository on GitLab:

* Go to the repository page where you pushed your branch.

3. Click on “Merge Requests” Tab:

* On the repository’s page, click the “Merge Requests” tab.

4. Click “New Merge Request”:

* GitLab will prompt you to select the source and target branches.

5. Select Source and Target Branches:

* Source branch: The branch with the changes (e.g., feature-branch).
* Target branch: The branch you want to merge into (e.g., main).
6. Review and Add Details:

* Add a title, description, and any relevant tags or assignees for the merge request.

7. Submit the Merge Request:

* Click “Create Merge Request” to submit it.

### Reviewing and Managing Pull Requests
Pull requests are more than just code merges—they involve collaboration and code quality checks.

Code Reviews
Code reviews are an important part of the pull request process.

* Reviewers Leave Comments: Team members review the code and leave comments on specific lines, suggest changes, or ask questions.
* Discussions: Developers discuss the code and decide on improvements or design changes.
* Approvals: Once the code is satisfactory, reviewers approve the pull request.
### Resolving Conflicts
If there are conflicts between the branches, GitHub or GitLab will flag the pull request as “Conflicting.” The author needs to resolve these conflicts before merging.

Steps to Resolve Conflicts:
1. Fetch the latest changes from the base branch
```bash
git fetch origin
```
2. Merge the base branch into your feature branch locally
```bash
git checkout feature-branch
git merge origin/main
```
3. Resolve any conflicts manually, commit the changes, and push the branch again.

4. The pull request will automatically update with the resolved conflicts.

### Merging a Pull Request
Once the pull request is reviewed, approved, and conflicts are resolved, it’s time to merge it.

GitHub and GitLab provide multiple merging options:

* Merge Commit: Creates a merge commit that keeps the full history of changes.
* Squash and Merge: Combines all commits into a single commit, cleaning up the commit history.
* Rebase and Merge: Rebases the changes on top of the base branch, creating a linear history.

Select the merge option that best suits your project’s workflow.

Use Cases:

* Code reviews where team members can provide feedback on proposed changes.
* Highlighting specific lines of code that require attention or clarification.
* Merging features incrementally while maintaining a stable codebase.
* Example: A developer adds a new feature to a web application and submits a pull request. Team members review the code, suggest improvements, and discuss the implementation before approving and merging.<br/>

Learn More about pull requests: [Pull Requests](https://docs.github.com/en/pull-requests)

```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/pulls
```



