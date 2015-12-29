Allows investors to purchase goods with cåin (Å) and retrieve them through the Åzone Futures Market website.

### Implementation
1.  Add new "Goods" app with boilerplate folders
2.  add `index.coffee` with routes for `/goods/*`
3.  add routes.coffee
  1.  initialize with dependencies
  2.  add handler to render /goods template with list of goods from map
  3.  add handler to render specific good based on markdown in map
  4.  add handler to execute purchase of good and redirect to that good's page
4.  require the app in lib/setup.coffee
  2.  add `/stylesheets/index.styl` and add it to `assets
  3.  