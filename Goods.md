Allows investors to purchase goods with cåin (Å) and retrieve them through the Åzone Futures Market website.

### Implementation
####Part I: Set up a listing page to display each of the goods being offered for purchase (which will be stored in a map)

1.  Add new "Goods" app
  1.  add `/goods` folder in `/apps`
  2.  add `index.coffee` with routes for `/goods/*`
  3.  add routes.coffee
    1.  initialize with dependencies
    2.  add handler to render /goods template with list of goods from map
    3.  add handler to render specific good based on markdown in map
  4.  add `/templates` folder
    1.  add templates for the goods listing page
  5.  add `/stylesheets` folder
    1.  add stylesheet for goods listing page
  6.  add the map file with all the goods for sale
  7.  add the thumbnail image files to `/public/images`
2.  mount the app by requiring it in `/lib/setup.coffee`
3.  import the app stylesheets for stylus compilation in `/assets/all.styl`
4.  add Goods to the main nav in `/components/nav/templates/index.jade`

_Note: at this point you can test to see if the Goods page has been implemented by running these commands from the command line:_  
1.  `make assets`  
2.  `npm run dev`  
_Then wait a few moments for the build script to complete, then open `localhost:5000/goods` in a browser to check if the page is active._

####Part III: Set up a page for goods to be retrieved/consumed
1.  add template for the individual good page in `/apps/goods/templates`
2.  add request NPM module to `package.json` and run `npm update` on the command line
2.  add stylesheet for individual good page in `/apps/goods/stylesheets`

####Part III: Connect purchases to the kernel and investor (user) database
1.  add handler to execute purchase of good and redirect to that good's page in `/apps/goods/routes.coffee`
2.  add purchase method to 

####Part IV: Add purchases to the investor's profile page
1.  add goods tab to `/apps/portfolio/templates/index.jade`
2.  add GET route to handle /portfolio/:id/goods in `/apps/portfolio/index.coffee`
3.  add route to render goods template in `/apps/portfolio/routes.coffee`
4.  add template for the goods tab at `/apps/portfolio/templates/goods.jade`
5.  add stylesheet for goods tab at `/apps/portfolio/stylesheets/goods.styl`
6.  import goods.styl into main index stylesheet at `/apps/portfolio/stylesheets/index.styl`

###Next Steps
This can be further refined by adding a modal that gives more information to the potential buyer before they make their purchase.