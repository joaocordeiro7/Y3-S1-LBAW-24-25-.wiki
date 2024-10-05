# ER: Requirements Specification Component

> Project vision.

## A1: Project Name

> The Bulletin is a web-based platform designed to enhance how users interact with and manage news. In an era where people want more control over the news they consume and share, this system allows readers and contributors to submit, vote on, and discuss news. The motivation behind The Bulletin is to foster a collaborative environment where users can shape the news narrative, creating a democratic platform driven by community engagement.

> The main goal of The Bulletin is to create a space where users can actively participate in news creation and discussion. It aims to allow users to filter news based on friendships and interests, vote on content to influence its visibility, and maintain a vibrant and respectful community through reputation systems and reporting mechanisms. System managers will ensure content moderation and platform integrity.

> The platform enables users to submit news, vote on news items and comments, and engage with others through discussions. It offers personalized news feeds, advanced search functionality, and the ability to follow specific tags or users. The system includes voting mechanisms that affect user reputation and provides reporting tools for inappropriate content. Designed for all devices, it ensures a smooth user experience across desktop and mobile platforms.

> There are two main user groups: common users and system managers. Common users can contribute news, vote, comment, and follow other users and tags, while system managers handle moderation and content reports. Guests can browse news but have limited interaction. Each group has clear access to features, ensuring the platform functions smoothly for all types of users.


---


## A2: Actors and User stories

> Brief presentation of the artifact goals.


### 1. Actors

![Screenshot_from_2024-10-04_17-17-17](uploads/85384bfba56856c0c447c59e3432b8bc/Screenshot_from_2024-10-04_17-17-17.png)
| Identifier     | Description                      |
| -------------- | -------------------------------- |
| User           | A general term for individuals who access the platform to browse public news content. Users may be either authenticated or unauthenticated. Unauthenticated users can only view content but have no interaction capabilities. |
| Visitor        | An unauthenticated user who can browse public news but cannot interact with content. Visitors have the option to register or sign in to unlock interaction features like commenting and voting. |
| Reader         | An authenticated user who can fully interact with the platform by voting on, commenting on, and following news articles and other users. Readers primarily consume content but can engage with it through various interactions. They can potentially become authors by submitting news articles. |
| Author         | A Reader who has published at least one news article. Authors can create, edit, and manage their own content in addition to all regular Reader functionalities (voting, commenting, following users). The distinction of Author only comes into play once a Reader contributes content to the platform. |
| System Manager | An authenticated user with extended privileges, responsible for overseeing user management, content moderation, and handling reports or appeals. System Managers have all the capabilities of regular users (Reader/Author) but also ensure the platform functions correctly through supervisory tasks. |


### 2. User Stories

> User stories organized by actor.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).
> Below is a template for presenting the user stories.


System Manager
| Identifier   | Name      | Priority    | Responsible        | Description                                           |
| ------------ | --------- | ----------- | ------------------ | ----------------------------------------------------- |
|  US01        | Delete Accounts | Medium      | John Doe           | As an System Manager, I want to be able to delete user accounts, so that I can ban accounts from the site. |
|  US02        | Block Users | Medium      | John Doe           | As an System Manager, I want to block users, so that I can stop them from posting. |
|  US03        | Unblock Users | Medium      | John Doe           | As a System Manager, I want to unblock users, so that they can post again. |
|  US04        | Administer Accounts | High        | John Doe           | As a System Manager, I want to administer user accounts, so that I can create, view and edit them. |
|  US05        | Administrator Account | Medium      | John Doe           | As a System Manager, I want to have an administrator account, so that I can have access to extra features beyond those available to users. |
|  US06        | Delete News | Low         | Francisco Alves    | As a System Manager, I want to delete a news item, so that I can moderate the site. |
|  US07        | Manage Topic Proposals | Medium      | John Doe           | As a System Manager, I want to manage topic proposals, so that I can ensure only appropriate and relevant topics are approved for the platform. |
|  US08        | Manage Reports | Low         | John Doe           | As a System Manager, I want to manage content/user reports, so that I can investigate and take action on reports so the platform remains a safe and productive environment. |


#### 2.1. Actor 1

#### 2.2. Actor 2

#### 2.N. Actor n


### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

#### 3.2. Technical requirements

#### 3.3. Restrictions


---


## A3: Information Architecture

> Brief presentation of the artifact goals.


### 1. Sitemap

> Sitemap presenting the overall structure of the web application.  
> Each page must be identified in the sitemap.  
> Multiple instances of the same page (e.g. student profile in SIGARRA) are presented as page stacks.


### 2. Wireframes

> Wireframes for, at least, two main pages of the web application.
> Do not include trivial use cases (e.g. about page, contacts).


#### UIxx: Page Name

#### UIxx: Page Name


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ...

***
GROUP104, 09/10/2024

* João Cordeiro, 
* Luana Lima, 
* Miguel Neri,
* Rafael Campeão, 