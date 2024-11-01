# Introduction to GitHub features

GitHub has become an essential platform for developers and teams, providing a collaborative environment, from code review and project management to automation and security, these features empower teams to collaborate effectively and maintain high-quality code.

## Features

- [1 Codespace](#1-Codespace)
  * 1.1 Codespace setup
  * 1.2 Codespace usages
- [2 Pages](#2-Pages)
  * 2.1 Steps to Host website in gitHub
  * 2.2 Usages for pages in Github
- [3 Wiki](#3-Wiki)
  * 3.1 Wiki setup
  * 3.2 Wiki usages
- [4 GitHub Copilot](#4-GitHub-Copilot)
  * 4.1 Setup for github copilot
  * 4.2 Enabling gitHub copilot in your IDE
  * 4.3 Using gitHub copilot
- [5 Copilot X](#5-Copilot-X)
  * 5.1 Copilot X setup
  * 5.2 Copilot X usage
- [6 Actions](#6-Actions)
  * 6.1 Actions setup
  * 6.2 Running a workflow
  * 6.3 Actions usages in gitHub
- [7 Projects](#7-Projects)
  * 7.1 Setup for projects
  * 7.2 Usage for projects
- [8 Discussions](#8-Discussions)
  * 8.1 Creating a discussion
  * 8.2 General discussions
  * 8.3 Q&A discussions
  * 8.4 Announcements
  * 8.5 Ideas
  * 8.6 Polls
  * 8.7 Discussions usages
- [9 Issues](#9-Issues)
  * 9.1 Creating an issue
  * 9.2 Issues usages
- [10 Pull Requests](#10-Pull-Requests)
  * 10.1 Creating a pull request
  * 10.2 Reviewing a pull request
  * 10.3 Merging a pull request
  * 10.4 Resolving merge conflicts
  * 10.5 Pull request usages

# 1 Codespace

**Role:** Cloud-based development environment.

GitHub Codespaces is a **cloud-based development environment** that allows you to code directly in your web browser without needing to set up a local development environment.

## 1.1 Codespace Setup

1. **Navigate to the GitHub Repository**
   - Go to the GitHub repository you want to work on.
   ![Navigation to repository](https://private-user-images.githubusercontent.com/180589089/376441856-4c4efea6-bfd6-403a-bba0-8808055ff089.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjg5NjE1NzMsIm5iZiI6MTcyODk2MTI3MywicGF0aCI6Ii8xODA1ODkwODkvMzc2NDQxODU2LTRjNGVmZWE2LWJmZDYtNDAzYS1iYmEwLTg4MDgwNTVmZjA4OS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDE1JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAxNVQwMzAxMTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hNDA4OTU4ZTc3ZGQ3ZTdmN2Q2OGM1YWQwZDFhZDkwODhjYWMzMGQ5ZDhmNmY5MjA0ZjgwZDk3ZDhmZWYyNWQzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.kjoiDZirChJquDZXzrGT_xkLNDJWOfCu2lRANWhQESk)
   <p align="center">Image 1: Navigation to repository</p>

2. **Open the Codespaces Tab**
   - Click the green **"Code"** button, then select the **"Codespaces"** tab.
   ![Selection of codespace](https://private-user-images.githubusercontent.com/180589089/376441861-d3847e5f-dafb-45b4-ab03-250426e95b93.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjg5NjE1NzMsIm5iZiI6MTcyODk2MTI3MywicGF0aCI6Ii8xODA1ODkwODkvMzc2NDQxODYxLWQzODQ3ZTVmLWRhZmItNDViNC1hYjAzLTI1MDQyNmU5NWI5My5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDE1JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAxNVQwMzAxMTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jNmUwNjE5ZmQ3ZjBiN2FiYTllMzk2NDliZTc1OWI1MjUxOTEyOTNkNGE0YmY5NTYxOGU1MDRjYTRkYjYyZDZlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.9oWLYYUcdZALtIjxkcRNGe4neyGYt_wLUTKYYiLWQtk)
   <p align="center">Image 2: Selection of codespace</p>

3. **Create a New Codespace**
   - Click **"Create codespace on main"** (or your chosen branch).
   ![Codespace creation](https://private-user-images.githubusercontent.com/180589089/376441861-d3847e5f-dafb-45b4-ab03-250426e95b93.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjg5NjE1NzMsIm5iZiI6MTcyODk2MTI3MywicGF0aCI6Ii8xODA1ODkwODkvMzc2NDQxODYxLWQzODQ3ZTVmLWRhZmItNDViNC1hYjAzLTI1MDQyNmU5NWI5My5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDE1JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAxNVQwMzAxMTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jNmUwNjE5ZmQ3ZjBiN2FiYTllMzk2NDliZTc1OWI1MjUxOTEyOTNkNGE0YmY5NTYxOGU1MDRjYTRkYjYyZDZlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.9oWLYYUcdZALtIjxkcRNGe4neyGYt_wLUTKYYiLWQtk)
   <p align="center">Image 3: Codespace creation</p>

4. **Wait for the Codespace to be Created**
   - Wait a few moments for GitHub to create and configure your Codespace environment.
   ![Codespace](https://private-user-images.githubusercontent.com/180589089/376441866-1a56b296-4d5f-4c12-b0cd-15d98700080d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjg5NjE1NzMsIm5iZiI6MTcyODk2MTI3MywicGF0aCI6Ii8xODA1ODkwODkvMzc2NDQxODY2LTFhNTZiMjk2LTRkNWYtNGMxMi1iMGNkLTE1ZDk4NzAwMDgwZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDE1JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAxNVQwMzAxMTNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iNjM5ZGE2NGFlOTM2NWVlMTViZTUzNGJjNjlmNzBiMjc4MDQ3MjkzNGMwZTQwZWNlYTg2MThmNjMwZjI0OGY4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.rQtLEiPJuzCKa6IjfbOKAt9SINL3DkaDbUJch8Dj4q4)
   <p align="center">Image 4: Codespace</p>

## 1.2 Codespace Usage

### Running Applications
Once your application starts in Codespaces, it is accessible through specific ports that Codespaces automatically sets up for you, making testing and previewing your application simple and straightforward.

### Accessing Codespaces
You can access Codespaces directly from the GitHub repository page or by using the **GitHub Codespaces extension** in the **Visual Studio Code (VS Code) desktop app**.

### Key Features and Benefits
- **Instant Setup**: Codespaces eliminates the need for setting up a local development environment, allowing developers to start coding quickly.
- **Consistent Development Environment**: Codespaces provides a uniform setup for all team members, helping to avoid compatibility issues and making onboarding easier.
- **Ideal for Team Collaboration**: Codespaces enables smooth team collaboration by allowing easy code sharing, reviewing, and testing in a shared workspace.
- **Automatic Cloning**: The repository is automatically cloned into your Codespace upon creation.
- **Port Access**: Once the application runs, it can be accessed through the specified port.

### Integration with VS Code
- **Direct Access**: Codespaces can be accessed directly from the GitHub repository page or by using the Codespaces extension in the VS Code desktop app.
- **Code Analysis**: Codespaces can analyze your code and the environment in its containerized setup, helping to maintain a consistent environment and making it quicker to identify and resolve issues.
- **Seamless VS Code Integration**: Codespaces works smoothly with Visual Studio Code, functioning like an extension. Developers can use familiar shortcuts, tools, and settings, simplifying the transition to Codespaces.

### Collaboration Features
- **Live Review and Testing**: Codespaces supports real-time code review and testing, making it easier for developers to share feedback and implement suggestions collaboratively.
![](https://private-user-images.githubusercontent.com/180589089/376930325-938fb4d0-6876-45b4-8bc9-bbbdf270d2ac.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjkwNjI3NjUsIm5iZiI6MTcyOTA2MjQ2NSwicGF0aCI6Ii8xODA1ODkwODkvMzc2OTMwMzI1LTkzOGZiNGQwLTY4NzYtNDViNC04YmM5LWJiYmRmMjcwZDJhYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAxNlQwNzA3NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kMmI1NDFiZWEzOWJmMDY0ZmZiZmFiMzFiMGI0MGU2NDBiNzNhZWM3ODMyNDg0ZDQyMTcxNjVjNzI2NGNlYzY1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.2IRceIniDq1JOD7MVqbNEWvBhds2Ed0abNtiWXJhmbU)
<p align="center">Image 5: Codespace in VS code</p</br>

# 2 Pages

**Role:** Host project website

GitHub Pages allows you to host static websites directly from your GitHub repositories. This feature enables you to showcase your projects, create documentation, or build personal websites without needing a separate hosting service.

## 2.1 Steps to Host a Website on GitHub Pages

Follow these steps carefully to set up GitHub Pages:

1. **Go to Settings**
   - Navigate to the **Settings** tab of your GitHub repository
   - Scroll down to the **GitHub Pages** section

2. **Access GitHub Pages Configuration**
   - Click on the **"check it out here"** link to access the GitHub Pages settings

3. **Select a Branch**
   - In the dropdown menu (currently showing "None"), select your branch (e.g., `master` or `main`)

4. **Save and Retrieve URL**
   - Click **Save**
   - A URL will appear at the top in the format: `https://<username>.github.io/<repository-name>`
   - This is the URL for your hosted webpage

5. **Completion**
   - Congratulations! You have successfully hosted your first web page for free on GitHub Pages

![](https://private-user-images.githubusercontent.com/180589089/377346217-a7a6af3d-3b8d-4f53-ac2a-efdfc977df46.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjkxNDgzNDAsIm5iZiI6MTcyOTE0ODA0MCwicGF0aCI6Ii8xODA1ODkwODkvMzc3MzQ2MjE3LWE3YTZhZjNkLTNiOGQtNGY1My1hYzJhLWVmZGZjOTc3ZGY0Ni5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDE3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAxN1QwNjU0MDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0yMDRiYTQyYjQ0Y2JjMDY1N2FkMDFkMjJmZjdjMWE1NmQwY2UxODZhMTEwZTEzOTQ0OGEyOTA3NzQ1MzkyYzQ1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.570dl4nngjC3NJ03CmLA1VT41alOwaTMGcH6NpUYIH0)
<p align="center">Image 6: Deployment Pages</p>

## 2.2 Uses for GitHub Pages

GitHub Pages provides a versatile platform for hosting various project resources. Here are some recommended uses:

1. **Project Overview**
   - Describe the project, its purpose, and main features
   - Include screenshots or demos of your project in action

2. **Setup Instructions**
   - Provide clear, step-by-step directions for setting up the project on a local machine
   - Include any prerequisites or dependencies required

3. **Usage Documentation**
   - Explain how to use the project, including:
     - Command-line options
     - API details
     - Code examples
   - Consider adding a FAQ section for common questions

4. **Coding Standards**
   - Share practices and coding standards that team members should follow
   - Include style guides and best practices specific to your project

5. **Meeting Records**
   - Keep a record of discussions and decisions made during team meetings
   - Use this to track project progress and important milestones

6. **Topic-Specific Guides**
   - Create helpful guides on topics related to the project or technologies used
   - This can include tutorials, how-tos, and troubleshooting guides

7. **Feature Suggestions**
   - Maintain a list of suggested features and improvements where users can add their ideas
   - Use this to gather feedback and prioritize future development

8. **Contributor Guidelines**
   - Provide information for new contributors on how to get involved
   - Include guidelines for:
     - Reporting issues
     - Suggesting features
     - Submitting pull requests

9. **Contact Information**
   - Include details on how to reach project maintainers or support channels
   - Consider adding links to social media or community forums

10. **Changelog**
    - Maintain a list of changes, updates, and fixes for each project version
    - This helps users stay informed about new features and improvements

![](https://private-user-images.githubusercontent.com/180589089/377347917-91007d25-c578-45b1-b6f1-ba4f7944db46.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjkxNDg2NzAsIm5iZiI6MTcyOTE0ODM3MCwicGF0aCI6Ii8xODA1ODkwODkvMzc3MzQ3OTE3LTkxMDA3ZDI1LWM1NzgtNDViMS1iNmYxLWJhNGY3OTQ0ZGI0Ni5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDE3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAxN1QwNjU5MzBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03ZTllODk0NzUwNzllMzdlOTk4Mjc1ZjlkZTBkMGVjNzZkODZmNmM1NThmMjg5NDIzNTU5OGQwOWE3YjgzNWE4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.7mBsB33wn6wMEuwMuAxaCwR7_VGK0wnQLXbb1cVnSZ8)
<p align="center">Image 7: Textbook chatbot homepage</p>

## 2.3 Best Practices for GitHub Pages

To make the most of GitHub Pages, consider these best practices:

1. **Use a Custom Domain**: Set up a custom domain for a more professional look
2. **Optimize for Mobile**: Ensure your pages are responsive and mobile-friendly
3. **Keep It Updated**: Regularly update your content to keep it relevant and accurate
4. **Use Markdown**: Leverage Markdown for easy formatting and maintenance
5. **Implement SEO**: Use appropriate meta tags and descriptions for better search engine visibility
6. **Track Analytics**: Integrate with tools like Google Analytics to understand your audience
7. **Secure Your Site**: If collecting any user data, ensure you're using HTTPS
8. **Optimize Load Times**: Compress images and minimize CSS/JavaScript for faster loading
9. **Include a Sitemap**: Create a sitemap to help search engines index your content
10. **Accessibility**: Ensure your site is accessible to all users, including those with disabilities

## 2.4 Advanced GitHub Pages Features

Explore these advanced features to enhance your GitHub Pages site:

1. **Jekyll Integration**: Use Jekyll for more complex static site generation
2. **Custom 404 Pages**: Create a custom 404 page for a better user experience
3. **Project Pages**: Create separate pages for different projects within the same repository
4. **Branch-Specific Pages**: Use different branches for staging and production versions of your site
5. **CI/CD Integration**: Implement continuous integration and deployment for your Pages site


