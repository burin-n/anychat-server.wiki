### get gruop info

GET /chat?id=[groupID]

### create group chat

POST /chat

{ name: "testgroup" }

### edit group chat

PUT /chat

{ id : "123", body : {name:"John"} }

### delete group chat

DELETE /chat

{  groupID : "456" }

### Join group

POST /chat/join

{ userId: "123", groupId "456" }

### Leave group

POST /chat/leave

{ userId : "123", groupId : "456" }  