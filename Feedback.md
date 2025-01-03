**ER:**
- Actors diagram small and not centered

**A1:**
- Not all core features are described
- Not all topic features are described
- Advanced features very loosely mentioned
- Goals and Objectives requires more details

**A2:**
- Generalization wrongly presented, arrow should only have the contour (not a black arrow)
- Vertical presentation of actoes wrongly addressed
- An authenticated user is not clearly defined (Contributor does not fit that role)

**A3:**
- Only Search page, not Search Results
- No view post page

**EBD:**
- Group Self-Evaluation not complete

**A4:**
- Roles are not entirely defined, no directionality is presented on associations
- Not all business rules are represented (e.g., user voting on own content, BR04?)
- Classes do not support all user stories (e.g., Other Users News Feeds, US24?)
- No directionality is presented on 1-1 associations
- Associations do not support all user stories (e.g., Other Users News Feeds, US24?)
- No restriction related to numerical attributes
- Automatic primary keys are presented

**A5:**
- Code executed with errors (missing ; in schema creation line)
- Remaining code executed without errors
- No justification for normal form is presented
- Some naming conventions for classes and relations not equal (e.g., upvote_on_post_notification and UpvoteOnPost)
- Primary keys should just be underlined, PK not required in compact notation
- Not all associations and their FKs represented (e.g., Notification class is not represented in compact notation)
- Generalizations are not correctly defined (e.g., Notification and subsequent classes)

**A6:**
- Code executed with errors (missing ; in schema creation line)
- Population script runs with errors (violation of foreign key constraint comments_ownerid_fkey)
- In FTS, field weighting is provided in the code, but not mentioned in the index text
- Indexes are proposed to PKs (e.g., tag_id, post_id)
- Justification for Triggers included in description, unusual format

**EAP:**
- Revision History not present or without meaningful data

**A7:**
- US03, US06, US22 not specified in YAML
- Granularity of modules could be further improved (e.g., Search Module, Static Pages Module, Individual Profile, etc.)
- Description of permissions per role could be further improved

**A8:**
- Only exact-match search implemented (searches look for keywords, unlike full-text)
- No AJAX or API features are implemented
- Only one custom policy is implemented
- No delete features are implemented

**A9:**
- README.md was not updated
- Minor errors on HTML validation report
- Code comments could be improved
- Policies solely used for Posts and Users
- Revision history section with changes to A2 and A7 not included