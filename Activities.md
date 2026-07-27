## Product Vision Board

<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-25" src="https://github.com/user-attachments/assets/52a119e6-a349-4d4b-a2a7-6849d666c2c9" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-28" src="https://github.com/user-attachments/assets/8f0c9bac-fb11-4678-8bd9-e58e4ecb965b" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-30" src="https://github.com/user-attachments/assets/09715977-6a78-4bf0-b1cc-bc24056cf429" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-32" src="https://github.com/user-attachments/assets/3fb3a293-7554-4fb9-a12a-cc0e91080761" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-36" src="https://github.com/user-attachments/assets/69a577d9-86c9-45c9-8ebf-4ce14b21187e" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-38" src="https://github.com/user-attachments/assets/7aeaff33-9d00-4183-99e8-05c6ccfc3071" />

 
## Requirements Prioritization
 
**Date:** 2026-07-28 · **Team:** Only code  

**Technique used:** MoSCoW (Must / Should / Could / Won't have)
 
**Sprint placement:** Must → sprints 1–3 · Should → sprints 2–4 · Could → sprint 4 if time allows
 
| # | ID | MoSCoW | Requirement | Sprint |
|---|---|---|---|---|
| 1 | R-01 | M | THE BidHaus system SHALL PROVIDE a visitor WITH THE ABILITY TO create an account with email, password and full name WITHIN 5 seconds. | 1 |
| 2 | R-02 | M | THE BidHaus system SHALL PROVIDE a registered user WITH THE ABILITY TO log in with email and password WITHIN 3 seconds. | 1 |
| 3 | R-26 | M | THE BidHaus system SHALL STORE ALL THE user passwords hashed ACCORDING TO the OWASP password storage standard. | 1 |
| 4 | R-08 | M | THE BidHaus system SHALL PROVIDE a registered seller WITH THE ABILITY TO publish an auction with title, description, condition, category, starting price and closing date WITHIN 5 seconds. | 1 |
| 5 | R-10 | M | THE BidHaus system SHALL PROVIDE a user WITH THE ABILITY TO search auctions by category, price range, condition and seller rating WITHIN 3 seconds. | 1 |
| 6 | R-04 | M | THE BidHaus system SHALL PROVIDE a seller WITH THE ABILITY TO submit an identity document and a selfie for verification WITHIN 5 seconds. | 1 |
| 7 | R-06 | M | THE BidHaus system SHALL DISPLAY THE verified-seller badge on EACH auction published by a verified seller WITHIN 2 seconds. | 2 |
| 8 | R-12 | M | THE BidHaus system SHALL REGISTER a bid higher than the current highest bid and UPDATE the current price WITHIN 2 seconds. | 2 |
| 9 | R-13 | M | AS SOON AS the closing date of an auction is reached THE BidHaus system SHALL CLOSE THE auction and MARK the highest bid as the winning bid WITHIN 30 seconds. | 2 |
| 10 | R-14 | M | AFTER an auction closes THE BidHaus system SHALL BE ABLE TO SEND a result notification TOWARDS the email service of the winning bidder and the seller WITHIN 2 minutes. | 3 |
| 11 | R-17 | M | AFTER an auction closes THE BidHaus system SHALL RETAIN the winner's payment in an escrow account until the buyer confirms delivery WITHIN 10 seconds. | 3 |
| 12 | R-18 | M | AFTER the buyer confirms reception of an item THE BidHaus system SHALL RELEASE THE retained funds TOWARDS the seller's account WITHIN 24 hours. | 3 |
| 13 | R-09 | S | THE BidHaus system SHOULD PROVIDE a seller WITH THE ABILITY TO upload BETWEEN 1 AND 8 photos of at most 5 MB each per auction WITHIN 10 seconds. | 2 |
| 14 | R-05 | S | THE BidHaus system SHOULD PROVIDE an administrator WITH THE ABILITY TO approve or reject EACH identity verification request WITHIN 5 seconds. | 2 |
| 15 | R-11 | S | THE BidHaus system SHOULD DISPLAY THE complete bid history of an auction ordered from highest to lowest WITHIN 3 seconds. | 2 |
| 16 | R-15 | S | THE BidHaus system SHOULD BE ABLE TO SEND an outbid notification TOWARDS the email service of the outbid bidder WITHIN 1 minute. | 3 |
| 17 | R-16 | S | THE BidHaus system SHOULD PROVIDE a registered user WITH THE ABILITY TO consult ALL THE auctions they have published and ALL THE bids they have placed WITHIN 3 seconds. | 3 |
| 18 | R-21 | S | AS SOON AS the funds of an auction are released THE BidHaus system SHOULD DEDUCT THE platform commission from the seller's payment WITHIN 10 seconds. | 3 |
| 19 | R-19 | S | THE BidHaus system SHOULD PROVIDE a buyer WITH THE ABILITY TO open a dispute and attach up to 5 evidence files WITHIN 10 seconds. | 4 |
| 20 | R-20 | S | THE BidHaus system SHOULD PROVIDE an administrator WITH THE ABILITY TO resolve EACH open dispute by releasing the funds to the seller or refunding the buyer WITHIN 24 hours. | 4 |
 
### Not selected in the top 20
 
| ID | MoSCoW | Requirement | Sprint |
|---|---|---|---|
| R-22 | S | THE BidHaus system SHOULD CALCULATE and DISPLAY a fraud-risk score between 0 and 100 for EACH published auction WITHIN 1 minute. | 4 |
| R-07 | S | AFTER a transaction is completed THE BidHaus system SHOULD PROVIDE EACH participant WITH THE ABILITY TO rate the counterpart from 1 to 5 stars WITHIN 3 seconds. | 4 |
| R-03 | S | THE BidHaus system SHOULD PROVIDE a registered user WITH THE ABILITY TO reset their password through a recovery link sent to their email WITHIN 2 minutes. | 4 |
| R-27 | S | WHILE at least 200 users are placing bids concurrently THE BidHaus system SHOULD REGISTER EACH bid WITHIN 2 seconds. | 4 |
| R-23 | C | THE BidHaus system COULD DISPLAY THE fair-price range of an auctioned item calculated from the closing prices of the last 6 months in the same category and condition WITHIN 3 seconds. | 4 (if time) |
| R-24 | C | THE BidHaus system COULD PROVIDE a verified seller WITH THE ABILITY TO consult a dashboard with sales, average rating, disputes and completion rate WITHIN 5 seconds. | 4 (if time) |
| R-25 | C | THE BidHaus system COULD PROVIDE a bidder WITH THE ABILITY TO define a maximum amount for automatic proxy bidding WITHIN 2 seconds. | 4 (if time) |
 
### Won't have (this time)
 
| ID | Requirement | Reason |
|---|---|---|
| R-W1 | THE BidHaus system WON'T PROVIDE a seller WITH THE ABILITY TO offer international shipping. | Outside the market segment defined in the Product Vision Board |
| R-W2 | THE BidHaus system WON'T PROVIDE a user WITH THE ABILITY TO operate through a native mobile application. | The course requires a web application |
 
---
---
 
# PAGE 2 — Functional Requirements
 
## Functional Requirements
 
**Date:** 2026-07-28 · **Team:** Only code
**Template:** Mazo, Jaramillo, Vallejo & Medina (2020) — requirements specification template
 
```
[Condition] (optional)   IF / WHILE / DURING / IN CASE / AFTER / BEFORE / AS SOON AS
[System]                 THE <system or module name>
[Priority]               SHALL (essential) | SHOULD (recommended) | COULD (desirable)
[Activity]               <PROCESS VERB>                                    (autonomous)
                         PROVIDE <who> WITH THE ABILITY TO <process verb>  (user interaction)
                         BE ABLE TO <PROCESS VERB> FROM|TOWARDS <system>   (interface)
[Object]                 A | AN | THE | EACH | <X> | BETWEEN <A> AND <B> | ALL THE
[Validation criteria]    WITHIN <time> | ACCORDING TO <standard> | IN <condition>
```
 
### Accounts and identity
 
| ID | Requirement | Priority |
|---|---|---|
| R-01 | THE BidHaus system SHALL PROVIDE a visitor WITH THE ABILITY TO create an account with email, password and full name WITHIN 5 seconds. | M |
| R-02 | THE BidHaus system SHALL PROVIDE a registered user WITH THE ABILITY TO log in with email and password WITHIN 3 seconds. | M |
| R-03 | THE BidHaus system SHOULD PROVIDE a registered user WITH THE ABILITY TO reset their password through a recovery link sent to their email WITHIN 2 minutes. | S |
| R-04 | THE BidHaus system SHALL PROVIDE a seller WITH THE ABILITY TO submit an identity document and a selfie for verification WITHIN 5 seconds. | M |
| R-05 | THE BidHaus system SHOULD PROVIDE an administrator WITH THE ABILITY TO approve or reject EACH identity verification request WITHIN 5 seconds. | S |
| R-06 | THE BidHaus system SHALL DISPLAY THE verified-seller badge on EACH auction published by a verified seller WITHIN 2 seconds. | M |
| R-07 | AFTER a transaction is completed THE BidHaus system SHOULD PROVIDE EACH participant WITH THE ABILITY TO rate the counterpart from 1 to 5 stars WITHIN 3 seconds. | S |
 
### Auctions and bidding
 
| ID | Requirement | Priority |
|---|---|---|
| R-08 | THE BidHaus system SHALL PROVIDE a registered seller WITH THE ABILITY TO publish an auction with title, description, condition, category, starting price and closing date WITHIN 5 seconds. | M |
| R-09 | THE BidHaus system SHOULD PROVIDE a seller WITH THE ABILITY TO upload BETWEEN 1 AND 8 photos of at most 5 MB each per auction WITHIN 10 seconds. | S |
| R-10 | THE BidHaus system SHALL PROVIDE a user WITH THE ABILITY TO search auctions by category, price range, condition and seller rating WITHIN 3 seconds. | M |
| R-11 | THE BidHaus system SHOULD DISPLAY THE complete bid history of an auction ordered from highest to lowest WITHIN 3 seconds. | S |
| R-12 | THE BidHaus system SHALL REGISTER a bid higher than the current highest bid and UPDATE the current price WITHIN 2 seconds. | M |
| R-13 | AS SOON AS the closing date of an auction is reached THE BidHaus system SHALL CLOSE THE auction and MARK the highest bid as the winning bid WITHIN 30 seconds. | M |
| R-14 | AFTER an auction closes THE BidHaus system SHALL BE ABLE TO SEND a result notification TOWARDS the email service of the winning bidder and the seller WITHIN 2 minutes. | M |
| R-15 | THE BidHaus system SHOULD BE ABLE TO SEND an outbid notification TOWARDS the email service of the outbid bidder WITHIN 1 minute. | S |
| R-16 | THE BidHaus system SHOULD PROVIDE a registered user WITH THE ABILITY TO consult ALL THE auctions they have published and ALL THE bids they have placed WITHIN 3 seconds. | S |
 
### Escrow and payments
 
| ID | Requirement | Priority |
|---|---|---|
| R-17 | AFTER an auction closes THE BidHaus system SHALL RETAIN the winner's payment in an escrow account until the buyer confirms delivery WITHIN 10 seconds. | M |
| R-18 | AFTER the buyer confirms reception of an item THE BidHaus system SHALL RELEASE THE retained funds TOWARDS the seller's account WITHIN 24 hours. | M |
| R-19 | THE BidHaus system SHOULD PROVIDE a buyer WITH THE ABILITY TO open a dispute and attach up to 5 evidence files WITHIN 10 seconds. | S |
| R-20 | THE BidHaus system SHOULD PROVIDE an administrator WITH THE ABILITY TO resolve EACH open dispute by releasing the funds to the seller or refunding the buyer WITHIN 24 hours. | S |
| R-21 | AS SOON AS the funds of an auction are released THE BidHaus system SHOULD DEDUCT THE platform commission from the seller's payment WITHIN 10 seconds. | S |
 
### Data analytics
 
| ID | Requirement | Priority |
|---|---|---|
| R-22 | THE BidHaus system SHOULD CALCULATE and DISPLAY a fraud-risk score between 0 and 100 for EACH published auction WITHIN 1 minute. | S |
| R-23 | THE BidHaus system COULD DISPLAY THE fair-price range of an auctioned item calculated from the closing prices of the last 6 months in the same category and condition WITHIN 3 seconds. | C |
| R-24 | THE BidHaus system COULD PROVIDE a verified seller WITH THE ABILITY TO consult a dashboard with sales, average rating, disputes and completion rate WITHIN 5 seconds. | C |
| R-25 | THE BidHaus system COULD PROVIDE a bidder WITH THE ABILITY TO define a maximum amount for automatic proxy bidding WITHIN 2 seconds. | C |
 
**Total functional requirements: 25**
 
### Non-functional requirements
 
| ID | Requirement | Type | Priority |
|---|---|---|---|
| R-26 | THE BidHaus system SHALL STORE ALL THE user passwords hashed ACCORDING TO the OWASP password storage standard. | Security | M |
| R-27 | WHILE at least 200 users are placing bids concurrently THE BidHaus system SHOULD REGISTER EACH bid WITHIN 2 seconds. | Performance | S |