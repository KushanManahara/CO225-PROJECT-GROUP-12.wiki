Data can be categorized as permanent and temporary. Permanent data is stored in the server permanently and updated in necessary instances. Temporary data is stored in required instances and they are cleared in times which is described as follows.

These data is stored in four different tables in a database in a server.

**User table** 
* When the users join this app, they have to fill out the registration form which requires their email, name, and a password. These data is stored in user table along with a unique ID. Apart from that, this table automatically stores the joined date. Also, when users start bidding in an auction, it keeps a bid count and the current balance of his wallet account. These details are updated as necessary.

**Auction results**
* This table contains the results of auctions, namely, auction number, cryptocurrency type, winning price, winner's ID and also the initial amount along with an unique ID for the record. These details should be automatically updated after every auction finishing. These details are used for security reasons and also for viewing previous auction details in users' accounts which is an additional feature.

**Initial values**
* When a user starts bidding for an cryptocurrency initially, the price is extracted from an online platform via an API and stored in here along with currency type and initialized time. This data is used to compare the other bidding prices for the same currencies and finally to choose the winner. When the auction ends, the crypto symbols and respective initial values are obtained by this table for winner selection and then the table is cleared.

**Bidding Table**
* This table contains bidding details in an auction. Fields are bidding_ID, email, currency, amount, bidding time. When a user starts bidding on an ongoing auction for a certain cryptocurrency, that user's email is recorded here along with the cryptocurrency he bid on and the bidding time. At the end of an auction, bidders and their bidding amounts with respect to a certain cryptocurrency are considered separately. By these details and the previous table, the maximum price is sorted out along with user's email. Then these records are also cleared.