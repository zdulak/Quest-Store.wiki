Welcome to the Quest-Store wiki!
1. RESOURCES = [ quests, artifacts, classrooms, users]

2. SCHEMAS

> QUEST

* Id
* Name
* Description
* Image
* Reward
* Type [Basic/Extra]

>Classroom

* Id
* Name
* Description
* Students: {[] Student}
* Mentors: {[] Mentor}
* Image

>Artifact

* Id
* Name
* Description
* Image
* Cost 
* Quantity

>USER

* Id
* Name
* Surname
* Description
* Email
* Role [Admin/Mentor/Student/Guest] 
* Image
* Coins
* Artifacts = {[] Artifact}

3. API
> BASIC API

api/{resource}

GET req{ } => res{  [] resources }

POST req{ resource - id } => res{ resource }

PUT req{ resource } => res{ resource }

api/{resource}/{id}

GET req{ } => res{ resource }

DELETE req{ } => res{ }

> ADDITIONAL ENDPOINT

api/user/profile GET req{} => {user}