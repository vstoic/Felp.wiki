* `/`
  + `Home`

* `/login`
  + `SessionForm`

* `/signup`
  + `SessionForm`

* `/users/:user_id/reviews`
  + `UserReviewsIndex`
    + `UserReviewsIndexItem`

* `/businesses`
  + `BusinessesIndex`
    + `BusinessIndexItem`
  + `Map`

* `/businesses/:id`
  + `BusinessComponent`
  + `Map`
  + `Hours`
  + `ReviewsIndex`
    + `ReviewsIndexItem`

* `/businesses/:businessId/reviews/new`
  + `ReviewForm`

* `/reviews/:reviewId`
  + `ReviewShow`

* `/reviews/:reviewId/edit`
  + `EditReviewForm`