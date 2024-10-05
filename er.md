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



#### 2.1. Visitor
| Identifier   | Name      | Priority    | Responsible        | Description                                    |
| ------------ | --------- | ----------- | ------------------ | ----------------------------------------------------- |
|  US01        | Register | High        | John Doe           | As a visitor, I want to register, so that I can authenticate myself into the system. |
|  US02        | Login | High        | John Doe           | As a visitor, I want to be able to login, so that I can enter my account and have access privileged information. |


#### 2.2. User
| Identifier   | Name      | Priority    | Responsible        | Description                                           |
| ------------ | --------- | ----------- | ------------------ | ----------------------------------------------------- |
|  US03        | Top News Feed | High        | John Doe           | As a user, I want to see the top news feed, so that I can remain up to date with popular topics. |
|  US04        | See News Item | High        | John Doe           | As a user, I want to see a news item, so that I can read the entire article. |
|  US05        | Exact Match Search | High        | John Doe           | As a user, I want to search for news articles using an exact phrase, so that I can quickly find content that matches my specific query without unrelated results. |
|  US06        | Full-Text Search | High        | John Doe           | As a user, I want to perform a full-text search across all articles, so that I can find content that contains the keywords or phrases I'm looking for within the body of the text. |
|  US07        | News Items Comments | Medium      | John Doe           | As a user, I want to view news item comments, so that I can see what other people think about that news article. |
|  US08        | Recent News Feed | Medium      | John Doe           | As a user, I want to see the recent news feed, so that I can browse through the most recent topics. |
|  US09        | Search News Items/Comments | Medium      | John Doe           | As a user, I want to be able to search for news items and comments, so that i can easily find what i’m looking for. |
|  US10        | Search over Multiple Atributes | Medium      | John Doe           | As a user, I want to search for news articles using multiple attributes such as title, author, tags, and content, so that I can refine my search and find relevant results based on different criteria. |
|  US11        | Search Filters | Medium      | John Doe           | As a user, I want to apply filters like date, popularity and tags to my search results, so that I can narrow down the results and find the most relevant articles quickly. |
|  US12        | Placeholders in Form Input Fields | Medium      | John Doe           | As a user, I want to see helpful placeholders in form input fields, so that I can understand what information is expected and fill out forms correctly. |
|  US13        | Contextual Error Messages | Medium      | John Doe           | As a user, I want to see clear and specific error messages related to the form field I am interacting with, so that I can easily correct mistakes without confusion. |
|  US14        | Contextual Help | Medium      | John Doe           | As a user, I want to access quick contextual help (such as tooltips or pop-ups) near form inputs or features, so that I can get immediate assistance without leaving the page. |
|  US15        | About Us | Medium      | John Doe           | As a user, I want to access an “About Us” section, so that I can learn more about the platform's mission, values, and the team behind it, helping me trust the platform. |
|  US16        | Main Features | Medium      | John Doe           | As a user, I want to see a clear list or description of the platform’s main features, so that I can quickly understand the key functionalities and decide how to use the platform effectively. |
|  US17        | Contacts | Medium      | John Doe           | As a user, I want to easily find contact information or a contact form, so that I can reach out to the support team or the platform administrators if I need help or have feedback. |
|  US18        | Ordering of Results | Low         | John Doe           | As a user, I want to sort my search results by different criteria such as date, relevance, and popularity, so that I can view the results in the order that is most useful to me. |


#### 2.3. Reader
| Identifier   | Name      | Priority    | Responsible        | Description                                           |
| ------------ | --------- | ----------- | ------------------ | ----------------------------------------------------- |
|  US19        | Logout | High        | John Doe           | As a reader, I want to logout, so that i can leave my account. |
|  US20        | Profile Page | High        | John Doe           | As a reader, I want to have a profile page, so that my information can be displayed. |
|  US21        | Edit Profile | High        | John Doe           | As a reader, I want to be able to edit my profile, so that I can update my profile. |
|  US22        | See Other Profiles | High        | John Doe           | As a reader, I want to see other users profile, so that I can know more about them. |
|  US23        | News Item Details | High        | John Doe           | As a reader, I want to see a news item details, so that I can see its author, the publication date and the votes. |
|  US24        | Other Users News Feeds | High        | John Doe           | As a reader, I want to view other users news feeds, so I can check what they have been writing about. |
|  US25        | Delete My Account | Medium      | John Doe           | As a reader, I want to be able to delete my account, so that the system doesn’t keep my information. |
|  US26        | Password Recovery | Medium      | John Doe           | As a reader, I want to have a password recuperation system, so that I don’t lose my account if I lose my password. |
|  US27        | Profile Picture | Medium      | John Doe           | As a reader, I want to have a profile picture, so that other users can easily recognize me and I can personalize my account, making my interactions on the platform more engaging. |
|  US28        | Personalised Notifications | Medium      | John Doe           | As a reader, I want to have personal notifications, so that keep up to date with my interests. |
|  US29        | Upvote News Items and Comments | Medium      | John Doe           | As a reader, I want to upvote a news item or a comment, so that I can give reputation to the author. |
|  US30        | Downvote News Items and Comments | Medium      | John Doe           | As a reader, I want to downvote a news item or a comment, so that I can take reputation from the author. |
|  US31        | Change Vote on News Item | Medium      | John Doe           | As a reader, I want to be able to remove/change my vote on a news item, so that it correctly represents my opinion in case it changed or if I voted on it by mistake. |
|  US32        | Change Vote on Comment | Medium      | John Doe           | As a reader, I want to be able to remove/change my vote on a comment, so that it correctly represents my opinion in case it changed or if I voted on it by mistake. |
|  US33        | Comment on News Item | Medium      | John Doe           | As a reader, I want to comment on news items, so that I can express my thoughts about the news item in a detailed way. |
|  US34        | See Users Reputation | Medium      | John Doe           | As a reader, I want to see other users reputation, so that i can verify how trustworthy they are. |
|  US35        | See Post Tags | Medium      | John Doe           | As a reader, I want to see the tags of a post, so that I can see if it is within my interests. |
|  US36        | Follow Users | Medium      | John Doe           | As a reader, I want to follow users, so that I can keep up to date with them. |
|  US37        | Unfollow Users | Medium      | John Doe           | As a reader, I want to unfollow, so that they don’t appear in my feed as much. |
|  US38        | Follow Tags | Medium      | John Doe           | As a reader, I want to follow tags, so that I can keep up to date with my interests. |
|  US39        | Unfollow Tags | Medium      | John Doe           | As a reader, I want to unfollow tags, so that they stop appearing on my feed when I lose interest. |
|  US40        | Edit Own Comments | Medium      | John Doe           | As a reader, I want to edit my own comments, so that I can correct errors and add/remove something to my comment. |
|  US41        | Delete Own Comments | Medium      | John Doe           | As a reader, I want to delete my own comments, so that I´m not linked to comments that I no longer identify with or that I regret posting. |
|  US42        | Notification on Voted Comments | Medium      | John Doe           | As a reader, I want to receive notifications when someone votes on my comments, so that I can stay informed about how my contributions are being received. |
|  US43        | Notification on Commented Comments | Medium      | John Doe           | As a reader, I want to receive notifications when someone comments on my comments, so that I can engage with the community as fast as possible and bring life to the topic I'm interested in. |
|  US44        | See Comment Details | Medium      | John Doe           | As a reader, I want to be able to see comment details, so that I know, not only who commented it, but also when was the comment written and how much approval/disapproval did it get. |
|  US45        | Appeal for Unblock | Low         | John Doe           | As a reader, I want to be able to appeal for unblock, so that my account can be unlocked if it has been unfairly blocked. |
|  US46        | Propose News Topics | Low         | John Doe           | As a reader, I want to be able to propose new news topics, so that I can better tailor the website to my liking and make it better and more complete with topics I find interesting and are missing. |
|  US47        | Add to Favorites | Low         | John Doe           | As a reader, I want to be able to add news items to my favorites, so that I can revisit them easily. |
|  US48        | Remove from Favorites | Low         | John Doe           | As a reader, I want to be able to remove news items from my favorites, so that they don’t appear anymore after I lost my interest in them. |
|  US49        | Report News Items and Comments | Low         | John Doe           | As a reader, I want to be able to report news items and comments, so that they get deleted in case they are offensive or inappropriate and the user who posted them is properly  punished. |
|  US50        | Report User | Low         | John Doe           | As a reader, I want to be able to report other users, so that users I find toxic to the website might get banned from it. |


#### 2.4. Author
| Identifier   | Name      | Priority    | Responsible        | Description                                           |
| ------------ | --------- | ----------- | ------------------ | ----------------------------------------------------- |
|  US51        | Create News Item | High        | John Doe           | As an author, I want to create a news item, so that I can share my news. |
|  US52        | Edit my news | High        | John Doe           | As an author, I want to edit the news I post, so that I can correct errors and keep the news up to date. |
|  US53        | Delete my news | High        | John Doe           | As an author, I want to be able to delete the news I post, so that in case I notice on time that I made a mistake. |
|  US54        | Add tags to my news | Medium      | John Doe           | As an author, I want to add tags to my news, so that they go to the correct categories. |
|  US55        | Likes on Posts Notifications | Medium      | John Doe           | As an author, I want to receive notifications when someone likes my post, so that I can stay informed about how my contributions are being received. |
|  US56        | Comments on Posts Notifications | Medium      | John Doe           | As an author, I want to receive notifications when someone comments on my posts, so that I can engage with the community as fast as possible and bring life to the topic I'm interested in. |


#### 2.5. System Manager
| Identifier   | Name      | Priority    | Responsible        | Description                                           |
| ------------ | --------- | ----------- | ------------------ | ----------------------------------------------------- |
|  US57        | Administer Accounts | High        | John Doe           | As a System Manager, I want to administer user accounts, so that I can create, view and edit them. |
|  US58        | Delete Accounts | Medium      | John Doe           | As an System Manager, I want to be able to delete user accounts, so that I can ban accounts from the site. |
|  US59        | Block Users | Medium      | John Doe           | As an System Manager, I want to block users, so that I can stop them from posting. |
|  US60        | Unblock Users | Medium      | John Doe           | As a System Manager, I want to unblock users, so that they can post again. |
|  US61        | Administrator Account | Medium      | John Doe           | As a System Manager, I want to have an administrator account, so that I can have access to extra features beyond those available to users. |
|  US62        | Manage Topic Proposals | Medium      | John Doe           | As a System Manager, I want to manage topic proposals, so that I can ensure only appropriate and relevant topics are approved for the platform. |
|  US63        | Manage Reports | Low         | John Doe           | As a System Manager, I want to manage content/user reports, so that I can investigate and take action on reports so the platform remains a safe and productive environment. |
|  US64        | Delete News | Low         | John Doe           | As a System Manager, I want to delete a news item, so that I can moderate the site. |


### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules
| Identifier | Name                          | Description                                                                                 |
|------------|-------------------------------|---------------------------------------------------------------------------------------------|
| BR.101     | Anonymization on Deletion      | Upon account deletion, shared user data (e.g., comments, votes) is retained but anonymized.  |
| BR.102     | Reputation Influence           | User reputation is determined by the number of likes and dislikes on their posts or comments.|
| BR.103     | Content Deletion Restriction   | Users cannot delete posts or comments if they have received votes or comments from others.   |
| BR.201     | Voting Limitations             | Users can vote on a news item or comment once and cannot vote on their own content.          |
| BR.202     | Following-based Filtering           | Users can filter news based on posts and votes of those they follow, available only with established follower connections. |
| BR.203     | Content Moderation             | Users can report inappropriate news or comments, with System Managers required to review within 72 hours.|
| BR.204     | Reputation Impact              | Low reputation users may have restricted voting privileges until their score improves.       |
#### 3.2. Technical requirements
| Identifier | Name                | Description                                                                                           |
|------------|---------------------|-------------------------------------------------------------------------------------------------------|
| TR.01      | Performance          | The system should have response times shorter than 2 seconds to ensure the user's attention.           |
| TR.02      | Robustness           | The system must be prepared to handle and continue operating when runtime errors occur.                |
| TR.03      | Scalability          | The system must be able to handle an increasing number of users and their actions, including followers and posts. |
| TR.04      | Accessibility        | The system must ensure that everyone can access the pages, regardless of handicap or browser choice.   |
#### 3.3. Restrictions
| Identifier | Name                        | Description                                                                                                      |
|------------|-----------------------------|------------------------------------------------------------------------------------------------------------------|
| R.01       | Content Moderation Capacity  | The system relies on human intervention (System Managers) to handle reports of inappropriate content, which may lead to delays in review and action during high traffic or content reporting peaks. |
| R.02       | Reputation-Based Limitations | Low-reputation users may face restrictions on posting, voting, or commenting, which could lead to user dissatisfaction and reduced platform engagement. |
| R.03       | Deletion of Content          | Posts or comments with votes or responses cannot be deleted by their authors, which may limit a user's ability to retract or remove content they no longer wish to share. |
| R.04       | Scalability Limits           | While the platform is designed for scalability, significant spikes in the number of active users or followers might temporarily degrade performance until additional resources are allocated. |
| R.05       | OAuth/Third-Party Authentication | If integrating third-party services for authentication (like OAuth) is later considered, restrictions could arise from API rate limits, privacy policies, or dependency on external systems’ uptime. |
| R.06       | Data Privacy Regulations     | All user data must comply with data protection laws (such as GDPR), which may limit the collection and use of personal data, and impose requirements on data deletion, consent, and access rights. |
| R.07       | Voting Anonymity             | Voting on news and comments is anonymous, which could lead to potential abuse, such as "downvote brigades" targeting specific content or users. |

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