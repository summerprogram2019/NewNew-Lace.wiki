# Introduction Document Goals
## Main Product Features and Capabilities
Golden Threads is a travel app with a focus on making physical cross-currency payments easier. As part of this, it also aims to include some basic information to help make these transactions easier - things such as a phrasebook and cultural tips for engaging in transactions. Golden Threads aims to provide a simple interface which helps make what once could be a complex task, simple - how it should be. The features the app hopes to implement to bring this vision to fruition include:
* Multiple 'Wallets' of varying currencies
* Ability to pay using PayWave and QR Codes, all inside the app
* Phrases and Cultural Information to aid transactions
* Ability to seamlessly transfer cash between currencies


# UML Modeling
## Deployment Diagrams
The following diagram shows the configuration of the components that exist within each run-time processing node.
![](https://github.com/summerprogram2019/NewNew-Lace/raw/master/Presentation/Deployment.png)

## Class Diagrams
A class diagram was also constructed to display the structure of system classifiers within the app.

<p align="center">
  <img src="https://github.com/summerprogram2019/NewNew-Lace/raw/master/Presentation/ClassDia.png" alt="Application Class Diagram">
<p>

## State Diagram
To show off predicted system behaviour, a state diagram was constructed. This state diagram shows how each “page” of the app will act when given external stimulus.
![](https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/StateDiagram.png)

The app starts with a login splash screen to introduce users to the app. This page was planned to have quick information boxes, showing account info. The splash screen would give way to a login details page, which has accompanying “forgot password” and “new user” sections.

After a successful login, the first screen decided to show to users is the “wallets”. This section of the app has easy access to any of the three pages; “Wallet”, “Culture”, and “Rates”. The “wallets” section would also have access to pop-ups where users could convert currencies or add additional wallets. It also has access to three additional, money-related page; “Payment”, “People”, and “Cards”.

From the “People” section, there would be an option to add other users. “Payment” would include an option to process a payment. “Cards” would have options for adding cards, and for adding other types of payment.

All pages, barring pop-ups, would have access to the settings menu in the form of a side menu. This menu would also have the logout option.


# Security
User data would be encrypted using PBKDF2 [(Wikipedia link)](https://en.wikipedia.org/wiki/PBKDF2) technology. This would generate a unique key for encryption when users create a password (which the key would be based on). This key would be used to decrypt data when users enter the password, which would also allow for new passwords to continue to work (if the user has to input the previous password first).

The [SafetyNet](https://developer.android.com/training/safetynet/index.html) API would also be used to enhance the security of the app, as well as ensuring payments are safe for users.
# Non-Functional Requirements 
Ref. # | Description
:-----:|:-----------
01 | The app shall be secure
02 | The app will place privacy and security of information as its number one priority
03 | The app will abide with all local legislation regarding transactions and handling of money
04 | The app's phrasebook will only contain useful and topical phrases, so as not to clutter the app and keep it effective
05 | The app will allow users to create an account
06 | The app will allow users to sign out and delete their account
07 | The app will allow users to transfer money between currencies
08 | The app will allow users to transfer money between users

For functional requirements, see [this page](https://github.com/summerprogram2019/NewNew-Lace/wiki/Specifications-on-Software-Requirements-(SRS)#othernon-functional-requirements 'SRS: Requirements').

# User Interface Prototype
## Prototype Overview
### Wire-frames
To start the development of the interface, rough wire-frames were constructed, detailing approximate layouts and inter-page connections.
![](https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/Wireframe.png)

This included a rough idea of what information should be included in "wallets"
<p align="center">
<img src="https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/Wallet%20Info.png" alt="Wallet Information" height="400">
</p>

Following the rough wire-frames, coloured (albeit still rough) wire-frames were created. This gave a layout for the login screen, and also set the theme for the app design.
![](https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/Login%20Mockup.png)

### Image Mock-ups
Based upon the coloured wire-frames, a more concretely themed and designed app structure was created. First was the login screen.
<p align="center">
<img src="https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/Mock-Ups/Login.png" height="500">
</p>

There were two mock-ups for the wallets page.

<p align="center">
<img src="https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/Mock-Ups/Wallet1.png" height="500">
<img src="https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/Mock-Ups/Wallet2.png" height="500">
</p>

Finally, the menu sidebar, and a blank page template for future pages.

<p align="center">
<img src="https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/Mock-Ups/Menu.png" height="500">
<img src="https://github.com/summerprogram2019/NewNew-Lace/raw/master/Images/Mock-Ups/Blank.png" height="500">
</p>