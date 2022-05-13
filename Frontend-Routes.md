# My Co-opt Header Components
  * Greeting

# My Co-opt Frontend Routes
* `/`
  * CategoryIndexList
  * Splash
* `/login`
  * SessionForm
    * if logged in, the sign in/sign up buttons will show an avatar instead
* `/signup`
  * SessionForm
* `/category`
  * CategoryIndexList
  * CategoryIndex
* `/category/:categoryId`
  * CategoryIndexList
  * CategoryShow
* `/equipment/:equipmentId`
  * CategoryIndexList
  * ItemShow
  * ReviewForm (can only submit form if logged in)
  * ReviewIndex
  * ReviewIndexItem
* `/cart`
  * CategoryIndexList
  * CartIndex
