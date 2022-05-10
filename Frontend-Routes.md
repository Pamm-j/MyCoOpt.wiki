# REMy Frontend Routes
* `/`
  * Splash
  * CategoryIndexList
* `/login`
  * SessionForm
    * if logged in, the sign in/sign up buttons will show an avatar instead
* `/signup`
  * SessionForm
* `/category`
  * CategoryIndex
* `/category/:categoryId`
  * CategoryShow
* `/gear/:gearId`
  * ItemShow
  * ReviewForm (can only submit form if logged in)
  * ReviewIndex
  * ReviewIndexItem
* `/cart`
  * CartIndex
