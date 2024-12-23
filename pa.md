# PA: Product and Presentation

> The Bulletin is a community-driven news platform that empowers users to submit, vote on, and discuss news stories. It offers personalized feeds based on user interests, enabling people to engage with relevant content while shaping its visibility through voting. With a reputation system that rewards quality contributions and moderation tools to maintain platform integrity, The Bulletin fosters a respectful and collaborative environment. Accessible on all devices, it aims to create a democratic space where users actively participate in curating and discussing the news.

## A9: Product

> The Bulletin final product represents the implementation of the information system conceptualized in the earlier stages (A1 to A7), utilizing PHP and the Laravel Framework to create dynamic web pages, AJAX for enhanced user experience, and PostgreSQL as the database solution. The Bulletin is a community-driven news platform that empowers users to submit, vote on, and discuss news stories. It offers personalized feeds based on user interests, enabling people to engage with relevant content while shaping its visibility through voting.

### 1. Installation

> The release with the final version of the source code in the group's Git repository is available[ here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2255/-/tags), in PA tag.

> Full Docker command to launch the image available in the group's GitLab Container Registry using the production database:

```
```

### 2. Usage

#### 2.1. Administration Credentials

> Administration URL: URL

| Username | Password |
|----------|----------|
| admin | password |

#### 2.2. User Credentials

| Type | Username | Password |
|------|----------|----------|
| basic account | user 1 | password |
| news editor | user 1 | password |

### 3. Application Help

> Help has been implemented on alert messages and on some static pages, like “Contacts”, “About us” and “Features”. You can access these pages by pressing the buttons in the footer.
>
> Exemple of some of this pages:

![image.png](uploads/da5cc37c0bf352abaeabaae683afd536/image.png){width="702" height="325"}

![image.png](uploads/a3dd4c1dcc7056236abaf15e0da13f44/image.png){width="703" height="318"}

### 4. Input Validation

**Client-Side Validation**

Client-side validation was used to grant users immediate feedback on their input, improving the user experience by reducing errors before submission. We implemented client-side validation using HTML attributes and JavaScript functions, ensuring that most common input errors were caught early.

Example of trying to edit profile leaving a blank username:

![fe_val.png](uploads/e5c671145f0be8f0a19b73f775635f60/fe_val.png)

**Server-Side Validation**

Server-side validation was used to grant reliable validation of all input data, even if client-side mechanisms failed or were bypassed. We used Laravel's built-in tools and custom rules to validate and sanitize data before processing it further.

Example of a back-end input-validation:

![be-laravel.png](uploads/963f8f67800474dc13c4c7079f6a814b/be-laravel.png)

Example of a custom back-end input validation:

![be-custom.png](uploads/9006d5561da6444371862d7e79cd357e/be-custom.png)

### 5. Check Accessibility and Usability

> Provide the results of accessibility and usability tests using the following checklists. Include the results as PDF files in the group's repository. Add individual links to those files here.
>
> Accessibility: 
>
> Accessibility and usability tests were performed using the checklists provided respectively in this links:
>
> https://ux.sapo.pt/checklists/acessibilidade/
>
> https://ux.sapo.pt/checklists/usabilidade/
>
> The results can be accessed here: [accessibility](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24104/-/blob/main/docs/Checklist_de_Acessibilidade_-_SAPO_UX.pdf) and [usability](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24104/-/blob/main/docs/Checklist_de_Usabilidade_-_SAPO_UX.pdf)

### 6. HTML & CSS Validation

> Provide the results of the validation of the HTML and CSS code using the following tools. Include the results as PDF files in the group's repository. Add individual links to those files here.
>
> HTML: https://validator.w3.org/nu/\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\ CSS: https://jigsaw.w3.org/css-validator/

### 7. Revisions to the Project

> Describe the revisions made to the project since the requirements specification stage.

**Database Schema**

* New table for banned users: 'blacklist';
* New table for topic proposals: 'topic_proposals';

**Triggers**

* Update trigger 09 'update_reputation_posts': Updates the reputation of the user who interacted with a post based on upvotes or downvotes (BR02);
* Update trigger 10 ‘update_reputation_comments’: Updates the reputation of the user who interacted with a comment based on upvotes or downvotes (BR02);
* Update trigger 11 'update_reputation_posts_removed_like': Adjusts the user's reputation when a like or dislike is removed from a post (BR02);
* Update trigger 12 ‘update_reputation_comments_removed_like’: Adjusts the user's reputation when a like or dislike is removed from a comment (BR02);
* New trigger 15 'update_reputation_posts_changed_like': Adjusts the user's reputation when a like or dislike is changed from a post (BR02);
* New trigger 16 ‘update_reputation_comments_changed_like’: Adjusts the user's reputation when a like or dislike is cheanged from a comment (BR02);

**User Stories**

New low priority user stories were added:

* US66 - See list of followers and following;
* US67 - Tag page;
* US68 - Reply to a comment;

### 8. Implementation Details

#### 8.1. Libraries Used

* [Mailtrap](https://mailtrap.io/) - for Password Recovery (US26) and Contacts (US17)
* [FontAwesome](https://fontawesome.com/) - for icons and buttons (e.g Profile Page (US20)
* [Bootstrap](https://getbootstrap.com/) - for frontend intuitiveness and responsiveness

#### 8.2 User Stories

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
| US01 | Register | M01: Authentication | High | **Rafael Campeão** | 100% |
| US02 | Login | M01: Authentication | High | **Rafael Campeão** | 100% |
| US03 | Top News Feed | M03: Posts | High | **Luana Lima** | 100% |
| US04 | See News Item | M03: Posts | High | **Rafael Campeão** | 100% |
| US05 | Exact Match Search | M03: Posts | High | **Miguel Neri** | 100% |
| US06 | Full-Text Search | M03: Posts | High | **Miguel Neri** | 100% |
| US19 | Logout | M01: Authentication | High | **Luana Lima** | 100% |
| US20 | Profile Page | M02: User | High | **João Cordeiro** | 100% |
| US21 | Edit Profile | M02: User | High | **João Cordeiro** | 100% |
| US22 | See Other Profiles | M02: User | High | **João Cordeiro** | 100% |
| US23 | News Item Details | M03: Posts | High | **Rafael Campeão** | 100% |
| US24 | Other Users News Feeds | M03: Posts | High | **Luana Lima** | 100% |
| US51 | Create News Item | M03: Posts | High | **Rafael Campeão** | 100% |
| US52 | Edit my News | M03: Posts | High | **Rafael Campeão** | 100% |
| US53 | Delete my News | M03: Posts | High | **Rafael Campeão** | 100% |
| US57 | Administer Accounts | M04: Administrator | High | **João Cordeiro** | 100% |
| US07 | View News Items Comments | M03: Posts | Medium | **Miguel Neri** | 100% |
| US08 | Recent News Feed | M03: Posts | Medium | **Miguel Neri** | 100% |
| US09 | Search News Items/Comments | M03: Posts | Medium | **Miguel Neri** | 100% |
| US10 | Search over Multiple Attributes | M03: Posts | Medium | **Miguel Neri** | 100% |
| US11 | Search Filters | M03: Posts | Medium | **Miguel Neri** | 100% |
| US12 | Placeholders in Form Input Fields | M02: User | Medium | **Miguel Neri,** João Cordeiro, Rafael Campeão, Luana Lima | 100% |
| US13 | Contextual Error Messages | M02: User | Medium | **Miguel Neri,** João Cordeiro, Rafael Campeão, Luana Lima | 100% |
| US14 | Contextual Help | M02: User | Medium | **Miguel Neri** | 100% |
| US15 | About Us | M02: User | Medium | **Miguel Neri** | 100% |
| US16 | Main Features | M02: User | Medium | **João Cordeiro** | 100% |
| US17 | Contacts | M02: User | Medium | **João Cordeiro** | 100% |
| US25 | Delete My Account | M02: User | Medium | **João Cordeiro** | 100% |
| US26 | Password Recovery | M01: Authentication | Medium | **João Cordeiro** | 100% |
| US27 | Profile Picture | M02: User | Medium | **João Cordeiro** | 100% |
| US28 | Personalised Notifications | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US29 | Upvote News Items/Comments | M03: Posts | Medium | **Luana Lima** | 100% |
| US30 | Downvote News Items/Comments | M03: Posts | Medium | **Luana Lima** | 100% |
| US31 | Change Vote on News Item/Comment | M03: Posts | Medium | **Luana Lima** | 100% |
| US32 | Remove Vote on News Item/Comment | M03: Posts | Medium | **Luana Lima** | 100% |
| US33 | Comment on News Item | M03: Posts | Medium | **Miguel Neri** | 100% |
| US34 | See Users Reputation | M02: User | Medium | **Luana Lima** | 100% |
| US35 | See Post Tags | M03: Posts | Medium | **Luana Lima** | 100% |
| US36 | Follow Users | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US37 | Unfollow Users | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US38 | Follow Tags | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US39 | Unfollow Tags | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US40 | Edit Own Comments | M03: Posts | Medium | **Miguel Neri** | 100% |
| US41 | Delete Own Comments | M03: Posts | Medium | **Miguel Neri** | 100% |
| US42 | Notification on Voted Comments | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US43 | Notification on Commented Comments | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US44 | See Comment Details | M03: Posts | Medium | **Miguel Neri** | 100% |
| US54 | Add Tags to My News | M03: Posts | Medium | **Luana Lima** | 100% |
| US55 | Likes on Posts Notifications | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US56 | Comments on Posts Notifications | M03: Posts | Medium | **Rafael Campeão** | 100% |
| US58 | Delete Accounts | M04: Administrator | Medium | **João Cordeiro** | 100% |
| US59 | Block Users | M04: Administrator | Medium | **João Cordeiro** | 100% |
| US60 | Unblock Users | M04: Administrator | Medium | **João Cordeiro** | 100% |
| US61 | Administrator Account | M04: Administrator | Medium | **João Cordeiro** | 100% |
| US62 | Manage Topic Proposals | M04: Administrator | Medium | **João Cordeiro** | 100% |
| US45 | Propose News Topics | M02: Users | Low(Medium) | **João Cordeiro** | 100% |
| US18 | Ordering of Results | M03: Posts | Low | **Miguel Neri** | 100% |
| US46 | Appeal for Unblock | M02: Users | Low |  | 0% |
| US47 | Add to Favorites | M02: Users | Low |  | 0% |
| US48 | Remove from Favorites | M02: Users | Low |  | 0% |
| US49 | Report News Items and Comments | M02: Users | Low |  | 0% |
| US50 | Report User | M02: Users | Low |  | 0% |
| US63 | Manage Reports | M04: Administrator | Low |  | 0% |
| US64 | Delete News | M04: Administrator | Low | **Rafael Campeão** | 100% |
| US65 | Promote user to System Manager | M04: Administrator | Low | **Luana Lima** | 100% |
| US66 | See list of followers and following | M02: Users | Low | **Luana Lima** | 100% |
| US67 | Tag page | M03: Posts | Low | **Luana Lima** | 100% |
| US68 | Reply to a comment | M03: Posts | Low | **Miguel Neri** | 100% |

---

## A10: Presentation

> This artifact corresponds to the presentation of the product.

### 1. Product presentation

> The Bulletin is a web-based platform designed to enhance how users interact with and manage news. In an era where people want more control over the news they consume and share, this system allows readers and contributors to submit, vote on, and discuss news. The motivation behind The Bulletin is to foster a collaborative environment where users can shape the news narrative, creating a democratic platform driven by community engagement.
>
> The platform enables users to submit news, vote on news items and comments, and engage with others through discussions. It offers personalized news feeds, the ability to follow specific tags or users and an advanced search functionality (allowing search through filters or tags and having different types of match search). The system includes voting mechanisms that affect user reputation.
>
> Slides used during the presentation should be added, as a PDF file, to the group's repository and linked to here.

### 2. Video presentation

> Screenshot of the video plus the link to the lbawYYgg.mp4 file.

> - Upload the lbawYYgg.mp4 file to Moodle.
> - The video must not exceed 2 minutes.

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

GROUP104, 18/12/2024

* João Cordeiro, up202205682@up.pt
* Luana Lima, up202205682@up.pt
* Miguel Neri, up202006475@up.pt
* Rafael Campeão, up202207553@up.pt