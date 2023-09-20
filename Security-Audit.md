## Identify Threats
The main threat within our system is a person seeking to impersonate another user to gain access to certain user roles. For example, a person attempting to access staff privileges. 

Another threat is that malicious users could steal passwords if they are stored in plaintext within the database using SQL Injection. Storing passwords in plaintext within a database can be a serious security risk, especially if an attacker gains access through SQL injection. In this type of attack, malicious code is injected into an application's input fields, allowing the attacker to execute arbitrary SQL commands and potentially steal sensitive information. If passwords are stored in plaintext within the database, they can be easily accessed and stolen by attackers. This can lead to a cascade of breaches if users have used the same password for multiple accounts. 

## Risks within the System
The CoffeeMaker system has a significant vulnerability that stems from the way that it handles API calls to create usernames and passwords. Specifically, the system is susceptible to attacks where strings that resemble API calls can be used to create usernames and passwords within the system. This represents a critical security flaw, as it could potentially allow attackers to pass unintended commands to the API system within CoffeeMaker.

The vulnerability is exacerbated by the way that the Hibernate system creates JSON strings to communicate within the CoffeeMaker system. Because of the way that these strings are constructed, attackers can easily inject malicious code into them, potentially enabling them to gain unauthorized access to the system and steal sensitive data. This represents a serious threat to the security of the CoffeeMaker system and the data that it stores.


## Mitigation
The best way to mitigate the vulnerability within the system is to not allow certain characters when a user is creating their account. 

To mitigate the risk of storing passwords, we implemented appropriate security measures, such as encrypting passwords using strong algorithms.
