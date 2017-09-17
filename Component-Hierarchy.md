# React Component Hierarchy

## Functional Component Hierarchy

* Root
    *  App
          *  NavBar
          *  MainPage
          *  Footer
* Splash Page
    * SignUpForm 
    * SignInForm
* NavBar 
   * Logout - destroys session 
   * ReviewForm -create a review
   * RankedIndex 
   * GlobalIndex
   * CurrentUserShow
* Footer 
  * Link to Github 
  * Link to LinkedIn

* User Show
    * Navbar 
    * Footer
    * ReviewIndex 
        * ReviewIndexItem 
    * UserProfileItem
    * RankedDrinks 
* SignUpForm 
   * NewUser 
* SignInForm
  * NewSession
* NewReview
  * NewReviewForm   
* GlobalRanked  
  * DrinkIndex   
         * DrinkIndexItem 
  * LocationIndex   
         * LocationIndexItem
* LocationIndexItem
   * LocationInfo 
* DrinkIndexItem
   * DrinkInfo


Route: /#/dashboard
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id], ui
ProfileIndexContainer + ChirpIndex

Route: /#/users/:userId
State: chirps, users
Components:
ChirpIndexItem
State: chirps[:id], users[:id], ui
ChirpShowContainer + ChirpShow

Route: /#/chirps/:chirpId
State: chirps[:id], users[:id], ui
ChirpFormContainer + ChirpForm

Route: /#/chirps/new
State:errors.chirpForm
Session

SessionFormContainer + SessionForm
Route: /#/login and /#/signup
State: errors.login
UsersSearch

UserSearchIndexContainer + UserSearchIndex
Route: /#/
State: ui
Components:
UserSearchIndexItem
State: none (will be made with separate ajax)