Artifacts 

GET: api/artifacts  
req => {}  
res =>  
[  
  {  
    "id": 0,  
    "name": "string",  
    "description": "string",  
    "image": "string",    
    "cost": 0,  
    "quantity": 0,  
    "type": "Basic"  
  }  
]  
POST: api/artifacts    
req =>  
{  
  "name": "string",  
  "description": "string",  
  "image": "string",  
  "cost": 0,  
  "quantity": 0,  
  "type": "Basic"  
}  
res =>
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "cost": 0,
  "quantity": 0,
  "type": "Basic"
}  

GET: /api/artifacts/{id}
req => {}
res =>
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "cost": 0,
  "quantity": 0,
  "type": "Basic"
}

PUT: /api/artifacts/{id}
req => {
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "cost": 0,
  "quantity": 0,
  "type": "Basic"
}
res => {}

DELETE: /api/artifacts/{id}
req => {}
res => {}


***************************************************
Quests

GET: api/quests  
req => {}  
res =>  
[
  {
    "id": 0,
    "name": "string",
    "description": "string",
    "image": "string",
    "reward": 0,
    "type": "Basic"
  }
] 
POST: api/quests    
req =>  
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "reward": 0,
  "type": "Basic"
}
res =>
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "reward": 0,
  "type": "Basic"
}

GET: /api/quests/{id}
req => {}
res =>
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "reward": 0,
  "type": "Basic"
}

PUT: /api/quests/{id}
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "reward": 0,
  "type": "Basic"
}
res => {}

DELETE: /api/quests/{id}
req => {}
res => {}

**********************************************************************************
Users

GET: api/users 
req => {}  
res =>  
[
  {
    "id": 0,
    "name": "string",
    "description": "string",
    "image": "string",
    "role": "string",
    "surname": "string",
    "email": "string"
  }
]
POST: api/users    
req =>  
{
  "name": "string",
  "description": "string",
  "image": "string",
  "reward": 0,
  "type": "Basic"
}
res =>
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "reward": 0,
  "type": "Basic"
}

GET: /api/users/{id}
req => {}
res =>
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "reward": 0,
  "type": "Basic"
}

PUT: /api/users/{id}
{
  "id": 0,
  "name": "string",
  "description": "string",
  "image": "string",
  "reward": 0,
  "type": "Basic"
}
res => {}

DELETE: /api/users/{id}
req => {}
res => {}


