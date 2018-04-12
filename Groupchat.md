### get gruop info

GET /chat?groupid=[groupID]

### create group chat

POST /chat

{ name: "testgroup" }

### edit group chat

PUT /chat

{ groupId : "123", body : {name:"John"} }

### delete group chat

DELETE /chat

{  groupID : "456" }

### join group

POST /chat/join

{ userId: "123", groupId "456" }

### leave group

POST /chat/leave

{ userId : "123", groupId : "456" }  