* `Root`
   * `App`
      * `NavBar`
      * `Main components` (in this case deviations)
      * `Footer` (however not present in home/index page, all others have one)

The following routes, defined in App, will render components between NavBar and Footer.
* `/`
   * `HomePage` (collection of random deviations (bonus: popular ones))
* `/login`
   * `SessionForm`
* `/join`
   * `SessionForm`
* `/users/:user_id/notes` (bonus feature)
   * `NoteIndex` (tab 1)
      * `NoteIndexItem`
   * `UserCommentIndex` (tab 2)
      * `UserCommentIndexItem`
      * `UserReplies`
* `/users/:userId` (on the site they do it by username)
   * `ProfileComponent`
   * `DeviationIndex`
      * `DeviationIndexItem`
   * `GalleryIndex` (optional/bonus content)
      * `GalleryIndexItem`
         * `SelectDeviationItem`
* `/users/:userId/favorites`
   * `FavoriteDeviationIndex`
      * `FavoriteDeviationIndexItem`
* `/deviations/new`
   * `DeviationForm`
* `/deviations/:deviationId`
   * `DeviationShow`
* `/deviations/:deviationId/edit`
   * `DeviationForm`