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
* /projects/:project_id/pledge/new (create a pledge amount)
* /projects/:project_id/pledge/edit (edit a pledge amount)
* /projects/:project_id/pledge/cancel (cancel a pledge)
* /categories/:category_id (category `show`)
* /discover/advanced? (project `index`)        
     * category_id=#      
     * &location_id=#   
     * &sort=[magic/popularity/newest/end_date/most_funded/most_backed]     
    
# Backend    
## users
* GET /api/users (show user profile)      
* POST /api/users (sign up)    
     * user_params :name, :email, :password, :location      
## session
* POST /api/session (log in)     
* DELETE /api/session (log out) 
     * session_params :email, :password      
## projects
* GET /api/projects/:id (show the project details)     
* POST /api/projects (create a new project)
* PATCH /api/projects/:id (update the project - after launch, only :blurb, :image are editable)   
* DELETE /api/projects/:id (delete the project)    
     * project_params :category, :title, :blurb, :image, :end_date, :funding_goal
## rewards
* GET /api/projects/:id/rewards (show all reward offers for the project)
* POST /api/projects/:id/rewards (add a reward to the project)
* PATCH /api/projects/:id/rewards/:id (edit the reward details - not editable after launch)
* DELETE /api/projects/:id/rewards/:id (delete the reward - not editable after launch)
## categories
* GET /api/categories/:id (show all projects under the category)  
## collections
* GET /api/collections/:id (show all projects under the collection)
## pledges
* POST /api/projects/:id/pledge (create a pledge)  
* EDIT /api/projects/:id/pledge (edit the pledge)
* DELETE /api/projects/:id/pledge (cancel the pledge)    
     * pledge_params :amount

***

## bookmark
* POST /api/projects/:id/star (save the project)
* DELETE /api/projects/:id/star (unsave the project)
## comments
* POST /api/projects/:id/comment (comment on the project)      
     * comment_params :content