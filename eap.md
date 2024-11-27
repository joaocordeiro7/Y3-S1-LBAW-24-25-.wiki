# EAP: Architecture Specification and Prototype

> The Bulletin is a community-driven news platform that empowers users to submit, vote on, and discuss news stories. It offers personalized feeds based on user interests, enabling people to engage with relevant content while shaping its visibility through voting. With a reputation system that rewards quality contributions and moderation tools to maintain platform integrity, The Bulletin fosters a respectful and collaborative environment. Accessible on all devices, it aims to create a democratic space where users actively participate in curating and discussing the news.

## A7: Web Resources Specification

> This artifact describes the web API to be developed for The Bulletin, detailing the required resources, their properties, and JSON responses. This API includes create, read, update, and delete operations (where applicable) for each resource.

### 1. Overview

| Modules | Description |
|---------|-------------|
| M01: Authentication | Web resources associated with user authentication and registration, with features such as login/logout and registration. |
| M02: User | Web resources associated with user information such as view own and others profile and edit own profile |
| M03: Posts | Web resources assosiated with posts and comments such as create edit and delete news, a detailed page for news items, top news feed and exact match search |
| M04: Administrator | Web resources associated with features required by admins |
| M05: Comments | Web resources associated with comments such as make comments on posts, respond to comments, edit comments, delete comments, upvote and downvote, seeing comments on posts |

### 2. Permissions

| **Code** | **Name** | **Description** |
|----------|----------|-----------------|
| **PUB** | Public | Unauth user |
| **USR** | User | Auth User |
| **BLK** | Blocked | Blocked User |
| **OWN** | Owner | Owner of a post/comment |
| **ADM** | Administrator | Admin of the system |

### 3. OpenAPI Specification

> Section for [The Bulletin OpenAPI specification](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24104/-/blob/main/docs/a7_openapi.yaml)

```yaml
openapi: 3.0.0

...
```

---

## A8: Vertical prototype

> Brief presentation of the artifact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

| User Story reference | Name | Priority | Responsible | Description |
|----------------------|------|----------|-------------|-------------|
| US01 | Register | High | Rafael Campeão | As a visitor, I want to register, so that I can authenticate myself into the system. |
| US02 | Login | High | Rafael Campeão | As a visitor, I want to be able to login, so that I can enter my account and have access privileged information. |
| US03 | Top News Feed | High | Luana Lima | As a user, I want to see the top news feed, so that I can remain up to date with popular topics. |
| US04 | See News Item | High | Rafael Campeão | As a user, I want to see a news item, so that I can read the entire article. |
| US05 | Exact Match Search | High | Miguel Neri | As a user, I want to search for news articles using an exact phrase, so that I can quickly find content that matches my specific query without unrelated results. |
| US06 | Full-Text Search | High | Miguel Neri | As a user, I want to perform a full-text search across all articles, so that I can find content that contains the keywords or phrases I'm looking for within the body of the text. |
| US19 | Logout | High | Luana Lima | As a reader, I want to logout, so that i can leave my account. |
| US20 | Profile Page | High | João Cordeiro | As a reader, I want to have a profile page, so that my information can be displayed. |
| US21 | Edit Profile | High | João Cordeiro | As a reader, I want to be able to edit my profile, so that I can update my profile. |
| US22 | See Other Profiles | High | João Cordeiro | As a reader, I want to see other users profile, so that I can know more about them. |
| US23 | News Item Details | High | Rafael Campeão | As a reader, I want to see a news item details, so that I can see its author, the publication date and the votes. |
| US24 | Other Users News Feeds | High | Luana Lima | As a reader, I want to view other users news feeds, so I can check what they have been writing about. |
| US51 | Create News Item | High | Rafael Campeão | As an author, I want to create a news item, so that I can share my news. |
| US52 | Edit my news | High | Rafael Campeão | As an author, I want to edit the news I post, so that I can correct errors and keep the news up to date. |
| US53 | Delete my news | High | Rafael Campeão | As an author, I want to be able to delete the news I post, so that in case I notice on time that I made a mistake. |
| US57 | Administer Accounts | High | João Cordeiro | As a System Manager, I want to administer user accounts, so that I can create, view and edit them. |

#### 1.2. Implemented Web Resources

> Module M01: Module Authentification

| Web Resource Reference | URL |
|------------------------|-----|
| R101: Login Form | GET /login |
| R102: Login Action | POST /login |
| R103: Logout Action | POST /logout |
| R104: Register Form | GET /register |
| R105: Register Form | POST /register |

> Module M02: Module User

| Web Resource Reference | URL |
|------------------------|-----|
| R201: Show user profile | GET /users/{id} |
| R102: Show edit profile form | GET /users/{id}/edit |
| R203: Edit profile action | POST /api/users/{id}/edit |

> Module M03: Module Posts

| Web Resource Reference | URL |
|------------------------|-----|
| R301: Post creation Form | GET /createPosts |
| R302: Post creation action | POST /api/createPosts |
| R303: Show post | GET /post/{id} |
| R304: Edit post action | POST /post/edit/{id} |
| R305: Delete post action | DELETE /deletePost{id} |
| R306: Search.. |  |

> Module M04: Module Admin

| Web Resource Reference | URL |
|------------------------|-----|
| R401: Show admin dashboard | GET /admin |
| R402: Create new user action | POST /admin/create |
| R403: Edit user profile action | POST /api/admin/edit/{id} |

### 2. Prototype

In this prototype, our primary focus was on implementing the core functionalities of the project. While we didn’t prioritize the visual design, the interface is structured enough to provide a clear sense of the overall layout and ensure easy navigation throughout the website.

Start the docker image: `docker run -d --name lbaw24104 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24104`

Credentials:

* admin user: admin@test.com | password
* regular user: t4@test.com | password

The code is available at https://gitlab.up.pt/lbaw/lbaw2425/lbaw24104

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

GROUP104, 27/11/2024

* João Cordeiro, up202205682@up.pt
* Luana Lima, up202205682@up.pt
* Miguel Neri, up202006475@up.pt
* Rafael Campeão, up202207553@up.pt