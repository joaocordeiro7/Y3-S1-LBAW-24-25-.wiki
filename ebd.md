# EBD: Database Specification Component

> Project vision.

## A4: Conceptual Data Model

> Brief presentation of the artifact goals.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.\
> For each class, the attributes, associations and constraints are included in the class diagram.

### 2. Additional Business Rules

> Business rules can be included in the UML diagram as UML notes or in a table in this section.

---

## A5: Relational Schema, validation and schema refinement

> Brief presentation of the artifact goals.

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.\
> Relation schemas are specified in the compact notation:

| Relation Reference | Relation Compact Notation |
|--------------------|---------------------------|
| R01 | user(<ins>user_id</ins> **PK**, username **NN**, email **UK NN**, hash_password **NN,** reputation **NN DF 0**) |
| R02 | admin(<ins>admin_id</ins> → user **PK**) |
| R03 | post(<ins>post_id</ins> **PK**, title **NN**, body **NN**, created_at **NN CK created_at \<= today**, updated_at **NN CK updated_at \<= today**, tag_id → tag, status **IN activity_status NN DF "active"**, upvotes **NN DF 0,** downvotes **NN DF 0**, onwer_id → users **NN**) |
| R04 | comment(<ins>comment_id</ins> **PK**, content **NN**, created_at **NN CK created_at \<= today**, updated_at **NN CK updated_at \<= today**, status **IN activity_status NN,** upvotes **NN DF 0,** downvotes **NN DF 0**, post_id → post **NN**, reply_to → comment, owner_id → user **NN**,) |
| R05 | interaction_post(<ins>user_id</ins> → user, <ins>post_id</ins> → post, liked **NN**) |
| R06 | interaction_comment(<ins>user_id</ins> → user, <ins>comment_id</ins> → comment, liked **NN**) |
| R07 | tag(<ins>tag_id</ins>, name **UK NN**) |
| R08 | follow_user(<ins>follower_id</ins> → user, <ins>followed_id</ins> → user) |
| R09 | follow_tag(<ins>follower_id</ins> → user, <ins>tag_id</ins> → tag) |
| R10 | comment_notification(<ins>notification_id</ins> **PK**, comment_id → comment, recipient_id → user **NN**, is_read **DF FALSE**, date **NN CK date \<= today**) |
| R11 | post_notification(<ins>notification_id</ins> **PK**, post_id → post, recipient_id → user **NN**, is_read **DF FALSE,** date **NN CK date \<= today**) |
| R12 | report(<ins>report_id</ins> **PK**, reporter_id → user **NN**, reason **NN**, created_at **NN CK created_at \<= today**, updated_at **NN CK updated_at \<= today**, status **IN report_status NN DF "pending"**) |
| R13 | user_report(<ins>id</ins> → report, <ins>user_id</ins> → user) |
| R14 | comment_report(<ins>id</ins> → report, <ins>comment_id</ins> → comment) |
| R15 | post_report(<ins>id</ins> → report, <ins>post_id</ins> → post) |
| R16 | blocked(<ins>blocked_id</ins> → user **PK**) |
| R17 | block_appeal(<ins>report_id</ins> → report, user_id → user **NN**, reason **NN**) |
| R18 | image(<ins>id</ins> **PK**, user_id → user **NN**, path **NN**) |
| R19 | favorite_post(<ins>user_id</ins> → user, <ins>post_id</ins> → post) |

Table 11: The Bulletin Relational Schema

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:

| Domain Name | Domain Specification |
|-------------|----------------------|
| today | DATE DEFAULT CURRENT_DATE |
| activity_status | ENUM('active', 'flagged', 'deleted') |
| report_status | ENUM('resolved', 'pending', 'dismissed') |

Table 12: The Bulletin domains

### 3. Schema Validation

To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.

| **TABLE R01** | user |
|---------------|------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0101 | id → {name, email, password_hash, reputation} |
| **Normal Form** | BCNF |

| **TABLE R02** | admin |
|---------------|-------|
| **Keys** | { admin_id } |
| **Functional Dependencies:** |  |
| FD0201 | id → {report_id} |
| **Normal Form** | BCNF |

| **TABLE R03** | post |
|---------------|------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0301 | id → {author_id, title, content, date, update_date, tag_id, status} |
| **Normal Form** | BCNF |

| **TABLE R04** | comment |
|---------------|---------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0401 | id → {post_id, user_id, content, date, update_date, status} |
| **Normal Form** | BCNF |

| **TABLE R05** | upvote_on_post |
|---------------|----------------|
| **Keys** | { user_id, post_id } |
| **Functional Dependencies:** |  |
| **Normal Form** | BCNF |

| **TABLE R06** | upvote_on_comment |
|---------------|-------------------|
| **Keys** | { user_id, comment_id } |
| **Functional Dependencies:** |  |
| **Normal Form** | BCNF |

| **TABLE R07** | tag |
|---------------|-----|
| **Keys** | { tag_id } |
| **Functional Dependencies:** |  |
| FD0701 | tag_id → {name} |
| **Normal Form** | BCNF |

| **TABLE R08** | follow_user |
|---------------|-------------|
| **Keys** | { follower_id, followed_id } |
| **Functional Dependencies:** |  |
| **Normal Form** | BCNF |

| **TABLE R09** | follow_tag |
|---------------|------------|
| **Keys** | { follower_id, tag_id } |
| **Functional Dependencies:** |  |
| **Normal Form** | BCNF |

| **TABLE R10** | comment_notification |
|---------------|----------------------|
| **Keys** | { notification_id } |
| **Functional Dependencies:** |  |
| FD1001 | id → {comment_id, recipient_id, is_read, date} |
| **Normal Form** | BCNF |

| **TABLE R11** | post_notification |
|---------------|-------------------|
| **Keys** | { notification_id } |
| **Functional Dependencies:** |  |
| FD1101 | id → {post_id, recipient_id, is_read, date} |
| **Normal Form** | BCNF |

| **TABLE R12** | report |
|---------------|--------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1201 | id → {reporter_id, content, date, status} |
| **Normal Form** | BCNF |

| **TABLE R13** | user_report |
|---------------|-------------|
| **Keys** | { id, user_id } |
| **Functional Dependencies:** |  |
| FD1301 | {id, user_id} → {report details} |
| **Normal Form** | BCNF |

| **TABLE R14** | comment_report |
|---------------|----------------|
| **Keys** | { id, comment_id } |
| **Functional Dependencies:** |  |
| FD1401 | {id, comment_id} → {report details} |
| **Normal Form** | BCNF |

| **TABLE R15** | post_report |
|---------------|-------------|
| **Keys** | { id, post_id } |
| **Functional Dependencies:** |  |
| **Normal Form** | BCNF |

| **TABLE R16** | blocked |
|---------------|---------|
| **Keys** | { blocked_id } |
| **Functional Dependencies:** |  |
| **Normal Form** | BCNF |

| **TABLE R17** | block_appeal |
|---------------|--------------|
| **Keys** | { report_id, user_id } |
| **Functional Dependencies:** |  |
| FD1701 | {report_id, user_id} → {reason} |
| **Normal Form** | BCNF |

| **TABLE R18** | image |
|---------------|-------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1801 | id → {user_id, path} |
| **Normal Form** | BCNF |

| **TABLE R19** | favorite_post |
|---------------|---------------|
| **Keys** | { user_id, post_id } |
| **Functional Dependencies:** |  |
| **Normal Form** | BCNF |

---

## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artifact goals.

### 1. Database Workload

> To design a well-structured database, it is essential to understand a table's growth and how frequently it will be accessed. The table below outlines these projections:

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | user | 10 k (tens of thousands) | 10 (tens) / day |
| R02 | admin | 10 | 1 (units) / month |
| R03 | post | 10 k | 10 / day |
| R04 | comment | 100 k (hundreds of thousands) | 100 (hundreds) / day |
| R05 | upvote_on_post | 1 M (millions) | 1 k (thousands) / day |
| R06 | upvote_on_comment | 1 M | 1 k / day |
| R07 | tag | 10 | 1 / month |
| R08 | follow_user | 100 k | 1 k / day |
| R09 | follow_tag | 10 k | 100 / day |
| R10 | comment_notification | 1 M | 1 k / day |
| R11 | post_notification | 1 M | 1 k / day |
| R12 | report | 1 k | 10 / day |
| R13 | user_report | 1 k | 1 / day |
| R14 | comment_report | 1 k | 1 / day |
| R15 | post_report | 1 k | 1 / day |
| R16 | blocked | 100 | 1 / day |
| R17 | block_appeal | 100 | 10 / month |
| R18 | image | 10 k | 10 / day |
| R19 | favorite_post | 100 k | 100 / day |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | Relation where the index is applied |
| **Attribute** | Attribute where the index is applied |
| **Type** | B-tree, Hash, GiST or GIN |
| **Cardinality** | Attribute cardinality: low/medium/high |
| **Clustering** | Clustering of the index |
| **Justification** | Justification for the proposed index |
| `SQL code` |  |

#### 2.2. Full-text Search Indices

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | Relation where the index is applied |
| **Attribute** | Attribute where the index is applied |
| **Type** | B-tree, Hash, GiST or GIN |
| **Clustering** | Clustering of the index |
| **Justification** | Justification for the proposed index |
| `SQL code` |  |

### 3. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.

| **Trigger** | TRIGGER01 |
|-------------|-----------|
| **Description** | Trigger description, including reference to the business rules involved |
| `SQL code` |  |

### 4. Transactions

> Transactions needed to assure the integrity of the data.

| Transaction | TRAN01 |
|---------------|------------------|
| Description | Vote on a News Post |
| Justification | This transaction enables users to vote on a news post, either by adding a new vote or updating an existing one. It also updates the author's reputation based on the vote type. The READ COMMITTED isolation level is used here to allow concurrent read operations while ensuring that only the latest committed vote state is read and applied.This prevents issues like dirty reads, where an uncommitted vote could affect the author's reputation. |
| Isolation level | READ COMMITTED |    
##### SQL code
```
  BEGIN TRANSACTION;    
  SET TRANSACTION ISOLATION LEVEL READ COMMITTED;   
 
  -- Add or update vote on post    
  INSERT INTO InterationPosts (userId, postId, liked)    
  VALUES (:userId, :postId, :userId)    
  ON CONFLICT (userId, postId) DO UPDATE    
  SET liked = :liked;    

  -- Update the reputation of the author    
  UPDATE User    
  SET reputation = reputation + (CASE WHEN :liked = 'up' THEN 1 ELSE -1 END)    
  WHERE id = (SELECT ownerId FROM Posts WHERE post_id = :post_id);    

  COMMIT;
```


| Transaction | TRAN02 |
|---------------|------------------|
| Description | Vote on a Comment |
| Justification | This transaction enables users to vote on a comment, either by adding a new vote or updating an existing one. It also updates the author's reputation based on the vote type. The READ COMMITTED isolation level is used here to allow concurrent read operations while ensuring that only the latest committed vote state is read and applied.This prevents issues like dirty reads, where an uncommitted vote could affect the author's reputation. |
| Isolation level | READ COMMITTED |    
##### SQL code
```
  BEGIN TRANSACTION;    
  SET TRANSACTION ISOLATION LEVEL READ COMMITTED;   
 
  -- Add or update vote on comment    
  INSERT INTO InterationComments (userId, comment_id, liked)    
  VALUES (:userId, :comment_id, :userId)    
  ON CONFLICT (userId, comment_id) DO UPDATE    
  SET liked = :liked;    

  -- Update the reputation of the author    
  UPDATE User    
  SET reputation = reputation + (CASE WHEN :liked = 'up' THEN 1 ELSE -1 END)    
  WHERE id = (SELECT ownerId FROM Comments WHERE comment_id = :comment_id);    

  COMMIT;
```


Transaction | TRAN03 |
|---------------|------------------|
| Description | Delete a User |
| Justification | This transaction completely removes a user from the system, including all associated records such as votes, posts, comments, and follower relationships. The SERIALIZABLE isolation level helps to prevent any concurrent access or modifications to the user’s data during the deletion process, ensuring data integrity and avoiding orphaned references or inconsistent states across related tables. |
| Isolation level | SERIALIZABLE |    
##### SQL code
```
  BEGIN TRANSACTION;
  SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

  -- Delete votes by the user on posts and comments
  DELETE FROM InterationPosts WHERE userId = :user_id;
  DELETE FROM InterationComments WHERE userId = :user_id;

  -- Update the user's posts and comments so that they now belong to the anonymous user
  UPDATE Post SET ownerId = 1 WHERE ownerId = :user_id;
  UPDATE Post SET ownerId = 1 WHERE ownerId = :user_id;

  -- Remove follower relationships
  DELETE FROM follwed_users WHERE userId1 = :user_id OR userId2 = :user_id;

  -- Delete the user record
  DELETE FROM User WHERE user_id = :user_id;

  COMMIT;
```


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

---

## Revision history

Changes made to the first submission:

1. Item 1
2. ..

---

GROUP104, 06/11/2024

* João Cordeiro, up202205682@up.pt
* Luana Lima, up202205682@up.pt
* Miguel Neri, up202006475@up.pt
* Rafael Campeão, up202207553@up.pt