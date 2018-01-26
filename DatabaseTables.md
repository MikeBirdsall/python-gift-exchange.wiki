Notes and Links for the Database Tables needed for the gift Exchange
including thoughts on the information needed.

## Database Tables

| Table | Column | Type | constraints | Description |
|---|---|---|---|---|
|person ||||Information about a specific person involved in drawings or wishlists |
|| id | integer | unique required | System provided userid, invisible to user|
|| userid | text |unique required |Login user-id; would use email, but for users managed by someone else |
||fullname | text |unique required |Full name which will identify user unambiguously to everyone |
||nickname | text |optional |short name unique within a clan |
||birthday | text |optional | either MM-DD or YYYY-MM-DD used to determine birthdays |
||email | text | required |Allows password reset and required and optional notifications. Some users (infants, for instance) may be managed by someone else, so this e-mail may be shared |
|clan|||||List of all clans|
||id|integer|primary key|
||clanname|text|unique|
||adminid|integer|
|clanmember ||||Group of people sharing a wishlist|
||clanid|integer|
||userid|integer|
|message
||sender|person key||                                                    
||sent|datetime||                                                               
||subject|text|                                                                 
||body|text|                                                                    
||status|enum|                                                                  
|santalist||||List of all drawing groups|
||id|integer|primary key|
||listname|text|unique|
||adminid|integer|
|santalistmember ||||Set of people involved in Secret Santa drawing |
||listid|integer|
||userid |integer|
|wish||||Gift Wishes that people have created|
||id|
||created|datetime|
||by|userid|
||for|userid|
||description|text|
||numberwanted|integer|
||expires|datetime|
|gift||||Responses to wishes|
||id|
||bought|datetime|
||wishid|
||by|userid|
||for|userid|
||note|text|
||numberbought|integer|
|relationship|from|person key|The one having the relationship|                  
||relation|enum|Relationship, like parent, child, sibling, spouse|              
||to|person key|The one related to|                                             
|||||                                                                           
|proxy|principal|person key|The one being proxied|                              
||proxy|person key|The proxy|                         






## Notes
1. Might combine santalist and clanlist with indicator saying which or both. Would mean there couldn't be independentent santalists and clanlists with same name; they would have to have the same members.
2. That would also combined clanmember and santalistmember tables. 