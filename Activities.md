## Product Vision Board

<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-25" src="https://github.com/user-attachments/assets/52a119e6-a349-4d4b-a2a7-6849d666c2c9" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-28" src="https://github.com/user-attachments/assets/8f0c9bac-fb11-4678-8bd9-e58e4ecb965b" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-30" src="https://github.com/user-attachments/assets/09715977-6a78-4bf0-b1cc-bc24056cf429" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-32" src="https://github.com/user-attachments/assets/3fb3a293-7554-4fb9-a12a-cc0e91080761" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-36" src="https://github.com/user-attachments/assets/69a577d9-86c9-45c9-8ebf-4ce14b21187e" />
<img width="1227" height="686" alt="Screenshot From 2026-07-26 16-43-38" src="https://github.com/user-attachments/assets/7aeaff33-9d00-4183-99e8-05c6ccfc3071" />

## Requirements Prioritization

| # | ID | Requirement | Sprint |
|---|---|---|---|
| 1 | M | THE BidHaus system SHALL PROVIDE a visitor WITH THE ABILITY TO create an account with email, password and full name, confirming the registration within 5 seconds | 1 |
| 2 | M | THE BidHaus system SHALL PROVIDE a registered user WITH THE ABILITY TO log in with email and password, granting access within 3 seconds | 1 |
| 3 | M | THE BidHaus system SHALL store ALL THE user passwords using a one-way hashing algorithm, so that no password can be retrieved in plain text from the database | 1 |
| 4 | M | THE BidHaus system SHALL PROVIDE a registered seller WITH THE ABILITY TO publish an auction with title, description, condition, category, starting price and closing date, publishing it within 5 seconds | 1 |
| 5 | M | THE BidHaus system SHALL PROVIDE a user WITH THE ABILITY TO search auctions by category, price range, condition and seller rating, returning results within 3 seconds | 1 |
| 6 | M | THE BidHaus system SHALL PROVIDE a seller WITH THE ABILITY TO submit an identity document and a selfie for verification, confirming reception within 5 seconds | 2 |
| 7 | M | THE BidHaus system SHALL display THE verified-seller badge on EACH auction published by a verified seller, within 2 seconds of loading the page | 2 |
| 8 | M | IF a bidder submits an amount higher than the current highest bid THEN THE BidHaus system SHALL register the bid and update the current price within 2 seconds | 2 |
| 9 | M | AS SOON AS the closing date of an auction is reached THE BidHaus system SHALL close the auction and mark the highest bid as the winning bid within 30 seconds | 2 |
| 10 | M | AFTER an auction closes THE BidHaus system SHALL notify the winning bidder and the seller TOWARDS their registered email within 2 minutes | 3 |
| 11 | M | AFTER an auction closes THE BidHaus system SHALL retain the winner's payment in an escrow account, blocking its transfer to the seller until delivery is confirmed, registering the operation within 10 seconds | 3 |
| 12 | M | IF the buyer confirms reception of the item THEN THE BidHaus system SHALL release the retained funds TOWARDS the seller's account within 24 hours | 3 |
| 13 | S | THE BidHaus system SHOULD PROVIDE a seller WITH THE ABILITY TO upload BETWEEN 1 AND 8 photos per auction, each one under 5 MB, storing them within 10 seconds | 1 |
| 14 | S | THE BidHaus system SHOULD PROVIDE an administrator WITH THE ABILITY TO approve or reject EACH identity verification request, updating the seller status within 5 seconds | 2 |
| 15 | S | THE BidHaus system SHOULD display THE complete bid history of an auction, ordered from highest to lowest, within 3 seconds | 2 |
| 16 | S | IF a bidder is outbid THEN THE BidHaus system SHOULD notify that bidder TOWARDS their registered email within 1 minute | 3 |
| 17 | S | THE BidHaus system SHOULD PROVIDE a registered user WITH THE ABILITY TO consult ALL THE auctions they have published and ALL THE bids they have placed, within 3 seconds | 3 |
| 18 | S | AS SOON AS the funds of an auction are released THE BidHaus system SHOULD deduct THE platform commission from the seller's payment, registering the transaction within 10 seconds | 3 |
| 19 | S | IF the buyer opens a dispute within 5 days of delivery THEN THE BidHaus system SHOULD PROVIDE the buyer WITH THE ABILITY TO attach up to 5 evidence files, registering the dispute within 10 seconds | 4 |
| 20 | S | THE BidHaus system SHOULD PROVIDE an administrator WITH THE ABILITY TO resolve EACH open dispute by releasing the funds to the seller or refunding the buyer, executing the decision within 24 hours | 4 |