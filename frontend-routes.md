* `Root`
   * `App`
      * `NavBar`
      * (main components (in this case deviations))
      * `Footer` (however not present in home/index page, all others have one)

The following routes, defined in App, will render components between NavBar and Footer.
* `/`
   * `HomePage` (collection of random deviations (popular ones))
* `/login`
   * `SessionForm`
* `/join`
   * `SessionForm`
* `/notifications/feedback`
   * `NoteIndex` (tab 1)
      * `NoteIndexItem`
   * `DeviationCommentIndex` (tab 2)
      * `DeviationCommentIndexItem`
* `/users/:userId` (on the site they do it by username)
   * `ProfileComponent`
   * `DeviationIndex`
      * `DeviationIndexItem`
   * `GalleryIndex` (optional)
      * `GalleryIndexItem`
         * `SelectDeviationItem`
   * `UserCommentIndex` (optional or CommentForm?)
      * `UserCommentIndexItem`
      * `ReplyItem` ((aka. ChildCommentItem) optional)
* `/users/:userId/favorites`
   * `FavoriteDeviationIndex`
      * `FavoriteDeviationIndexItem`
* `/deviations/new`
   * `DeviationForm`
* `/deviations/:deviationId`
   * `DeviationShow`
* `/deviations/:deviationId/edit`
   * `DeviationForm`