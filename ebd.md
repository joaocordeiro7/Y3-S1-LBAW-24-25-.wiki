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
| R01 | users(<ins>id</ins>, name **NN**, email **UK NN**, password_hash **NN**, is_blocked **DF false**) |
| R02 | admin(<ins>id</ins> → users **PK**) |
| R03 | post(<ins>id</ins>, author_id → users **NN**, title **NN**, content **NN**, date **NN CK date \<= today**, update_date **NN CK update_date \<= today**, tag_id → tags, status **IN activity_status**) |
| R04 | comments(<ins>id</ins>, post_id → post **NN**, user_id → users **NN**, content **NN**, date **NN CK date \<= today**, update_date **NN CK update_date \<= today**, status **IN activity_status**) |
| R05 | post_vote(<ins>user_id</ins> → users, <ins>post_id</ins> → post, vote_type **IN vote_types**) |
| R06 | comment_vote(<ins>user_id</ins> → users, <ins>comment_id</ins> → comments, vote_type **IN vote_types**) |
| R07 | tags(<ins>tag_id</ins>, name **NN**) |
| R08 | follow_user(<ins>follower_id</ins> → users, <ins>followed_id</ins> → users) |
| R09 | follow_tag(<ins>follower_id</ins> → users, <ins>tag_id</ins> → tags) |
| R10 | notification(<ins>id</ins>, recipient_id → users **NN**, emmiter_id → users **NN**, reference_id (post/comment), is_read, date **NN CK date \<= today**) |
| R11 | comment_notification(<ins>id</ins> → notification **PK**, comment_id → comments, notification_type **IN comment_notification_types**) |
| R12 | post_notification(<ins>id</ins> → notification **PK**, post_id → post, notification_type **IN post_notification_types**) |
| R13 | reports(<ins>id</ins>, reporter_id → users, reason (optional), content, date **NN CK date \<= today**, status **IN report_status**) |
| R14 | report_user(<ins>id</ins> → reports, (<ins>user_id</ins>) → users) |
| R15 | report_comment(<ins>id</ins> → reports, (<ins>comment_id</ins>) → comments) |
| R16 | report_post(<ins>id</ins> → reports, (<ins>post_id</ins>) → post) |

Table 11: The Bulletin Relational Schema

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:

| Domain Name                 | Domain Specification                                    |
|-----------------------------|--------------------------------------------------------|
| today                       | DATE DEFAULT CURRENT_DATE                      |
| activity_status             | ENUM('active', 'flagged', 'deleted')                   |
| vote_types                  | ENUM('upvote', 'downvote')                             |
| comment_notification_types  | ENUM('voted_comment', 'reply_comment')                 |
| post_notification_types     | ENUM('voted_post', 'comment_post')                     |
| report_status               | ENUM('resolved', 'pending', 'dismissed')               |

Table 12: The Bulletin domains

### 3. Schema Validation

To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.

| **TABLE R01**        | users                                                              |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id }, { email }                                                  |
| **Functional Dependencies:** |                                                            |
| FD0101               | id → {name, email, password_hash, is_blocked}                      |
| FD0102               | email → {id, name, password_hash, is_blocked}                      |
| **Normal Form**      | BCNF                                                               |

| **TABLE R02**        | admin                                                              |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id }                                                             |
| **Functional Dependencies:** |                                                            |
| FD0201               | id → {admin-specific attributes (if any)}                          |
| **Normal Form**      | BCNF                                                               |

| **TABLE R03**        | post                                                               |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id }                                                             |
| **Functional Dependencies:** |                                                            |
| FD0301               | id → {author_id, title, content, date, update_date, tag_id, status}|
| FD0302               | author_id → {author's posts}                                       |
| **Normal Form**      | BCNF                                                               |

| **TABLE R04**        | comments                                                           |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id }                                                             |
| **Functional Dependencies:** |                                                            |
| FD0401               | id → {post_id, user_id, content, date, update_date, status}        |
| **Normal Form**      | BCNF                                                               |

| **TABLE R05**        | post_vote                                                          |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { user_id, post_id }                                               |
| **Functional Dependencies:** |                                                            |
| FD0501               | {user_id, post_id} → {vote_type}                                   |
| **Normal Form**      | BCNF                                                               |

| **TABLE R06**        | comment_vote                                                       |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { user_id, comment_id }                                            |
| **Functional Dependencies:** |                                                            |
| FD0601               | {user_id, comment_id} → {vote_type}                                |
| **Normal Form**      | BCNF                                                               |

| **TABLE R07**        | tags                                                               |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { tag_id }                                                         |
|
| **Functional Dependencies:** |                                                            |
| FD0701               | tag_id → {name}                                                    |
| **Normal Form**      | BCNF                                                               |

| **TABLE R08**        | follow_user                                                        |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { follower_id, followed_id }                                       |
| **Functional Dependencies:** |                                                            |
| FD0801               | {follower_id, followed_id} → {relationship details}                |
| **Normal Form**      | BCNF                                                               |

| **TABLE R09**        | follow_tag                                                         |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { follower_id, tag_id }                                            |
| **Functional Dependencies:** |                                                            |
| FD0901               | {follower_id, tag_id} → {follow details}                           |
| **Normal Form**      | BCNF                                                               |

| **TABLE R10**        | notification                                                       |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id }                                                             |
| **Functional Dependencies:** |                                                            |
| FD1001               | id → {recipient_id, emmiter_id, reference_id, is_read, date}       |
| **Normal Form**      | BCNF                                                               |

| **TABLE R11**        | comment_notification                                               |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id }                                                             |
| **Functional Dependencies:** |                                                            |
| FD1101               | id → {comment_id, notification_type}                               |
| **Normal Form**      | BCNF                                                               |

| **TABLE R12**        | post_notification                                                  |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id }                                                             |
| **Functional Dependencies:** |                                                            |
| FD1201               | id → {post_id, notification_type}                                  |
| **Normal Form**      | BCNF                                                               |

| **TABLE R13**        | reports                                                            |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id }                                                             |
| **Functional Dependencies:** |                                                            |
| FD1301               | id → {reporter_id, reason, content, date, status}                  |
| **Normal Form**      | BCNF                                                               |

| **TABLE R14**        | report_user                                                        |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id, user_id }                                                    |
| **Functional Dependencies:** |                                                            |
| FD1401               | {id, user_id} → {details}                                          |
| **Normal Form**      | BCNF                                                               |

| **TABLE R15**        | report_comment                                                     |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id, comment_id }                                                 |
| **Functional Dependencies:** |                                                            |
| FD1501               | {id, comment_id} → {details}                                       |
| **Normal Form**      | BCNF                                                               |

| **TABLE R16**        | report_post                                                        |
|----------------------|--------------------------------------------------------------------|
| **Keys**             | { id, post_id }                                                    |
| **Functional Dependencies:** |                                                            |
| FD1601               | {id, post_id} → {details}                                          |
| **Normal Form**      | BCNF                                                               |


---

## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artifact goals.

### 1. Database Workload

> A study of the predicted system load (database load). Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | Table1 | units | dozens |
| R02 | Table2 | units | dozens |
| R03 | Table3 | units | dozens |
| R04 | Table4 | units | dozens |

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

| SQL Reference | Transaction Name |
|---------------|------------------|
| Justification | Justification for the transaction. |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code` |  |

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

GROUPYYgg, DD/MM/20YY

* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...