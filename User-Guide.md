
<br><br>
**<mark>Team members:</mark> Andrei Marinescu, Kofi Osel, Hawad Ahmad**

<center> <h1>User Guide (Deliverable 5)</h1> </center>

#### When user accesses our Travel Tsunami website for the first time, he will land on the main page as a user that has not signed in yet.

<br />

### **<mark>—As Viewer—</mark>**

### Here the user will have access to:

- The main page <em>“Travel Tsunami”</em>
- The contact page <em>“Contact”</em>
- The cruise purchase area <em>“Cruises”</em>
- The plane purchase area <em>“Flights”</em>
- The sign up area where user can create an account <em>“Sign Up”</em>
- The login page where user may access client access <em>“Login”</em>

### Feature 1: <u>Disabled Contact information</u>

**Presentation :** When accessing the <em>“Contact”</em> page in the header as a viewer, the inputs where user is meant to insert information into the <em>“First name”</em>, <em>“Last Name”</em>, <em>“Email Address”</em>, and <em>“Subject”</em> will be dissabled. The button <em>“Submit”</em> is also dissabled so that nothing may happen.

**Goal of Feature:** The purpose of this feature is so that the user cannot send any questions to the administrator/database since they do not have the necessary requirements to ask a question.

**Use of Feature:** The use is to prevent spam emails from none users as well as the chance for the administrator to know who posed the question and respond to them directly.
<br><br>

### Feature 2: <u>Redirect Booking button</u>

**Presentation :** When accessing either the <em>“Cruises”</em> page or the <em>“Flights”</em> page, the user can view specific flights/cruises that are displayed by clicking the <em>“View”</em> link that is displayed to the right of the trip. Once clicked, the viewer will be able to access the booking page of the specific page and when the viewer clicks on the <em>“Book”</em> button, the viewer will be redirected to the <em>“Login”</em> page.

**Goal of Feature:** The goal would be to deny access to viewers to book trips since they do not possess required information for this task (such as cart or profile page).

**Use of Feature:** The use is to force user to login before being able to book the trip.
<br><br>

### **<mark>—As Viewer and signed in user—</mark>**

### Feature 3: <u>Header</u>

**Presentation :** When the user signs into his/her account, the header will be modified to display more information that differs from the viewers account.

**Goal of Feature:** Provide more interactive and personalised options for a signed in user and the opposite for those who are not signed in.

**Use of Feature:** When the user inputs correct inputs into the login page and signs into his/her account, the header will provide a signed in persons header while when the signed in user logs out, the header will change as a viewers header.
<br><br>

### Feature 4: <u>Google Maps API</u>

**Presentation :** Wether or not the user is signed in or not, when he/she accesses either the <em>“Cruises”</em> or the <em>“Flights”</em> page and clicks on the <em>“View”</em> link next to the specific trip, the user will see our API of google maps displaying the trajectory that the trip will take from the leaving from destination to the destination location.

**Goal of Feature:** The goal is to facilitate both viewers and signed in users with a visual representation of the trip.

**Use of Feature:** To display from where to where the trip will go. Display visual representation.
<br><br>

### Feature 5: <u>View Specific Flight</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, depending on which trip you have chosen, then when clicking on the link <em>"View"</em> it will display the appropriate information that the trip contains.

**Goal of Feature:** Display valid information for each individual trip.

**Use of Feature:** Used when the client wants to view a specific trip.
<br><br>

### Feature 6: <u>Searching trip leaving from to going to</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, we can select the dropdown information in the Filter Results section to select the information of Leaving from and for Going to. When clicking the button <em>"Search"</em>, the trips with the chosen information will be displayed.

**Goal of Feature:** Allows the user to view specific areas to travel to be efficient when searching rather than spending time searching through a large list of trips.

**Use of Feature:** When the user is on either the <em>"Cruises"</em> and the <em>"Flights"</em> pages. To facilitate the users lives when searching for something specific.
<br><br>

### Feature 7: <u>Clearing the Filter</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, after selecting a specific Leaving from and Going to destinations, the user will be able to click on <em>"Clear Filter"</em> link to return to the whole list of trips rather than the ones that you have chosen.

**Goal of Feature:** To return to the whole list of trips instead of the selected few chosen through the dropdown options.

**Use of Feature:** Displays only after specific trips are chosen and when clicked it will display all the trips.
<br><br>

### Feature 8: <u>Automatic Logout</u>

**Presentation :** When spending too much time on a single page without refreshing, the web application will automatically log out the user from his/her account.

**Goal of Feature:** This is for safety purposes since if the user were to leave without logging out of the account and someone else would take her computer, the account will be dissabled. So that no personal information gets divulged.

**Use of Feature:** Log out of the account when too much time has been spent without refreshing.
<br><br>

### **<mark>—As a signed in user—</mark>**

#### To sign in as a client, the user will have to access the <em>"Sign Up"</em> page and insert valid information so that the users username and password may be created so that they may insert it into the <em>"Login"</em> page.

### Here the user will have access to:

- The main page <em>“Travel Tsunami”</em>
- The contact page <em>“Contact”</em>
- The cruise purchase area <em>“Cruises”</em>
- The plane purchase area <em>“Flights”</em>
- The publish page <em>"Publish"</em>
- The cart page <em>“(cart icon)”</em>
- The profile page with users information <em>“Profile”</em>
- The logout button to logout of the session <em>"Logout"</em>

### Feature 9: <u>Sending Contact Information</u>

**Presentation :** When accessing the <em>"Contact"</em> page, the user will be able to insert information since it will be permitted for them to use. The information will be displayed on the database for the administrator to view (not created)

**Goal of Feature:** The goal of this feature is to allow a user to ask the administrator questions regarding the flights or any other reasons.

**Use of Feature:** Asking questions to the administrator.
<br><br>

### Feature 10: <u>Booking and Capacity Pt.1</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, if the [Spots left]/max of the specific trip that you view (by clicking the View link) is 0, then the <em>"Book"</em> button will be disabled from user from selecting.

**Goal of Feature:** Preventing users from selecting this trip since the maximum [Spots left]/max has been reached and it would be illogical to add more passengers for a full trip.

**Use of Feature:** When the [Spots left]/max hits 0 then it will disable the <em>"Book"</em> button.
<br><br>

### Feature 11: <u>Booking and Capacity Pt.2</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, if the [Spots left]/max of the specific trip that you view (by clicking the View link) is above 0, then the <em>"Book"</em> button will be enabled for the user to interact with.

**Goal of Feature:** To allow the user to book specific trip if there is still space left.

**Use of Feature:** For logical reasons, this will only be used when the capacity is above 0 for either the flights or the cruises page.
<br><br>

### Feature 12: <u>Selecting amount of Tickets</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, if the [Spots left]/max of the specific trip that you view (by clicking the View link) is above 0, the user will be able to add the amount of tickets using the scroll input next to the <em>"Amount of tickets"</em>. The amount cannot go over the maximum capacity for logical reasons and when the button <em>"Submit"</em> is clicked, the amount of tickets chosen will be substracted from the maximum capacity of the trip.

**Goal of Feature:** To choose the amount of tickets that the client would like to purchase.

**Use of Feature:** User can chose as many tickets as he/she wants as long as she can pay as well as there are enough places for them.
<br><br>

### Feature 13: <u>Display Booking Details</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, if the [Spots left]/max of the specific trip that you view (by clicking the View link) is above 0, and the client is content with the amount of tickets chosen, then when he/she clicks the <em>"Book"</em> button, it will redirect the user to the cart page displaying the trip and its respective information.

**Goal of Feature:** To display a history of trips that the user has selected in order for the client to view whenever they want.

**Use of Feature:** Useful when the constraints are fulfilled. Used to display trips details in the cart area.
<br><br>

### Feature 14 to 17: <u>Option to comment and review trips</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, when clicking on the <em>"View"</em> link of a specific trip, the user is able to see comment and review options **(1st feature)**. <u>(Does not display when not signed in)</u> User is able to insert their own personalised comments **(2nd feature)** including the option of inputing a rating **(3rd feature)** out of 5 stars. After inserting the valid information, by clicking the <em>"Submit!"</em> button, the user will see their comment and review whenever they access this trips details **(4th feature)**.

**Goal of Feature:** The purpose of this is to have a personalised comment and review so that if you go back to the page, user may see what they have previously said about it.

**Use of Feature:** Comment and review of specific trip.
<br><br>

### Feature 18-19: <u>Edit Comment and Review</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, as long as you are accessed on your personal account **(1st feature)**, you can edit trip by clicking the <em>"Edit"</em> link **(2nd feature)** when you have clicked on the "View" link of a trip you have commented which will then insert your new information and clicking the <em>"Save"</em> button.

**Goal of Feature:** Able to only see what the current account has commented and to edit that comment.

**Use of Feature:** Used to keep track of the users feelings of the trip (their comments and ratings)
<br><br>

### Feature 20: <u>Delete Comment and Review</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, as long as you are accessed on your personal account, you can delete trip by clicking the <em>"Delete"</em> link when you have clicked on the "View" link of a trip you have commented which will then delete user's comment and rating.

**Goal of Feature:** To delete the users comment and rating of the specific trip selected.

**Use of Feature:** To have the option to delete the information that you have previously inputed.
<br><br>

### Feature 21: <u>Publish Trip</u>

**Presentation :** When accessing the <em>"Publish"</em> page, the user can insert specific information for either Flight or Cruise and after all the information is inputed, user clicks on the <em>"Create"</em> button and the information will be displayed on either the <em>"Cruises"</em> or the <em>"Flights"</em> page depending on what they have chose in the type area as well as in the profile page.

**Goal of Feature:** User can create their own trips which will be displayed to everyone (signed in user or not).

**Use of Feature:** To create and display the trips.
<br><br>

### Feature 22-23: <u>Edit and Delete Trips from Details</u>

**Presentation :** In either the <em>"Cruises"</em> and the <em>"Flights"</em> pages, after a user click on the <em>"View"</em> link of his/her own trip that they have published, they will have 2 more buttons that will appear. **(1st feature)** An <em>"Edit"</em> button that allows user to edit the trip that is selected and after clicking the <em>"Save"</em> button the information will update. **(2nd feature)** The other button that will appear will be the <em>"Delete"</em> button which if clicked, the trip will be deleted and not longer displayed on either the list of flights or the list of cruises.

**Goal of Features:** To delete and edit the trip from the specific detail page.

**Use of Feature:** Whenever the user would want to touch up on the trip or delete it completely, he/she will have easy access to do so.
<br><br>

### Feature 24-25: <u>Delete options in cart page</u>

**Presentation :** Within the <em>"Cart"</em> page where the users bookings are displayed, user can either delete a single trip **(1st feature)** by clicking on the <em>"Delete"</em> link next to the chosen trip and it will dissapear from the list or you may delete all **(2nd feature)** trips by clicking <em>"Delete All"</em> button.

**Goal of Feature:** The goal would be for the user to have the liberty to delete selected few or all his/her trips from the cart page.

**Use of Feature:** If the user would like to delete a single one he'd click the <em>"Delete"</em> link and if he/she would want to delete all to click <em>"Delete All"</em> button.
<br><br>

### Feature 26: <u>View Profile Page</u>

**Presentation :** When clicking on the <em>"Profile"</em> button, the web application will fetch the specific users information.

**Goal of Feature:** Being able to have a personalised account and being able to come back seeing all the information still there.

**Use of Feature:** Being able to see the profile information and the interactions that it may provide.
<br><br>

### Feature 27-28: <u>Username and Password change</u>

**Presentation :** Within the profile page, there are buttons called <em>"Password Change"</em> which brings user to an input page where user may change their password by inputing proper information and clicking the <em>"Change"</em> button **(1st feature)** as well as <em>"Email Change"</em> where user may change their email by inputing valid information and clicking <em>"Change"</em> button **(2nd feature)**.

**Goal of Feature:** User may be able to alter their personal information/user credentials depending if they feel like it or not.

**Use of Feature:** If the user is not confident with his password, then he may change it to something better.
<br><br>

### Feature 29-30: <u>Modify Personal Information and Delete account</u>

**Presentation :** Here, when accessing the profile page, use may click on <em>"Modify Information</em> so that the initials displayed above may change to whatever please the user by inputing specific information and clicking <em>"Save"</em> button **(1st feature)**. On the other hand, there is the <em>"Delete Account"</em> button that allows the user to delete their account **(2nd feature)**. This will delete all user information so make sure that you want to do so.

**Goal of Feature:** The personal information one is meant for the user to have liberty with their account and the delete account is for when the user decides for one reason or another to leave the community and delete his account.

**Use of Feature:** Personalisation, and if the user just does not want/need an account anymore.
<br><br>

### Feature 31 to 33: <u> Add and edit about information</u>

**Presentation :** In the profile page, there is a button called <em>"Add About"</em> which allows user to alter their personal information on the page from the generic information to the information that he/she wishes to input by putting valid information and clicking the <em>"Create"</em> button **(1st feature)**. Once that is created, the button name will change to <em>"Edit About"</em> **(2nd feature)** in which if clicked, user may change once more the about information **(3rd feature)**.

**Goal of Feature:** For the user to have the privilege to edit the about information and if user is hesitant about what he/she has written, then to reinput information using the <em>"Edit About"</em> button.

**Use of Feature:** Editing about information multiple times.
<br><br>

### Feature 34 to 36:

**Presentation :** Finally within the profile page, the trip/trips information that user has created will be displayed depending if there are any or not. There are 2 modifications that can be made, the <em>"Update"</em> button may update information for the trip by inserting valid informations and clicking the <em>"Save"</em> button, while the <em>"Delete</em> link may be used to delete specific trip which will then not display on the list of cruises or the list of flights anymore.

**Goal of Feature:** To view users informations about the flights/cruises that they have made over time and having the capability to edit as well as deleting them.

**Use of Feature:** If there is a mistake in the information about the trip or if there is just no more use for this trip to be displain, the user may user these buttons.
<br>

#### Now that the features have all been accounted for, the signed in user will need to click on the <em>"Logout"</em> button in the header to log out of the account and then to stop the web application from running (since that is it). Thanks

<br><br>