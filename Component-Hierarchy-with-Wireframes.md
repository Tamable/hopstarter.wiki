## Functional component hierarchy
* Root
  * App
    * NavBar
    * MainPage
    * Footer

## Nav bar
* sessionButtonsContainer + sessionButtons
* searchIndexContainer + searchIndex 

## Project index
* projectIndexContainer + projectIndex + projectIndexItem
   * /#/
* rewardContainer + projectShow
   * /#/projects/:id
* categoryIndexContainer + projectIndex
   * /#/categories/:id 

## Project submission
* projectCreateFormContainer / projectEditFormContainer + projectForm
   * /#/projects/new and /#/projects/:id/edit
* rewardCreateFormContainer / rewardEditFormContainer + rewardForm
   * /#/projects/:id/rewards/ and /#/projects/:id/edit

## Project detail
* projectShowContainer + projectShow
   * /#/projects/:id
* pledgeCreateFormContainer / pledgeEditFormContainer + pledgeForm
   * /#/projects/:id/pledge/   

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