# Gmail

**LargeLook/oauth2/user**

* description: Request user permissions in order to access to gmail info
* method: GET

**LargeLook/email/get_emails**

* description: Get user's emails
* method: GET
* params:

 * from
   * type: text
    * require: false
 * to
   * type: text
    * require: false
 * key_words
   * type: text
    * require: false
 * after
   * type: text
    * require: false
 * before
   * type: text
    * require: false
 * n
   * type: integer
    * require: false

# User

**LargeLook/user/create**

* description: Create an user
* method: POST
* params:

 * name
   * type: text
    * require: false
 * lastname
   * type: text
    * require: false
 * email
   * type: text
    * require: true
 * password
   * type: text
    * require: true

**LargeLook/user/delete**

* description: Delete an user
* method: DELETE
* params:

 * email
   * type: text
    * require: true

**LargeLook/user/get**

* description: Get an user info
* method: GET
* params:

 * email
   * type: text
    * require: true

# Project

**LargeLook/project/create**

* description: Create a project associated with an user
* method: POST
* params:

 * name
   * type: text
    * require: false
 * user_id
   * type: UUID
    * require: true

**LargeLook/project/delete**

* description: Delete a project
* method: DELETE
* params:

 * id
   * type: UUID
    * require: true

**LargeLook/project/get**

* description: Get project information
* method: GET
* params:

 * id
   * type: UUID
    * require: true

**LargeLook/project/get_by_user**

* description: Get project information by user
* method: GET
* params:

 * user_id
   * type: UUID
    * require: true

# Tree

**LargeLook/tree/create**

* description: Create a tree associated with a project
* method: POST
* params:

 * name
   * type: text
    * require: true
 * project_id
   * type: UUID
    * require: true

**LargeLook/tree/node/create**

* description: Create a tree associated with a project
* method: POST
* params:

 * name
   * type: text
    * require: true
* description
   * type: text
    * require: false
 * father_node_id
   * type: UUID
    * require: true
 * rel_label
   * type: text
    * require: false

**LargeLook/tree/get**

* description: Get tree
* method: GET
* params:

 * id
   * type: UUID
    * require: true

**LargeLook/tree/delete**

* description: Delete a tree
* method: DELETE
* params:

 * id
   * type: UUID
    * require: true

**LargeLook/tree/node/delete**

* description: Delete a tree node
* method: DELETE
* params:

 * id
   * type: UUID
    * require: true

# Node

**LargeLook/node/create**

* description: Create a node in the database
* method: POST
* params:

 * name
   * type: text
    * require: true
 * description
   * type: text
    * require: false
 * father_node_id
   * type: UUID
    * require: false
 * child_node_id
   * type: UUID
    * require: false
 * rel_label
   * type: text
    * require: false

**LargeLook/node/delete**

* description: Delete a node
* method: POST
* params:

 * id
   * type: UUID
    * require: true

**LargeLook/node/get**

* description: returns node info
* method: GET
* params:

 * id
   * type: UUID
    * require: true

# Relationship

**LargeLook/relationship/create**

* description: Create a relationship between nodes
* method: POST
* params:

 * start_node_id
   * type: UUID
    * require: true
 * end_node_id
   * type: UUID
    * require: true
 * rel_label
   * type: text
    * require: false

**LargeLook/relationship/delete**

* description: Delete a relationship between nodes
* method: DELETE
* params:

 * start_node_id
   * type: UUID
    * require: false
 * end_node_id
   * type: UUID
    * require: false
 * relationship_id
   * type: UUID
    * require: false

**LargeLook/relationship/get**

* description: Returns relationship details
* method: GET
* params:

 * start_node_id
   * type: UUID
    * require: false
 * end_node_id
   * type: UUID
    * require: false
 * relationship_id
   * type: UUID
    * require: false