# Product Vision Board — BidHaus
 
**Team:** Only code · **Date:** 2026-08-04
 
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
---
 
<details>
<summary>Markdown fallback (if the HTML table does not render)</summary>
**VISION**
 
Is a marketplace for people who buy second-hand, refurbished and collectible items in online auctions who have to risk fraud, fake listings, items that never ship and losing their money when they bid on private sellers nobody has verified. It is called BidHaus and is a web application that verifies every seller's identity, holds each payment in escrow until the buyer confirms the item arrived as described, and shows a data-driven risk indicator on every auction. Unlike general peer-to-peer auction sites, where anyone can list anything with no identity check and no payment protection, our marketplace only lets verified sellers publish, releases money only after buyer confirmation, and turns transaction data into a fraud-risk and fair-price signal the buyer can see before bidding.
 
| TARGET GROUP | NEEDS | PRODUCT | BUSINESS GOALS |
|---|---|---|---|
| **Market segment**<br>C2C online auctions for second-hand and collectible goods in Colombia, starting in Medellín. COP 200.000–8.000.000 per transaction.<br><br>**Bidders** — users, do not pay<br>Adults 20–45 who buy second-hand tech, sneakers, watches and collectibles online. Have been scammed or know someone who was.<br><br>**Private sellers** — users *and* customers<br>Individuals and small resellers with no store and no brand. They pay a commission per closed auction.<br><br>**Out of scope**<br>Established e-commerce, regulated categories, international shipping. | **Bidders — problem**<br>No reliable way to know whether a private seller is real before paying.<br><br>No objective reference for a fair price.<br><br>**Bidders — benefit**<br>Bid and pay with a verified seller, escrow, and a risk signal shown before bidding.<br><br>**Sellers — problem**<br>Buyers distrust them by default, so items sell below value.<br><br>**Sellers — benefit**<br>A verified badge and a public reputation to compete with stores. | Web application (Python + Django).<br><br>• Publish an auction with photographs<br>• Search and filter auctions<br>• Place a bid<br>• Display the bid history<br>• Automatic close and notification<br>• Identity verification<br>• Verified-seller badge<br>• Escrow: hold the payment<br>• Confirm reception, release funds<br>• Disputes<br>• Platform commission<br>• Fraud-risk score<br>• Fair-price range<br>• Seller reputation dashboard<br>• Sign-up, log in, ratings | • Fraud dispute rate under 1 %, published as the main differentiator.<br><br>• Revenue through a commission per closed auction.<br><br>• Enough verified sellers per active category.<br><br>• Repeat bidding: more auctions per bidder per month. |
 
</details>

## Requirements Prioritisation (MoSCoW)  

 **Team:** Only code · **Date:** 2026-07-27  

**Technique used:** MoSCoW (Must have / Should have / Could have / Won't have this time).
 
| ID | Functionality / Characteristic | Priority |
|---|---|---|
| FR1 | Publish an auction. | Must |
| FR2 | Upload photos for an auction. | Must |
| FR3 | Search and filter auctions. | Must |
| FR4 | Display the bid history of an auction. | Must |
| FR5 | Place a bid. | Must |
| FR6 | Close an auction automatically at its closing date. | Must |
| FR7 | Notify the winner and the seller of the auction result. | Must |
| FR8 | Notify a bidder when they are outbid. | Should |
| FR9 | Consult own published auctions and placed bids. | Should |
| FR10 | Retain the winner's payment in escrow. | Must |
| FR11 | Release the escrow funds to the seller. | Must |
| FR12 | Open a dispute with evidence files. | Should |
| FR13 | Resolve a dispute. | Should |
| FR14 | Deduct the platform commission. | Should |
| FR15 | Submit identity documents for seller verification. | Must |
| FR16 | Display the verified-seller badge. | Must |
| FR17 | Approve or reject an identity-verification request. | Should |
| FR18 | Rate the counterpart after a transaction. | Should |
| FR19 | Calculate and display a fraud-risk score per auction. | Must |
| FR20 | Display the fair-price range of an item. | Could |
| FR21 | Display a seller reputation dashboard. | Could |
| FR22 | Place automatic proxy bids up to a maximum. | Could |
| FR23 | Sign-up. | Should |
| FR24 | Log in. | Should |
| FR25 | Reset a forgotten password. | Should |
| FR26 | Offer international shipping. | Won't (now) |
| FR27 | Operate through a native mobile application. | Won't (now) |
| NFR1 | Store user passwords hashed. | Should |
| NFR2 | Register bids within 2 s under concurrent load. | Should |
 
**Totals:** 12 Must · 12 Should · 3 Could · 2 Won't (now).
 
---
 
## Requirements Specification 
 
### Functional requirements
 
| ID | Requirement | Priority |
|---|---|---|
| FR1 | The BidHaus system shall provide a registered seller with the ability to publish an auction with title, description, condition, category, starting price and closing date within 5 seconds. | Must |
| FR2 | The BidHaus system shall provide a seller with the ability to upload between 1 and 8 photos of at most 5 MB each per auction within 10 seconds. | Must |
| FR3 | The BidHaus system shall provide a user with the ability to search auctions by category, price range, condition and seller rating within 3 seconds. | Must |
| FR4 | The BidHaus system shall display the complete bid history of an auction, ordered from highest to lowest, within 3 seconds. | Must |
| FR5 | The BidHaus system shall register a bid higher than the current highest bid and update the current price within 2 seconds. | Must |
| FR6 | As soon as the closing date of an auction is reached, the BidHaus system shall close the auction and mark the highest bid as the winning bid within 30 seconds. | Must |
| FR7 | After an auction closes, the BidHaus system shall be able to send a result notification towards the email service of the winning bidder and the seller within 2 minutes. | Must |
| FR8 | The BidHaus system should be able to send an outbid notification towards the email service of the outbid bidder within 1 minute. | Should |
| FR9 | The BidHaus system should provide a registered user with the ability to consult all the auctions they have published and all the bids they have placed within 3 seconds. | Should |
| FR10 | After an auction closes, the BidHaus system shall retain the winner's payment in an escrow account until the buyer confirms delivery, within 10 seconds. | Must |
| FR11 | After the buyer confirms reception of an item, the BidHaus system shall release the retained funds towards the seller's account within 24 hours. | Must |
| FR12 | The BidHaus system should provide a buyer with the ability to open a dispute and attach up to 5 evidence files within 10 seconds. | Should |
| FR13 | The BidHaus system should provide an administrator with the ability to resolve each open dispute by releasing the funds to the seller or refunding the buyer, within 24 hours. | Should |
| FR14 | As soon as the funds of an auction are released, the BidHaus system should deduct the platform commission from the seller's payment within 10 seconds. | Should |
| FR15 | The BidHaus system shall provide a seller with the ability to submit an identity document and a selfie for verification within 5 seconds. | Must |
| FR16 | The BidHaus system shall display the verified-seller badge on each auction published by a verified seller within 2 seconds. | Must |
| FR17 | The BidHaus system should provide an administrator with the ability to approve or reject each identity-verification request within 5 seconds. | Should |
| FR18 | After a transaction is completed, the BidHaus system should provide each participant with the ability to rate the counterpart from 1 to 5 stars within 3 seconds. | Should |
| FR19 | The BidHaus system shall calculate and display a fraud-risk score between 0 and 100 for each published auction within 1 minute. | Must |
| FR20 | The BidHaus system could display the fair-price range of an auctioned item, calculated from the closing prices of the last 6 months in the same category and condition, within 3 seconds. | Could |
| FR21 | The BidHaus system could provide a verified seller with the ability to consult a dashboard with sales, average rating, disputes and completion rate within 5 seconds. | Could |
| FR22 | The BidHaus system could provide a bidder with the ability to define a maximum amount for automatic proxy bidding within 2 seconds. | Could |
| FR23 | The BidHaus system should provide a visitor with the ability to create an account with email, password and full name within 5 seconds. | Should |
| FR24 | The BidHaus system should provide a registered user with the ability to log in with email and password within 3 seconds. | Should |
| FR25 | The BidHaus system should provide a registered user with the ability to reset their password through a recovery link sent to their email within 2 minutes. | Should |
| FR26 | The BidHaus system won't provide a seller with the ability to offer international shipping. | Won't (now) |
| FR27 | The BidHaus system won't provide a user with the ability to operate through a native mobile application. | Won't (now) |
 
### Non-functional requirements
 
| ID | Requirement | Type | Priority |
|---|---|---|---|
| NFR1 | The BidHaus system should store all the user passwords hashed according to the OWASP password storage standard. | Security | Should |
| NFR2 | While at least 200 users are placing bids concurrently, the BidHaus system should register each bid within 2 seconds. | Performance | Should |
 
---
 
### Sprint distribution
 
Placement rule: Must → sprints 1–3 · Should → sprints 2–4 · Could → sprint 4 if time allows. Six requirements per sprint, balanced for a team of three.
 
| Sprint | Requirements | Composition | What can be demonstrated |
|---|---|---|---|
| Sprint 1 | FR1, FR2, FR3, FR4, FR5, FR6 | 6 Must | The auction cycle end to end: publish with photos, browse, bid, see the bid history, automatic close. Users are seeded through the Django admin |
| Sprint 2 | FR7, FR15, FR16, FR23, FR24, NFR1 | 3 Must + 3 Should | Real accounts, identity verification, verified-seller badge and result notifications |
| Sprint 3 | FR10, FR11, FR19, FR17, FR8, FR14 | 3 Must + 3 Should | The escrow money flow, the fraud-risk score and the platform commission |
| Sprint 4 | FR12, FR13, FR9, FR18, FR25, NFR2 | 6 Should | Disputes, personal activity area, reputation, account recovery and performance |
| Sprint 4 (if time) | FR20, FR21, FR22 | 3 Could | Contingency — only if the sprint closes early |
