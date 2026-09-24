# Product Vision Board
 
<table>
  <tr>
    <th width="14%">VISION</th>
    <td colspan="4">
      Is a <b>marketplace</b> for <b>people who buy second-hand, refurbished and collectible items in online auctions</b>
      who have to <b>risk fraud, fake listings, items that never ship and losing their money when they bid on private sellers nobody has verified</b>.
      It is called <b>BidHaus</b> and is a <b>web application</b> that <b>verifies every seller's identity, holds each payment in escrow
      until the buyer confirms the item arrived as described, and shows a data-driven risk indicator on every auction</b>.
      Unlike <b>general peer-to-peer auction sites, where anyone can list anything with no identity check and no payment protection</b>,
      our <b>marketplace only lets verified sellers publish, releases money only after buyer confirmation, and turns transaction data
      into a fraud-risk and fair-price signal the buyer can see before bidding</b>.
    </td>
  </tr>
  <tr>
    <th>TARGET GROUP</th>
    <th>NEEDS</th>
    <th colspan="2">PRODUCT</th>
    <th>BUSINESS GOALS</th>
  </tr>
  <tr valign="top">
    <td>
      <b>Market segment</b><br>
      C2C online auctions for second-hand, refurbished and collectible goods in Colombia, starting in Medellín.
      Transactions between COP 200.000 and COP 8.000.000.
      <br><br>
      <b>Bidders</b> — users, do not pay<br>
      Adults 20–45 who buy second-hand tech, sneakers, watches and collectibles online. Have been scammed or know someone who was.
      Want a bargain but will not send money to a stranger.
      <br><br>
      <b>Private sellers</b> — users <i>and</i> customers<br>
      Individuals and small resellers with no store and no brand. They pay a commission on each closed auction.
      <br><br>
      <b>Out of scope</b><br>
      Established e-commerce businesses, regulated categories, international shipping.
    </td>
    <td>
      <b>Bidders — problem</b><br>
      No reliable way to know whether a private seller is real before paying: fake listings, items that never ship, money that cannot be recovered.
      <br><br>
      No objective reference for whether the price they are bidding is fair.
      <br><br>
      <b>Bidders — benefit</b><br>
      Bid and pay knowing the seller's identity was verified, the money is released only when they confirm the item, and a risky listing is flagged before they bid.
      <br><br>
      <b>Sellers — problem</b><br>
      Buyers distrust them by default, so items get fewer bids and sell below value.
      <br><br>
      <b>Sellers — benefit</b><br>
      A verified-seller badge and a public reputation that let them compete with stores.
    </td>
    <td colspan="2">
      <b>BidHaus</b> — web application (Python + Django) for auctions with verified sellers, escrow-protected payments and data analytics.
      <br><br>
      • Publish an auction with photographs<br>
      • Search and filter auctions<br>
      • Place a bid<br>
      • Display the bid history<br>
      • Automatic close and result notification<br>
      • Submit identity documents for verification<br>
      • Verified-seller badge<br>
      • Escrow: hold the payment until delivery<br>
      • Confirm reception and release the funds<br>
      • Open and resolve disputes<br>
      • Platform commission per closed auction<br>
      • Fraud-risk score per auction<br>
      • Fair-price range per category<br>
      • Seller reputation dashboard<br>
      • Sign-up, log in, rate the counterpart
      <br><br>
      <b>Stands out because</b> the buyer sees trust before bidding: verified identity, escrow, and a risk signal derived from the platform's own data.
      <br><br>
      <b>Feasible</b> in one semester: the team builds the auction engine, the escrow state machine and the analytics layer on Django and PostgreSQL.
    </td>
    <td>
      • Reduce the rate of transactions ending in a fraud dispute to under 1 %, and publish that number as the main differentiator.
      <br><br>
      • Generate revenue through a commission per closed auction, sustained by verified sellers who sell recurrently.
      <br><br>
      • Reach enough verified sellers per active category that bidders always find something worth bidding on.
      <br><br>
      • Turn buyer confidence into repeat bidding: increase the number of auctions per bidder per month.
    </td>
  </tr>
</table>

Bidhaus wiki pages · MD
# Requirements Prioritisation (MoSCoW)
 
**Team:** Only code · **Date:** 2026-08-04
**Technique used:** MoSCoW (Must have / Should have / Could have / Won't have this time).
 
| ID | Functionality / Characteristic | Priority |
|---|---|---|
| FR1 | Publish an auction. | Must |
| FR2 | Upload photos for an auction. | Must |
| FR3 | Search and filter auctions. | Must |
| FR4 | Display the bid history of an auction. | Must |
| FR5 | Place a bid. | Must |
| FR6 | Update the current price of an auction. | Must |
| FR7 | Close an auction automatically at its closing date. | Must |
| FR8 | Mark the winning bid of a closed auction. | Must |
| FR9 | Notify the winner of the auction result. | Should |
| FR10 | Notify the seller of the auction result. | Should |
| FR11 | Notify a bidder when they are outbid. | Should |
| FR12 | Consult own published auctions. | Should |
| FR13 | Consult own placed bids. | Should |
| FR14 | Retain the winner's payment in escrow. | Must |
| FR15 | Confirm the reception of an item. | Must |
| FR16 | Release the escrow funds to the seller. | Must |
| FR17 | Open a dispute. | Should |
| FR18 | Attach evidence files to a dispute. | Should |
| FR19 | Resolve a dispute. | Should |
| FR20 | Deduct the platform commission. | Should |
| FR21 | Submit identity documents for seller verification. | Must |
| FR22 | Display the verified-seller badge. | Must |
| FR23 | Approve or reject an identity-verification request. | Should |
| FR24 | Rate the counterpart after a transaction. | Should |
| FR25 | Calculate a fraud-risk score per auction. | Must |
| FR26 | Display the fraud-risk score of an auction. | Must |
| FR27 | Display the fair-price range of an item. | Could |
| FR28 | Display a seller reputation dashboard. | Could |
| FR29 | Place automatic proxy bids up to a maximum. | Could |
| FR30 | Sign-up. | Should |
| FR31 | Log in. | Should |
| FR32 | Log out. | Should |
| FR33 | Reset a forgotten password. | Should |
| FR34 | Offer international shipping. | Won't (now) |
| FR35 | Operate through a native mobile application. | Won't (now) |
| FR36 | Approve or reject an auction publication request. | Must |
| NFR1 | Store user passwords hashed. | Should |
| NFR2 | Register bids within 2 s with 20 concurrent bidders. | Should |
 
**Totals:** 16 Must · 17 Should · 3 Could · 2 Won't (now).
 
---
 
# Requirements Specification
 
### Functional requirements
 
| ID | Requirement | Priority |
|---|---|---|
| FR1 | The BidHaus system shall provide a registered seller with the ability to publish an auction with title, description, condition, category, starting price and closing date within 5 seconds. | Must |
| FR2 | The BidHaus system shall provide a seller with the ability to upload between 1 and 8 photos of at most 5 MB each per auction within 10 seconds. | Must |
| FR3 | The BidHaus system shall provide a user with the ability to search auctions by category, price range, condition and seller rating within 3 seconds. | Must |
| FR4 | The BidHaus system shall display the complete bid history of an auction, ordered from highest to lowest, within 3 seconds. | Must |
| FR5 | The BidHaus system shall provide a registered bidder with the ability to place a bid higher than the current highest bid of an auction within 2 seconds. | Must |
| FR6 | After a bid is registered, the BidHaus system shall update the current price of the auction within 2 seconds. | Must |
| FR7 | As soon as the closing date of an auction is reached, the BidHaus system shall close the auction within 30 seconds. | Must |
| FR8 | After an auction closes, the BidHaus system shall mark the highest bid as the winning bid within 30 seconds. | Must |
| FR9 | After an auction closes, the BidHaus system should be able to send a result notification towards the email service of the winning bidder within 2 minutes. | Should |
| FR10 | After an auction closes, the BidHaus system should be able to send a result notification towards the email service of the seller within 2 minutes. | Should |
| FR11 | The BidHaus system should be able to send an outbid notification towards the email service of the outbid bidder within 1 minute. | Should |
| FR12 | The BidHaus system should provide a registered user with the ability to consult all the auctions they have published within 3 seconds. | Should |
| FR13 | The BidHaus system should provide a registered user with the ability to consult all the bids they have placed within 3 seconds. | Should |
| FR14 | After an auction closes, the BidHaus system shall retain the payment of the winning bidder in an escrow account within 10 seconds. | Must |
| FR15 | The BidHaus system shall provide a buyer with the ability to confirm the reception of an item within 3 seconds. | Must |
| FR16 | After the buyer confirms the reception of an item, the BidHaus system shall release the retained funds towards the account of the seller within 24 hours. | Must |
| FR17 | The BidHaus system should provide a buyer with the ability to open a dispute for a completed transaction within 10 seconds. | Should |
| FR18 | The BidHaus system should provide a buyer with the ability to attach up to 5 evidence files to an open dispute within 10 seconds. | Should |
| FR19 | The BidHaus system should provide an administrator with the ability to resolve each open dispute within 24 hours. | Should |
| FR20 | As soon as the funds of an auction are released, the BidHaus system should deduct the platform commission from the payment of the seller within 10 seconds. | Should |
| FR21 | The BidHaus system shall provide a seller with the ability to submit an identity document for verification within 5 seconds. | Must |
| FR22 | The BidHaus system shall display the verified-seller badge on each auction published by a verified seller within 2 seconds. | Must |
| FR23 | The BidHaus system should provide an administrator with the ability to approve or reject each identity-verification request within 5 seconds. | Should |
| FR24 | After a transaction is completed, the BidHaus system should provide each participant with the ability to rate the counterpart from 1 to 5 stars within 3 seconds. | Should |
| FR25 | The BidHaus system shall calculate a fraud-risk score between 0 and 100 for each published auction within 1 minute. | Must |
| FR26 | The BidHaus system shall display the fraud-risk score of an auction within 3 seconds. | Must |
| FR27 | The BidHaus system could display the fair-price range of an auctioned item, calculated from the closing prices of the last 6 months in the same category and condition, within 3 seconds. | Could |
| FR28 | The BidHaus system could provide a verified seller with the ability to consult a dashboard with sales, average rating, disputes and completion rate within 5 seconds. | Could |
| FR29 | The BidHaus system could provide a bidder with the ability to define a maximum amount for automatic proxy bidding within 2 seconds. | Could |
| FR30 | The BidHaus system should provide a visitor with the ability to create an account with email, password and full name within 5 seconds. | Should |
| FR31 | The BidHaus system should provide a registered user with the ability to log in with email and password within 3 seconds. | Should |
| FR32 | The BidHaus system should provide a registered user with the ability to log out within 2 seconds. | Should |
| FR33 | The BidHaus system should provide a registered user with the ability to reset their password through a recovery link sent to their email within 2 minutes. | Should |
| FR34 | The BidHaus system won't provide a seller with the ability to offer international shipping. | Won't (now) |
| FR35 | The BidHaus system won't provide a user with the ability to operate through a native mobile application. | Won't (now) |
| FR36 | The BidHaus system shall provide an administrator with the ability to approve or reject an auction publication request within 5 seconds. | Must |
 
### Non-functional requirements
 
| ID | Requirement | Type | Priority |
|---|---|---|---|
| NFR1 | The BidHaus system should store all the user passwords hashed according to the OWASP password storage standard. | Security | Should |
| NFR2 | While at least 20 users are placing bids concurrently, the BidHaus system should register each bid within 2 seconds. | Performance | Should |
 
---
 
### Sprint distribution
 
Placement rule: Must → sprints 1–3 · Should → sprints 2–4 · Could → sprint 4 if time allows. Eight requirements per sprint, balanced for a team of three.
 
| Sprint | Requirements | Composition | What can be demonstrated |
|---|---|---|---|
| Sprint 1 | FR1, FR2, FR3, FR4, FR5, FR6, FR7, FR8 | 8 Must | The auction cycle end to end: publish with photos, browse, bid, see the bid history, automatic close and winning bid. Users are seeded through the Django admin |
| Sprint 2 | FR21, FR22, FR30, FR31, FR32, FR9, FR10, FR11 | 2 Must + 6 Should | Identity verification, verified-seller badge, real accounts and the result and outbid notifications |
| Sprint 3 | FR14, FR15, FR16, FR25, FR26, FR23, FR20, FR12, FR36 | 6 Must + 3 Should | The escrow money flow end to end, the fraud-risk score and the platform commission |
| Sprint 4 | FR13, FR17, FR18, FR19, FR24, FR33, NFR1, NFR2 | 8 Should | Disputes, reputation, account recovery, password hashing and performance |
| Sprint 4 (if time) | FR27, FR28, FR29 | 3 Could | Contingency — only if the sprint closes early |

# Elevator Spitch

Do you know why most people never buy that second-hand phone, that watch, those sneakers they found online? Not because of the price — because they don't know who is on the other side.

Every day someone transfers money to a stranger on a marketplace and receives nothing. No verification, no way to get the money back. And the honest seller pays for it too: nobody trusts them, so their items sell below what they're worth.

Today's apps web don't solve this. Marketplaces let anyone list anything with no identity check. Auction sites show you a rating — after the money is already gone. Both put the entire risk on the buyer and call it a reputation system.

That's where BidHaus is different.

BidHaus is an online auction marketplace for second-hand and collectible goods, built on two guarantees. Every seller is identity-verified before they can publish. And the winner's payment is held in escrow, released to the seller only after the buyer confirms the item arrived as described. If it doesn't, the money goes back.

There's a third thing nobody else does. Every auction, bid and dispute passes through our platform, so we turn that data into a fraud-risk score shown on the listing itself — before you bid, not after you've lost your money.

We're building the MVP now: the full auction cycle, seller verification, escrow-protected payments and the fraud-risk indicator.

Our goal is to keep fraud under one percent of transactions — and publish that number, because it *is* the product.

BidHaus turns bidding from a bet on a stranger into a transaction you can trust.

# Diagrams

## Component Diagram

<img width="925" height="431" alt="image" src="https://github.com/user-attachments/assets/c7b1319f-a95a-456c-9d46-29bfa41f05d3" />

## Data Diagram

<img width="1245" height="640" alt="image" src="https://github.com/user-attachments/assets/ae432577-7f8d-496e-9646-50780ecdf95b" />

## Deployment Diagram

<img width="1007" height="490" alt="image" src="https://github.com/user-attachments/assets/121809e0-c8e5-4bd3-8d6a-e39428904fdf" />

# Evaluation UX

[Evaluation_UX.xlsx](https://github.com/user-attachments/files/32579951/Evaluation_UX.xlsx)

# Brand Identity

## Logo
<img width="1440" height="570" alt="bidhaus-logotipo" src="https://github.com/user-attachments/assets/05571337-4e2a-4ceb-9434-211ce471ac9f" />


## Slogan

Puja con confianza.

## Color palette
<img width="1440" height="570" alt="bidhaus-paleta-de-color" src="https://github.com/user-attachments/assets/9038a1c9-793b-44e1-98fa-9e2ee03efd6f" />

# Updated diagrams

## Component Diagram
<img width="5672" height="1880" alt="BidHaus-componentes-sprint3 drawio" src="https://github.com/user-attachments/assets/ad06755e-b336-4568-85e8-a178518a4709" />

## Data Diagram
<img width="1200" height="1112" alt="Untitled Diagram-Page-2 drawio" src="https://github.com/user-attachments/assets/06c50198-bcc0-4be5-9508-6cab50fe27b0" /> 

## Deployment Diagram
<img width="1320" height="551" alt="image" src="https://github.com/user-attachments/assets/4c95d9b2-1ff0-4f8e-99cd-03e76364dd86" />

