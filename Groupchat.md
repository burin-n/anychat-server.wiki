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

{  userId: "123", groupID : "456" }
