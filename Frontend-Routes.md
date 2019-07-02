### `Component Organization`
***
* Root
   * App
   * NavBar
   * Main Component
   * Footer

### `Routes`
***
* `/`
   * splash
* `/signup`
   * SessionForm
* `/login`
   * SessionForm
* `/restaurants`
   * RestIndex
     * RestIndexItem
* `/restaurants/:restId`
   * RestShow
     * ReviewsIndex
       * ReviewsIndexItem
     * TagsIndex
       * TagsIndexItem
     * ReservationForm
* `/reservations`
   * ReservationIndex
     * ReservationIndexItem
* `/favorites`
   * FavoriteIndex
     * FavoriteIndexItem

