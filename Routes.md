# Frontend
* /login
* /signup
* / (home page)
* /profile/:user_id (user `show`)
* /profile/:user_id/created (projects created by user)     
* /profile/:user_id/backing (projects backed by user)
* /profile/:user_id/starred (projects bookmarked by user)
* /projects/new (project `create`)
* /projects/:project_id (project `show`)
* /projects/:project_id/pledge/new (enter a pledge amount)
* /projects/:project_id/pledge/payment (checkout)
* /categories/:category_id (category `show`)
* /discover/advanced? (project `index`)        
* *      category_id=#      
* *      &location_id=#   
* *      &sort=[magic/popularity/newest/end_date/most_funded/most_backed]     
    
# Backend    
## users
* GET /api/users (show user profile)      
* POST /api/users (sign up)   
## session
* POST /api/session (log in)     
* DELETE /api/session (log out)       
## projects
* GET /api/projects/:id (show the project detail)     
* POST /api/projects (create new project)    
* DELETE /api/projects/:id (delete the project)      
## categories
* GET /api/categories/:id (show all projects under the category) 
## collections
* GET /api/collections/:id (show all projects under the collection)
## pledges
* POST /api/projects/:id/pledge (create pledge)  
* EDIT /api/projects/:id/pledge (edit the pledge)
* DELETE /api/projects/:id/pledge (cancel the pledge)
## bookmark
* POST /api/projects/:id/star (save the project)
* DELETE /api/projects/:id/star (unsave the project)
## comments
* POST /api/projects/:id/comment (comment on the project)      
