## Organization for Frontend Components:

* `<Root />`
  * `<App />`
- - -

The following routes will be defined in the `App` Component.


## If not logged in:

* `/`
  * SplashPage
    * `<LoginHeader />`
    * `<SignUpPrompt />`
    * `<Footer />` (personal links)
* `/login`
  * `<LoginForm />`
* `/signup`
  * `<SignUpForm />`
  
## If logged in:

* `/` (exact)
  * Redirects to `/browse`
* `/browse`
  * `<NavBar />`
  * `<FeaturedTitle />`
  * `<GenreIndex />` (may be "CategoryIndex" instead)
    * `<GenreRow />` (may be "CategoryRow" instead, i.e. "Popular on Netflix", "My List", "Action Films", etc.)
      * `<TitleItem />`
  * `<Footer />`
* `/browse/genre/:id`
  * `<NavBar />`
  * `<GenreIndex />`
    * `<TitleItem />`
  * `<Footer />`
* `/browse/genre/my-list`
  * `<NavBar />`
  * `<GenreIndex />`
    * `<TitleItem />`
  * `<Footer />`
* `/title/:titleId`
  * `<TitleShow />` (similar to `<TitleItem />`, but more elaborate)
* `/watch/:titleId`
  * `<VideoPlayer />` (expands to full screen upon visiting frontend route)
* `/YourAccount`
  * `<NavBar />`
  * `<AccountSettings />`
  * `<Footer />`

## Modals:

* profiles
* manage profiles
* title show