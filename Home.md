
![Screenshot 2020-03-31 at 7 39 15 PM](https://user-images.githubusercontent.com/44470728/78034696-e2bd6c00-7389-11ea-82f6-15e5cf18dcf2.png)

### Fig: 1.1
* Fig: 1.1 home page. After launching the apps it will be show. 
* For button, i used stackView
* For image, i used image view
* When we click login button, it will be show login page and if we click exit button, it would be exit from app
* If we click start button than it will go next page and show quiz contents 
* For hidden navigation bar in the home page i used...  
_**override func viewWillAppear(_ animated: Bool) {**_
         _**super.viewWillAppear(animated)**_
         _**navigationController?.setNavigationBarHidden(true, animated: false)**_
     _**}**_
* For showing the navigation bar in the next page i used....   
_**override func viewDidDisappear(_ animated: Bool) {**_
        _**super.viewDidDisappear(animated)**_
        _**navigationController?.setNavigationBarHidden(false, animated: true)**_
    _**}**_



![Screenshot 2020-03-31 at 7 40 14 PM](https://user-images.githubusercontent.com/44470728/78039824-68dcb100-7390-11ea-94aa-dcb19119ad72.png)

### Fig: 1.2
* This is the Content page of Bangla Grammer App
* I used here tableView for visible the content of Bangla Grammer
* I used array for put the content data


![Screenshot 2020-03-31 at 7 40 38 PM](https://user-images.githubusercontent.com/44470728/78035026-5a8b9680-738a-11ea-8882-03125f0e7924.png)

### Fig: 1.3
* This is the quiz part page
* Here show the 4 option for every individual question and the options show randomly
* And also use hints, skip button
* When user clicked the tableView row cell than the content data pass the quiz part page and show the all question under the contents and also show the four option of every individual question of grammer
* For pass content data i used userdefaults way
* Putting the question and option, i used array
* For matching contents data with question part, i used switch catch and for loop.
* I used sound system. If user press wrong answer than the system provide wrong sound and also if the user press correct answer the system provide right sound.

![Screenshot 2020-03-31 at 7 41 01 PM](https://user-images.githubusercontent.com/44470728/78035194-93c40680-738a-11ea-82de-8311ebc0c8ef.png)

### Fig: 1.4
* This is the leaderboard
* After completing the quiz ,this leaderboard will be visible
* This leaderboard show the total question, total correct question and score
* From this leaderboard you will be able to move home page and you would be able retry the quiz again.

![Screenshot 2020-03-31 at 7 39 28 PM](https://user-images.githubusercontent.com/44470728/78035262-adfde480-738a-11ea-8560-9ce2e18d7c84.png)

### Fig: 1.5
* This is the Signin page
* If you sign in than you will be able to given quiz test.
* For Signin page i used Firebase Authenticaion

![Screenshot 2020-03-31 at 7 39 37 PM](https://user-images.githubusercontent.com/44470728/78035336-cbcb4980-738a-11ea-9388-0021e82995c9.png)

### Fig: 1.6
* This is Signup page.
* For Signup i used Firebase Authentication.

![Screenshot 2020-03-31 at 7 39 56 PM](https://user-images.githubusercontent.com/44470728/78035481-fb7a5180-738a-11ea-875b-3535fa2cddb5.png)

Fig: 1.7
* This is the alert part option
* If you clicked yes than you would be exit otherwise not.