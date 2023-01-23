# Feature List
## User Authentication
* New users can create a new account with an email, username, first name, last name, and password. These inputs are subject to constraints of which the user will be notified upon submission should they fail to meet them.
* Existing users can log in to their account using a "credential" (username or email) and a password.
* Only logged in users can access certain features such as the ability to create a spot, leave a review, and access reviews they have already left.
* A demo user feature exists for those who want to explore the site but do not have an account. This feature has access to the same functionality as a regular signed in user.
* Users can log out anytime and be directed to the home page.
## Spots
* Logged in users can create a spot which includes spot details such as an address and city. The user also has the option to submit an image for the spot, however, there is a default url provided if they choose not to. Once the submission is complete, the user will be redirected to the spot details page. 
* The spot details page can be accessed by both logged in users and not logged in users by clicking the spot on the home page. It can also be accessed directly after submission of a new spot. Logged in users who own the spot will have the "edit spot" and "delete spot" buttons available to them while logged in users who do not own the spot will have the "create review" button available to them. Users who are not logged in will have no functionality available to them.
* The edit spot function is subject to the same input constraints as the create spot function. Only those who own a spot may edit that spot and the edits will show up immediately upon submission.
* The delete spot function is available to spot owners on the spot details page. When the button is clicked the user will be redirected back to the home page.
## Reviews
* After clicking a spot and being redirected to the spot details page, a user can scroll down to view all reviews for that spot. Logged in users who have not already left a review can leave a review.
* Logged in users can view all reviews made by them by clicking the "user reviews" option in the profile dropdown menu. This will redirect the user to a new page where they can view and delete previews reviews they have made. 
* On the user reviews page, the user can delete reviews they have previously made by clicking the "delete review" button situated next to the corresponding review. This will immediately remove the review and the user can no longer view it.