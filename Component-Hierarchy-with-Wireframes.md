## Functional component hierarchy
* Root
  * App
    * NavBar
    * MainPage
    * Footer

## Nav bar
* sessionButtonsContainer + sessionButtons
* searchIndexContainer + searchIndex 

## Projects
* ProjectIndexContainer + ProjectIndex (projectIndexItem)
   * /#/
* ProjectShowContainer + ProjectShow
   * /#/projects/:id 
* ProjectCreateFormContainer + ProjectForm
   * /#/projects/new    
* ProjectEditFormContainer + ProjectEditForm (renders projectForm)
   * /#/projects/:id/edit
* RewardCreateFormContainer + RewardForm
   * /#/projects/:id/rewards/new
* RewardEditFormContainer + RewardEditForm (renders rewardForm)
   * /#/projects/:id/rewards/:id/edit 
* PledgeCreateFormContainer / pledgeEditFormContainer + pledgeForm
   * /#/projects/:id/pledge/   

## User
* UserProfileContainer / UserProfile
   * /#/profile/:id

## Session
* loginFormContainer + sessionForm
   * /login
* signupFormContainer + sessionForm
   * /signup

## Wireframes

**[Main page](http://framebox.org/AFTiv)**

**[Session form](http://framebox.org/AFUsG)**

**[User profile show](http://framebox.org/AFUTb)**

**[Project create form (basics)](http://framebox.org/AFUTk)**

**[Project create form (rewards)](http://framebox.org/AFUyc)**

**[Project index](http://framebox.org/AFvAe)**

**[Project show](http://framebox.org/AFUYV)**

**[Pledge create form](http://framebox.org/AFvag)**      

(bonus) [Project create form (overview)](http://framebox.org/AFUtl) 
