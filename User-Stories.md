# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Portfolio

* After logging in, I want to be able to:
  * See my portfolio of stock holdings from the landing page after Login. 
    * My portfolio should include the total market value (stock holdings + uninvested cash)
    * My portfolio should be displayed with a line graph, which should be able to be updated through various historical time points (i.e. 1D, 1W, 1M
    * My portfolio page should show my buying power (uninvested cash)
    * My portfolio should show my stock holdings with: stock ticker symbol, number of shares owned, and daily percent change.
  * See the most recent user opinions on stocks
* From my account, I should be able to:
  * Add money to my account from my bank account
  * Withdraw money from my account to my bank account
  * Buy whole or fractional shares of stocks. I want these stocks to be added to my portfolio after purchasing.
  * Sell whole or fractional shares of stocks. 

## Stock Details

* After clicking on a stock, I want to be able to see stock details, which include:
  * Current price of the stock and percent change as of market open
  * A line graph showing price fluctuation
  * If I own any of the stock, I want to see my position on the stock, including:
    * Number of shares owned
    * Total market value
    * Average cost per share
    * Portfolio diversity
    * Today's return
  * Small paragraph of company detail
  * Each stock should have "Opinions" generated from users
    * I should be able to add opinions for the stock
    * I should be able to edit my opinions for the stock
    * I should be able to delete my opinions for the stock

## Watchlists

* After logging in, I want to be able to:
  * See my watchlists of stocks
    * My watchlists should include lists of stocks that I have favorited
    * Clicking on a stock in my watchlist should take me to the stock details page
  * Create new watchlists 
  * Edit the watchlist name
  * Add stocks to any existing watchlists
  * Delete stocks from any existing watchlists
  * Delete watchlists

## Search 

* I want to be able to use the search function to search for any stocks by name or ticker




