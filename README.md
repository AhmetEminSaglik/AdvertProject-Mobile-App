# Advert App

An Android app where users share adverts with a photo, and see the adverts and contact details of others. This is a university project. I wrote the Android app in Java and the web service in Node.js, with some help on the web service from my friend [Necati Çuhadar](https://github.com/necatichdar).

<img src="images/5.png" alt="Home page with all adverts" width="300">

## Features

- Sign up, log in and update your profile
- Share, update and list your adverts
- Home page with the adverts of all users
- Advert page with the owner's contact details

## Technologies

- **Mobile:** Java, Android SDK, Volley, Picasso
- **Backend:** Node.js, Express, Sequelize, MySQL

## Run

You need Node.js, MySQL and Android Studio.

1. Clone the project and create an empty MySQL database named `advertproject`:

   ```
   git clone https://github.com/AhmetEminSaglik/AdvertProject-Mobile-App.git
   ```

2. Write your MySQL username and password in `nodejs-api/app/config/db.config.js`.

3. Start the web service. It creates the tables and runs on port 3000. The repo has no `package.json`, so install the packages by name:

   ```
   cd AdvertProject-Mobile-App/nodejs-api
   npm init -y
   npm install express cors sequelize mysql2 express-validator dotenv
   node index.js
   ```

4. Open `androidStudio` in Android Studio and run it on an emulator. The app connects to `10.0.2.2:3000`, which is your computer.

## Screenshots

<table>
<tr><td width="50%"><img src="images/1.png" alt="Sign up"><br>Sign up</td><td width="50%"><img src="images/2.png" alt="Log in"><br>Log in</td></tr>
<tr><td width="50%"><img src="images/3.png" alt="New advert"><br>New advert</td><td width="50%"><img src="images/4.png" alt="My adverts"><br>My adverts</td></tr>
<tr><td width="50%"><img src="images/6.png" alt="Profile"><br>Profile</td><td width="50%"><img src="images/7.png" alt="Update profile"><br>Update profile</td></tr>
<tr><td width="50%"><img src="images/8.png" alt="Update advert"><br>Update advert</td><td width="50%"><img src="images/9.png" alt="Advert details"><br>Advert details</td></tr>
</table>

<details>
<summary>Two users at the same time</summary>

<table>
<tr><td width="50%"><img src="images/10.png" alt="Two phones with different users"><br>Two phones with different users</td><td width="50%"><img src="images/11.png" alt="A new user with no adverts, next to the home page"><br>A new user with no adverts, next to the home page</td></tr>
<tr><td width="50%"><img src="images/12.png" alt="Sharing an advert"><br>Sharing an advert</td><td width="50%"><img src="images/13.png" alt="The new advert on the home page of both phones"><br>The new advert on the home page of both phones</td></tr>
<tr><td width="50%"><img src="images/14.png" alt="An advert and the profile of its owner"><br>An advert and the profile of its owner</td><td width="50%"><img src="images/15.png" alt="The owner changes the phone number"><br>The owner changes the phone number</td></tr>
<tr><td width="50%"><img src="images/16.png" alt="The advert shows the new number"><br>The advert shows the new number</td></tr>
</table>

</details>
