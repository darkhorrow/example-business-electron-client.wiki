The **Home** page of the app serves as a simple landing page. It has the following appearance (for user role = USER):

![Home Page USER](images/home-user.png)

To give a little of life to this page, a call to https://quotes.rest/ is done to get the *Quote of the day*. In order to not perform multiple calls with the same machine and browser, the quote is stored in the *localStorage* for a day since that call.

Moreover, all the pages that are displayed to authenticated users contain a navigation bar, that allows to navigate to all the possible options available for the user.
