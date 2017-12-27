# Front End Routes:
* _'#/'_
* _'#/photos'_
* _'#/photos/:photo_id'_
* _'#/albums'_
* _'#/album/:album_id/:photo_id'_
* _'#/login'_
* _'#/signup'_
* _'#/user/:user_id'_

***




# Back End Routes:
## Photo
* **Photo Show Page:** _GET to '/photos/:id'_
* **Upload Photo Page:** _POST to '/photos'_
* **Photo Index Page:** _GET to '/photos'_
* **Photo Destroy:** _DELETE to '/photos/:id'_
***
## Album
* **Album Show Page:** _GET to '/albums/:id'_ 
* **Album Index Page:** _GET to '/albums'_
* **Album Create Page:** _POST to '/albums'_
* **Album Destroy:** _DELETE to '/albums/:id'_
***
## Comment
* **Comment Create:** _POST to '/photos/:id/comments'_
* **Comment Destroy:** _DELETE to '/comments/:id'_
***
## User
* **User create:** _POST to '/user'_
* **User Show Page**: _GET to '/user/:id'_
***
## Session
* **Session Create:** _POST to '/session'_
* **Session Destroy:**  _DELETE to '/session'_