# Depository Hub

**Depository Hub** is an open-source web application that allows users to create and manage bank accounts, transfer funds, generate payment cards, and make payments using these cards or directly from their accounts. It is designed to connect multiple banking systems via the _CentralApi_, enabling secure financial transactions between different instances of **Depository Hub** deployed on various machines.

## Documentation

### [Getting Started](https://github.com/black-thumb/depository-hub/wiki/Getting-started)
> **This page provides crucial information on configuring Depository Hub and the CentralApi.**

Depository Hub comprises two core components: the web application for bank account management and the _CentralApi_, which securely links different instances of Depository Hub across machines. This enables processing of [global transfers](https://github.com/black-thumb/depository-hub/wiki/Money-transfers#Global--worldwide-transfers), [card payments](https://github.com/black-thumb/depository-hub/wiki/Cards#Purchases), and [direct payments](https://github.com/black-thumb/depository-hub/wiki/Direct-payments).

## Project Links

We've established a network connecting two Depository Hub instances with a [DemoShop](https://github.com/black-thumb/depository-hub/wiki/DemoShop) through the _CentralApi_. This network supports all the features of Depository Hub, including [Global Transfers](https://github.com/black-thumb/depository-hub/wiki/Money-transfers#global--worldwide-transfers), [Direct Payments](https://github.com/black-thumb/depository-hub/wiki/Direct-payments), and [Card Payments](https://github.com/black-thumb/depository-hub/wiki/Cards#purchases).

| Project | Address |
|---------|---------|
| **DemoShop** | [https://depositoryhub-demoshop.com/](https://depositoryhub-demoshop.com/) |
| **Test Bank 1** <br><br> **Transfer details:** <br> * Bank name - _Depository Hub_ <br> * Bank country - _Germany_ <br> * Bank code - _ABC_ | [https://depositoryhub-1.com/](https://depositoryhub-1.com/) |
| **Test Bank 2** <br><br> **Transfer details:** <br> * Bank name - _Depository Hub 2_ <br> * Bank country - _Netherlands_ <br> * Bank code - _CBA_ | [https://depositoryhub-2.com/](https://depositoryhub-2.com/) |

All the above projects feature demo accounts with pre-registered credentials:

| Email                 | Password  |
|-----------------------|-----------|
| test@test.com          | Test123$  |

Furthermore, each created bank account is preloaded with a starting balance of €500 for demonstration purposes.

### [Bank Accounts](https://github.com/black-thumb/depository-hub/wiki/Bank-accounts)
Bank accounts store essential details like the account holder's information, account balance, transaction history, creation date, and more.

### [Money Transfers](https://github.com/black-thumb/depository-hub/wiki/Money-transfers)
Depository Hub supports two types of money transfers: internal transfers and global/wide-area transfers.

### [Cards](https://github.com/black-thumb/depository-hub/wiki/Cards)
Cards can be used to make purchases on external websites via the _CentralApi_.

### [Direct Payments](https://github.com/black-thumb/depository-hub/wiki/Direct-payments)
Direct payments enable secure transactions directly from bank accounts, eliminating the need for card details on external platforms.

### [DemoShop](https://github.com/black-thumb/depository-hub/wiki/DemoShop)
DemoShop is an example web application that implements both direct and card payment systems.

### [User Settings](https://github.com/black-thumb/depository-hub/wiki/User-settings)

### [Bank Administration](https://github.com/black-thumb/depository-hub/wiki/Bank-administration)

***

**Technologies Used:**
* C#
* ASP.NET Core
* ASP.NET Core MVC
* ASP.NET Core Web API
* Entity Framework Core
* Asymmetric & Hybrid Encryption
* jQuery
* AJAX
* HTML
* CSS
* Bootstrap

***