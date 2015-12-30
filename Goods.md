Allows investors to purchase goods with cåin (Å) and retrieve them through the Åzone Futures Market website.

### Implementation
Set up a listing page to display each of the goods being offered for purchase (which will be stored in a map)
1.  Add new "Goods" app
  1.  add `/goods` folder in `/apps`
  2.  add `index.coffee` with routes for `/goods/*`
  3.  add routes.coffee
    1.  initialize with dependencies
    2.  add handler to render /goods template with list of goods from map
    3.  add handler to render specific good based on markdown in map
    4.  add handler to execute purchase of good and redirect to that good's page
  4.  add `/templates` folder
    1.  add template for goods listing page
  5.  add `/stylesheets` folder
    1.  add stylesheet for goods listing page
2.  require the app in lib/setup.coffee
  2.  add `/stylesheets/index.styl` and add it to `assets
  3.  