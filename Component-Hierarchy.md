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