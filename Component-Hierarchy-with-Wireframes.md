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

**[Project form](http://framebox.org/AFUtl)**

**[User profile show](http://framebox.org/AFUTb)**

**[Project edit form (basics)](http://framebox.org/AFUTk)**

**[Project edit form (rewards)](http://framebox.org/AFUyc)**

**[Project show page](http://framebox.org/AFUYV)**