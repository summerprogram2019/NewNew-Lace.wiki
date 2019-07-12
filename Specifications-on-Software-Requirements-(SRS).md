# Introduction
## The Project: A Brief Overview
Titled _Golden Threads_, this project entails the design and development of technologies focused on financial information and balance tracking. Through the use of a mobile app, the project aims to reduce the difficulty of fund management for international travellers. This will be completed based upon three key features:

1. Multi-currency balance tracking using numerous wallets (referred to as _walletech_);
1. Comprehensive exchange rate information, with in-app conversion capabilities (referred to as _ERL_, from **E**xchange **R**ate **L**ookup); and
1. Useful cultural tips for major locations, especially focusing on money related advice (referred to as _LCI_ from **L**ocal **C**ultural **I**nformation).

For more information, see the [Iteration One](https://github.com/summerprogram2019/NewNew-Lace/wiki/Iteration-One 'Iteration One') page.
## Goals
1. To develop an Android application that helps users travelling to foreign countries by providing them with a solution to the problem of getting money in a foreign country. This will be achieved by providing the user with the ability to create multiple wallets of different currencies and transfer money between them. These wallets are then able to be used in their respective countries (i.e China, Russia, Spain).
2. To display the current exchange rates for each user based on their local currency.
3. To supply cultural information on many different countries to assist the user in their travels. This will include:
   * Country General Information
   * Cultural Taboos
   * Financial Tips (i.e tipping customs)

## Scope
As mentioned above, there are three features of focus; _Walletech_, _ERL_, and _LCI_.

### Feature One: _Walletech_
_Walletech_ is a system of multi-currency balances (wallets) that users can use to store monetary credit for their countries of choice. It is planned for users to be able to link their current credit or debit cards to a corresponding currency, to keep the wallet stocked, while also creating a virtual copy of said card, giving users easy access to payment options. This same technology will also allow for the creation of virtual cards and QR codes for other balances, to assist with purchases. Additionally, the wallet system will link with the _ERL_, giving users a fast and convenient method to transfer between currencies.

### Feature Two: _ERL_
The _ERL_ is a large database storing regularly updated information on inter-currency exchange rates. This will serve as a powerful tool to bring information to travellers in a fast and convenient manner. As stated above, the _ERL_ will link with _Walletech_ to provide fast transfers between currencies. These types of transactions will also be accompanied by a detailed breakdown of price conversions, including taken transfer fees and commission.

### Feature Three: _LCI_
The _LCI_ is an information heavy section of the app, with the purpose of providing information to users (especially new travellers). It does so in three sections. Firstly, It offers tips for dealing with money in destination countries, ensuring travellers are prepared to make purchases and handle money in other sections. Secondly, it has brief overviews of pertinent “DOs and DONT’S” for destinations, so that users can navigate ambiguous situations. Finally, it contains a phrase book of commonplace sayings and phrases, ensuring users can navigate conversations, at least partially.

### Extra Information
The initial stage of the project will cover an app with limited functionality, for proof of concept purposes. This app will have the exchange rate info for a large number of countries, into AUD. It will also showcase cultural and _Walletech_ specific features (such as balance holding and exchanges), focusing on five key countries:
* Australia
* China
* Russia
* Spain
* The United States of America

This stage will also include login/sign-up screens.

The second iteration will seek to build on core functionality and round out the user experience. The main focus of this iteration will be constructing a visually appealing app aesthetic, that also gives users an appropriate and easily understood experience. This iteration will also aim to introduce language swapping.

## Glossary
Term | Definition
---|---
Walletech | Proprietary system of balances used in the _Golden Threads_ app. Handles currencies of various multiple countries.
ERL | Acronym for **E**xchange **R**ate **L**ookup. Handles real-time, exchange rate data.
LCI | Initialism for **L**ocal **C**ultural **I**nformation. Serves as a guidebook for inexperienced travellers.

# Use Cases
## Actor & Stakeholder Table
Name of Actor | Stakeholder Classification | Consideration Justification
---|---|---
Standard User|End-User|Standard, no-fee app user. Has access to **INFO** wallets, and is charged a commission of **INFO** on exchanges. Uses the app for money management, exchanges, and cultural information.
Premium User|End-User|Subscription account, paying **INFO** per month. Has access to **INFO** wallets, and is charged a commission of **INFO** on exchanges. Uses the app for money management, exchanges, and cultural information.
Enterprise X Accounts|End-User|Subscription account. Has access to **INFO** Enterprise accounts. Monthly Fee depends on X number of accounts that are licensed. Has access to unlimited wallets, and is charged a commission of **INFO** on exchanges. Is a company lending account licenses to frequently travelling employees.

# User Stories
## Case 1 - Eloise
Eloise is a young Australian woman, studying Arts at Griffith University. She wants to travel overseas but cannot afford to go often. She wants to explore and visit a variety of countries in one trip. She is comfortable utilising technology including popular social media applications and other common platforms targeted towards youth. As she isn’t a frequent overseas traveler and has a lack of real world experienced, she doesn’t really understand the exchange rates and cultural norms in other countries. She only speaks English but wants to travel to countries that do not necessarily speak English. She is worried that if she travels overseas, her money won’t be easily accessible upon arrival. 

We can solve this problem by providing Eloise with a single app to help organise her money while traveling, help translate basic phrases and introduce her to the taboos of where she's traveling.

## Case 2 - Oleg
Oleg is a middle-aged salesman for a large company with international branches, making him a frequent international business traveler. To ensure deals go well, Oleg spends a lot of time researching the locations he will visit. Being a businessman, he has large funds to finance his trips, so dealing with money is an important aspect of his trips. This means he needs to access funds in his destination country, as well as view information on money in other countries.
Oleg is used to working with the technology he has, due to practice, but finds it hard to move to new technologies.

To help solve Oleg's problems, our app is simple and familiar - no need to try and move with new technologies here! Additionally, Oleg can look forward to impressing business partners in new countries with the easy-to-use culture guide found in our app. Finally, our app will aim to help Oleg with both competitive rates and an easy, one-step system for transferring money. 

## Case 3 - Karen
Karen is a retired elderly woman that enjoys long walks on the beach, prancercise, and spending time with her grandkids. She has spent most of her life in Australia and travels rarely, once a year at most. Karen can’t remember the last time she travelled overseas. Karen is not great at technology and often must ask one of her grandchildren to help her. She is concerned that when she goes overseas to China in the coming summer, she and her husband will be scammed or mugged, and they will not have enough money to live. This is because of a past experience Karen had; she travelled to Malaysia for two weeks, but because of incorrect currency conversions, did not bring enough money for the two weeks and had to visit the embassy to get more money. This scarred her, so she wants to make sure she has an easy way to get more money overseas next time.

Our app provides a very easy-to-use interface which, when combined with our cultural knowledge resources, information on how to budget and ease of transfer between different currencies, solves all of Karen's problems in one hit.


# Other/Non-Functional Requirements
## Environmental Requirements
There are a variety of environmental requirements employed to create the prototype for Golden Threads

Tool | Description
---|---
Google Chrome | Web browser used for research and for access to version control
Github | Version Control platform used for the project
Android Studio | IDE used for developing the application and writing all source code
phpMyAdmin | Used to create and operate the databases

In addition, once the app is fully functional there will be other requirements, such as a bank card and account.

 
## Hardware Requirements
Tool | Description
---|---
Internet Connection | Required both for the development: to download IDEs, access the version control platform, view web pages for research and to communicate and plan tasks; and additionally for the use of the app: to access updated exchange rates and transfer funds
Laptop | Computer to run Android Studio and develop the app
Android Mobile | To see how the app fully functions on a non-emulator device, and to get an overall feel for how the app acts and feels in its natural environment.

## Additional Requirements
For the app to fully work, there will be legal requirements, in terms of working with governmental bodies and financial institutions to make sure that all security precautions are accounted for and local laws are followed. 

More general requirements can be found [here](https://github.com/summerprogram2019/NewNew-Lace/wiki/Software-Design-Specification-(SDS)#non-functional-requirements 'SDS: Non-Functional Requirements').

