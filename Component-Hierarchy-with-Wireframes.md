component hierarchy with wireframes
## General
* `App`
  * `NavBar`
  * `MainPage`
  * `Footer`

## Discover/Index
* `GameIndexContainer`
  * `GameIndex`
  * Route: `/#/discover`
  * State: `games`
    * `GameIndexItem`
![Discover/Index](https://github.com/marshallycheng/FSP/blob/master/app/assets/images/Winterest-Page-1.png)

## GameShow/Reviews
* `GameShowContainer`
  * `GameShow`
  * Route: `/#/games/:gameId`
  * State: `games[:id]` `reviews[:id]`
    * `GameReviewsContainer`
      * `GameReviews`
        * `GameReviewsItem`
* `NewReviewContainer` + `EditReviewContainer`
  * `ReviewForm`
  * Route: `/#/reviews/new` + `/#/reviews/:reviewId/edit`
  * State: `errors.reviewForm`

![Game Show/Reviews](https://github.com/marshallycheng/FSP/blob/master/app/assets/images/Winterest%20Page%202.png)
## SessionForm
* `LoginFormContainer` + `SignupFormContainer`
  * `SessionForm`
  * Route: `/#/login` and `/#/signup` 
  * State: `session` `errors.login`

![Session Form](https://github.com/marshallycheng/FSP/blob/master/app/assets/images/Winterest-Page-3.png)

## Profile
* `ProfileContainer`
  * `ProfileShow`
  * Route: `/#/users/:userId`
    * `UserGameIndex`
      * `UserGameIndexItem`
![Profile](https://github.com/marshallycheng/FSP/blob/master/app/assets/images/Winterest-Page-4.png)

## GameSearch
* `GameSearchContainer`
  * `GameSearch`
  * Route: `/#/discover/search`
  * State: none, made with separate ajax
    * `GameSearchItem`