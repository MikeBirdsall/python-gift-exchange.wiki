Notes and Links for the Database Tables needed for the gift Exchange
including thoughts on the information needed.

## Database Tables

| Table | Column | Type | features | Description |
|---|---|---|---|---|
|person ||||Information about a specific person involved in drawings or wishlists |
|| id | integer | unique required | System provided userid, invisible to user|
|| userid | text |unique required |Login user-id; would use email, but for users managed by someone else |
||fullname | text |unique required |Full name which will identify user unambiguously to everyone |
||nickname | text |optional |short name unique within a clan |
||birthday | text |optional | either MM-DD or YYYY-MM-DD used to determine birthdays |
||email | text | required |Allows password reset and required and optional notifications. Some users (infants, for instance) may be managed by someone else, so this e-mail may be shared |
|santalist||||List of all drawing groups|
||id|integer|primary key|
||listname|text|unique|
|santalistmember ||||Set of people involved in Secret Santa drawing |
||listid|integer|
||userid |integer|
|clan|||||List of all clans|
||id|integer|primary key|
||clanname|text|unique|
|clanmember ||||Group of people sharing a wishlist|
||clanid|integer|
||userid|integer}



   