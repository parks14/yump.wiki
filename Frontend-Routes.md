## Organization for Frontend Components:
* `Root`
   * `App`
      * `Navbar`
         * `NavLinks`
      * `[Main Component]`
      * `Footer`

***

The following routes will be defines in the `App` Component, and will render the components as the `[Main Component]` between the `Navbar` and `Footer`

## If not logged in:
* `/`
   * `SplashContent`
* `/login`
   * `LoginForm`
* `/signup`
   * `SignupForm`

## Either:
* `/users/:user_id/reviews`
  * `userReviewsIndex`
    * `userReviewsIndexItem`
* `/businesses`
  * `businessIndex`
    * `businessIndexItem`
    * `Map`
* `/businesses/:id`
  * `BusinessComponent`
    * `Location`
      * `Map`
    * `ReviewsIndex`
      * `ReviewsIndexItem`
* `/businesses/:business_id/reviews/new`
  * `ReviewForm`
* `/reviews/:reviewId`
  * `ShowReviewForm`
* `/reviews/:reviewId/edit`
  * `EditReviewForm`
