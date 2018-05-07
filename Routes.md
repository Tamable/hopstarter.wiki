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
* /discover (project `index`)  
    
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
* PATCH /api/projects/:id (update the project)   
* DELETE /api/projects/:id (delete the project)    
     * project_params :category, :title, :blurb, :image, :end_date, :funding_goal
## rewards
* POST /api/projects/:id/rewards (add a reward to the project)
* PATCH /api/projects/:id/rewards/:id (edit the reward details)
* DELETE /api/projects/:id/rewards/:id (delete the reward)
## categories
* GET /api/categories/:id (show all projects under the category)  
## pledges
* POST /api/projects/:id/pledge (create a pledge)  
* PATCH /api/projects/:id/pledge/:id (edit the pledge)
* DELETE /api/projects/:id/pledge/:id (cancel the pledge)    
     * pledge_params :reward, :amount

***

## bookmark
* POST /api/projects/:id/star (save the project)
* DELETE /api/projects/:id/star (unsave the project)
## comments
* POST /api/projects/:id/comment (comment on the project)      
     * comment_params :content