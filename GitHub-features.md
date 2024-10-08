# Introduction to GitHub features
### 
GitHub has become an essential platform for developers and teams, providing a collaborative environment to manage projects efficiently. With a rich set of features designed to enhance productivity and streamline workflows, GitHub caters to both individual developers and large organizations. From code review and project management to automation and security, these features empower teams to collaborate effectively and maintain high-quality code. Here’s a look at  key features that make GitHub a powerful tool for software development.

## Features
1. [Pages](#Pages)
2. [Wiki](#Wiki)
3. [GitHub Copilot](#GitHub-Copilot)
4. [Copilot X](#Copilot-X)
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

****Cloning wikis to your computer****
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

![](https://private-user-images.githubusercontent.com/180589089/374471862-30a71328-36b8-4f9f-b2a4-24553076c4b9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzU5OTMsIm5iZiI6MTcyODM3NTY5MywicGF0aCI6Ii8xODA1ODkwODkvMzc0NDcxODYyLTMwYTcxMzI4LTM2YjgtNGY5Zi1iMmE0LTI0NTUzMDc2YzRiOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwODIxMzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01ZjMwZjZjZGZkYmJmYmE2NDJhMTIyNzY5YjAzN2UwNzM3NzJkOTcxZDZiMjAyNWNkMDc4NDM2NmQzMDY4MGZjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Abj7Axfp-idVdQYUzjczOgpCILvVMZVsvQtdFtQgiBY)

* In your IDE.
* In GitHub Mobile, as a chat interface.
* On the command line, through the GitHub CLI.
* On the GitHub website.

****Setting up GitHub Copilot****
Prerequisites
* A [GitHub account](https://www.geeksforgeeks.org/creating-repository-in-github/) (Free, Pro, or Enterprise).
* One of the supported IDEs: Visual Studio Code, Neovim, or JetBrains IDEs.
* Basic familiarity with using plugins/extensions in your preferred IDE.

****Installing GitHub Copilot****
1. Visual Studio Code:
* Open the Extensions view (Ctrl+Shift+X).
* Search for “GitHub Copilot”.
* Click “Install” to add GitHub Copilot to your IDE.<br>

****Enabling GitHub Copilot in Your IDE****
After installing, sign in to your GitHub account through the IDE when prompted.
* Authorize GitHub Copilot to access your GitHub account and repositories.
* Enable Copilot by following the setup prompts within the IDE.

****Using GitHub Copilot****
* GitHub Copilot operates within your IDE as a coding assistant.
* As you type, Copilot will suggest code snippets inline.
* You can cycle through suggestions using arrow keys and accept a suggestion by pressing Tab.

Screenshot for the Github Copilot Chat.

![](https://private-user-images.githubusercontent.com/180589089/374466846-303a712d-ab6e-4a54-9c18-42178fd282d4.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzUxMjksIm5iZiI6MTcyODM3NDgyOSwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDY2ODQ2LTMwM2E3MTJkLWFiNmUtNGE1NC05YzE4LTQyMTc4ZmQyODJkNC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwODA3MDlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00YWE1YTYwYTdjY2ZlMzNkNDJmYmUyODJmOTU4NGMwMzZkYWM1MzRlZTk4YjE4NzJjMjFjYWUwYjNkMDBjZDI2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.azp1egPXrN8a6KcDufF-7LJs5Q5k8hHJ6BEqyhXU9WY)

Learn more about GitHub copilot: https:[GitHub Copilot](https://docs.github.com/en/copilot)

## Copilot X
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

Learn more about copilot x: https:[GitHub Copilot](https://docs.github.com/en/copilot)

## Actions
Role:Workflow automation

GitHub Actions plays a crucial role in workflow automation, offering powerful capabilities to streamline development processes and enhance productivity. Here are the key aspects of workflow automation using GitHub Actions.
* Continuous Integration and Continuous Deployment (CI/CD)
* Event-Driven Automation
* Customizable Workflows
* Integration with GitHub Ecosystem
* Cross-Platform Support
* Reusable Components
* Resource Optimization
* Advanced Testing Strategies
* Security and Compliance

****Choosing and using a workflow template****
1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click  Actions.<br>

![](https://private-user-images.githubusercontent.com/180589089/374478340-5e5683f6-82c2-4d52-866b-d4c79d2589c0.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzcwNjEsIm5iZiI6MTcyODM3Njc2MSwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDc4MzQwLTVlNTY4M2Y2LTgyYzItNGQ1Mi04NjZiLWQ0Yzc5ZDI1ODljMC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwODM5MjFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT05YjZjMGM2OTg0MDFhNWI5ZTMwMGZmZDc0ZmQ1ZWIyNGNhMGNhNGMwNzBmYjE3NDQzZmRiNjNmMDFhZGE1YWIxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.WytgytXKgc7nci7skY86h-jyA8-MMCyAOMpIGhoRvf4)

3. If you already have a workflow in your repository, click New workflow.

4. The "Choose a workflow" page shows a selection of recommended workflow templates. Find the workflow template that you want to use, then click Configure. To help you find the workflow template that you want, you can search for keywords or filter by category.

5. If the workflow template contains comments detailing additional setup steps, follow these steps.

6. There are guides to accompany many of the workflow templates for building and testing projects.

7. Some workflow templates use secrets.

8. Optionally, make additional changes. For example, you might want to change the value of on to change when the workflow runs.

9. Click Start commit.

10. Write a commit message and decide whether to commit directly to the default branch or to open a pull request.

****Running a workflow****
1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click  Actions.<br>

3. In the left sidebar, click the name of the workflow you want to run.<br>

4. Above the list of workflow runs, click the Run workflow button.<br>

5. Select the Branch dropdown menu and click a branch to run the workflow on.

6. If the workflow requires input, fill in the fields.

6.Click Run workflow.

Learn More about GitHub actions: [GitHub Actions](https://docs.github.com/en/actions)
```bash

Here's the screenshot for the actions.

![](https://private-user-images.githubusercontent.com/180589089/374479258-1977af52-1bc2-4065-9dd7-250daefd22d4.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzcyMjIsIm5iZiI6MTcyODM3NjkyMiwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDc5MjU4LTE5NzdhZjUyLTFiYzItNDA2NS05ZGQ3LTI1MGRhZWZkMjJkNC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwODQyMDJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0yN2I0M2FjNTlmM2JkZDExNTFlZjk4NDhmMjc2MmMzYjQ0ZTc4NjBkYTM4MWRkNmQwNmZmZGMyNzliZjdkMGMzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.mksmUt2C4-MUk0vb-iNIv7-BxmG5HDokR5NXu57s7WY)
Learn More about GitHub actions: [GitHub Actions](https://docs.github.com/en/actions)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/actions
```

## Projects
Role:Task organization

GitHub Projects offers powerful task organization capabilities for managing work across repositories. 

Key Benefits:

* Visual representation of project status.
* Customizable to fit team workflows.
* Enhances team coordination and transparency.
* GitHub Projects allow teams to create boards to visualize their work. Each project board can contain cards representing issues or pull requests, which can be moved between columns to indicate their status (e.g., To Do, In Progress, Done).

Screenshot for the projects page in Github.

![](https://private-user-images.githubusercontent.com/180589089/374481123-f277650c-96a1-4a16-b0c8-6a56f7fc5126.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzc0OTYsIm5iZiI6MTcyODM3NzE5NiwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDgxMTIzLWYyNzc2NTBjLTk2YTEtNGExNi1iMGM4LTZhNTZmN2ZjNTEyNi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwODQ2MzZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wYjI1Zjg2MjVmMzE2Mjk0OTkwMjg0OThjMDljOWViYjEyOWYxZTVjYzAxM2YwYTNiNTY0MTc4ZjUwM2E3NzZmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.3tZTZLtfJ3BIBcNSO13ka5mlsMeGa1DYqOcKN1aUdeY)

Learn More about projects: [Projects](https://docs.github.com/en/issues/organizing-your-issues/project-boards)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/projects
```

## Discussions
Role:General, Q&A, announcements, Ideas, and polls.

GitHub Discussions offers various categories like general, Q&A, announcements, ideas, and polls to facilitate different types of community interactions. 

****General Discussions****

![](https://private-user-images.githubusercontent.com/180589089/374487726-f7cf1622-0ff4-4522-b2ce-017c79c18613.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzg1MzMsIm5iZiI6MTcyODM3ODIzMywicGF0aCI6Ii8xODA1ODkwODkvMzc0NDg3NzI2LWY3Y2YxNjIyLTBmZjQtNDUyMi1iMmNlLTAxN2M3OWMxODYxMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwOTAzNTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lZGUwMDM4ZGU4Mjk1MzZkMzIzMDJiNGE3ZmJiYmRiZmRkOWJjZmFkYTc5ZTQ5N2M3YmFhYjgxODdjZDk0NzgxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.ocl4oFuPLNFFa5D7bMK1tYsZCEHz4q8_CsCVwGRHTnk)

General discussions serve as a flexible category for various topics.
* They provide a space for open-ended conversations not fitting into other specific categories.
* Community members can use this for introductions, casual conversations, or miscellaneous topics related to the project.
****Q&A Discussions****

![](https://private-user-images.githubusercontent.com/180589089/374487737-ebf2ccf3-add0-41b5-ac8b-0be41013f7b7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzg1MzMsIm5iZiI6MTcyODM3ODIzMywicGF0aCI6Ii8xODA1ODkwODkvMzc0NDg3NzM3LWViZjJjY2YzLWFkZDAtNDFiNS1hYzhiLTBiZTQxMDEzZjdiNy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwOTAzNTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kNjJkNGU5MmFiZTZjNTQ5Zjc0NTU2ZWZkOWQ3MWIwM2Q1ZmRiZDc1ZTI4ZDA4NTk2Yzg3ZjgyZDJiYjE0OTlkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.oYMOhRasCjptG6goxhNdsV4jWlXGaQkKhQ6Jy_FGTsM)

The Q&A category is designed for community support and knowledge sharing:
* Users can ask questions about the project, its usage, or implementation details.
* Community members and maintainers can provide answers, which can be marked as the official solution.
* This helps build a searchable knowledge base for common queries.
****Announcements****

![](https://private-user-images.githubusercontent.com/180589089/374487722-19a94c44-cb20-4021-abef-4e561830d68a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzg1MzMsIm5iZiI6MTcyODM3ODIzMywicGF0aCI6Ii8xODA1ODkwODkvMzc0NDg3NzIyLTE5YTk0YzQ0LWNiMjAtNDAyMS1hYmVmLTRlNTYxODMwZDY4YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwOTAzNTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zM2JhYTFkM2FmNjE5Mjg3MGU0YTNmYWEyNmRmMDA4MGVlZjI0Y2JjYjRhN2NkYWU2M2FlMDgxOTg4NzAyZjBmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.du8NfP2hv0zrBPqCl1Ub3jec1b1rUHFW-QHlnWaD5oA)

The announcements category is used for official project communications:
* Maintainers can share important updates, release notes, or changes in project direction.
* It provides a centralized place for users to stay informed about significant project developments.
****Ideas****

![](https://private-user-images.githubusercontent.com/180589089/374487732-f088b002-feef-4d0c-b729-ff17e1d7fdaa.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzg1MzMsIm5iZiI6MTcyODM3ODIzMywicGF0aCI6Ii8xODA1ODkwODkvMzc0NDg3NzMyLWYwODhiMDAyLWZlZWYtNGQwYy1iNzI5LWZmMTdlMWQ3ZmRhYS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwOTAzNTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iYzAxNDcyODVmOGY3ODE0ZDMyYTUzNGIzNjEwYzQ0YjUyZTNlNWVmNmE1MjY2ODcxNGY2YjVjNjMxNjAzNzA2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.cFhLKGUo2jGa5U4TU1HIr0mzVGcgQiL0yQkVgTaZdE4)

The ideas category encourages community input for project improvement:
* Users can suggest new features, enhancements, or changes to the project.
* It allows for community voting and discussion on proposed ideas before they become formal feature requests.
****Polls****

![](https://private-user-images.githubusercontent.com/180589089/374487734-fcd2a98a-7aba-4a95-9659-a354a1211999.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzg1MzMsIm5iZiI6MTcyODM3ODIzMywicGF0aCI6Ii8xODA1ODkwODkvMzc0NDg3NzM0LWZjZDJhOThhLTdhYmEtNGE5NS05NjU5LWEzNTRhMTIxMTk5OS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwOTAzNTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hMGU5Y2M4NzQyNDJiZDIzZTFhMTJmNWNkNDEyODdkNTQxZTU4NDljM2Q2OGQ3ODg0ZjJkZDQ1MjhiMmYwMjg0JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.msEwNHKYGBEZhIL0olir7BEGS2SeLK3GxcvKv_-qQ6A)

Polls enable quick community feedback on specific topics:
* Maintainers can gather opinions on various aspects of the project, such as feature priorities or design choices.
* It provides a structured way to gauge community sentiment on particular issues.
By utilizing these different discussion categories, GitHub projects can:
* Foster a more engaged and collaborative community.
* Reduce noise in the Issues section by redirecting general queries and ideas to appropriate discussion channels.
* Create a more organized and searchable knowledge base for the project.
* Facilitate better decision-making by involving the community in ideation and feedback processes.
* Implementing these discussion categories effectively can lead to improved project management, better community engagement, and a more robust ecosystem around the GitHub repository.

Learn more about Discussions:[Discussions](https://docs.github.com/en/discussions)

## Issues
Role:Assign tasks, track progress, and communicate.

GitHub Issues provides powerful capabilities for assigning tasks, tracking progress, and facilitating communication within software development projects.

![](https://private-user-images.githubusercontent.com/180589089/374491072-a48eaf4d-ccbb-4f1f-8e22-40e1c18b24e1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzkwNjgsIm5iZiI6MTcyODM3ODc2OCwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDkxMDcyLWE0OGVhZjRkLWNjYmItNGYxZi04ZTIyLTQwZTFjMThiMjRlMS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwOTEyNDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04YTZlYzVkNGNhMjI0NWRlMzJhMjJhMDFkZGU4NmIxYTRhZWZlNDI5OTY1ZGJlYWNmMzkxNTgwYWRlMGU5OTE2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.C2MOwS-T6_SSGUNG3i1A_qXgjZni3qUOl71SZW7cyKQ)
 
****Assigning Tasks****
GitHub Issues allows for efficient task assignment:
* Issues can be assigned to specific team members or collaborators.
* Multiple assignees can be added to an issue for shared responsibility.
* Assignments help clarify ownership and accountability for tasks.
****Tracking Progress****
* Issues offer several ways to track progress:
* Labels can be used to categorize and prioritize issues.
* Milestones allow grouping related issues and tracking progress towards specific goals.
* Project boards provide a visual representation of issue status and workflow.
* Checklists within issues enable breaking down tasks into smaller, trackable steps.
****Communication****
GitHub Issues facilitates effective communication:
* Comments on issues allow for discussions and updates.
* @mentions can be used to notify specific team members.
* Markdown support enables rich formatting of issue descriptions and comments.
* File attachments and images can be added to provide additional context.

Here's the screenshot for the issues page.

![](https://private-user-images.githubusercontent.com/180589089/374491079-d0997db1-c5cb-4ad4-8292-ac03d6fb04d5.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzkwNjgsIm5iZiI6MTcyODM3ODc2OCwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDkxMDc5LWQwOTk3ZGIxLWM1Y2ItNGFkNC04MjkyLWFjMDNkNmZiMDRkNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwOTEyNDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01NmQ5NDQxMzVhODRlZmRjNGMxZjBhNDkxMjAzZTgyMGVlZmUyZGRmYTIzNjYzY2MxNzNlY2EyMjJhNzlhOWJkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.KZ7MExep96c4S9_rSgVJUzqL5We-l6yLMWiSFVCnRRA)

Key Benefits:

* Structured way to manage project tasks.
* Easy categorization and prioritization.
* Enhances communication among team members.

Learn More about issues: [Issues](https://docs.github.com/en/issues)
```bash

https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/issues
```

## Pull Requests
Role:Review and merge changes

GitHub pull requests play a crucial role in reviewing and merging code changes.
****Code Review****
* Pull requests facilitate thorough code review:
* Reviewers can examine proposed changes line by line.
* They can leave comments, suggest specific code modifications, and engage in discussions about the changes.
* Multiple reviewers can collaborate on the review process.
****Review Statuses****
* Reviewers can provide different types of feedback:
* Comment: General feedback without explicit approval or rejection.
* Approve: Indicate that the changes are acceptable and ready to merge.
* Request changes: Suggest that modifications are needed before merging.

****Reviewing and Managing Pull Requests****
Pull requests are more than just code merges—they involve collaboration and code quality checks.
****Code Reviews****
Code reviews are an important part of the pull request process.

* Reviewers Leave Comments: Team members review the code and leave comments on specific lines, suggest changes, or ask questions.
* Discussions: Developers discuss the code and decide on improvements or design changes.
* Approvals: Once the code is satisfactory, reviewers approve the pull request.


****Merging a Pull Request****
Once the pull request is reviewed, approved, and conflicts are resolved, it’s time to merge it.

GitHub and GitLab provide multiple merging options:

* Merge Commit: Creates a merge commit that keeps the full history of changes.
* Squash and Merge: Combines all commits into a single commit, cleaning up the commit history.
* Rebase and Merge: Rebases the changes on top of the base branch, creating a linear history.

Select the merge option that best suits your project’s workflow.

Here's the screenshot for the pull requests.

![](https://private-user-images.githubusercontent.com/180589089/374493964-e2bd9357-ffb9-41ee-b4ad-4e625efd329f.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjgzNzk1MjksIm5iZiI6MTcyODM3OTIyOSwicGF0aCI6Ii8xODA1ODkwODkvMzc0NDkzOTY0LWUyYmQ5MzU3LWZmYjktNDFlZS1iNGFkLTRlNjI1ZWZkMzI5Zi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAwOFQwOTIwMjlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02MGE0ZDk3ZDdlODcwMzVlMzk2MDdlZWYxZGM4MmFiZTY1ODVjNzEzODMwMjVjYmRkMTlmNmI0NTkxNGM4MmNiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Z_hwvUYCVvxwKR3ymRgEISEfSrA-mDcW4maYAAk95pI)

Learn More about pull requests: [Pull Requests](https://docs.github.com/en/pull-requests)

```bash
fhttps://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/pulls
```



