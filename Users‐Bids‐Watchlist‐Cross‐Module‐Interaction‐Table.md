# Users + Bids + Watchlist – Cross-Module Interaction Table

| Interaction        | Description                                                                 | Who Calls Who                              | Required? |
|--------------------|-----------------------------------------------------------------------------|---------------------------------------------|-----------|
| User → Bids        | “My Bids” page requires retrieving all bids placed by the user.             | User module calls `Bid.getBidsByUser()`     | Yes       |
| User → Bids        | Seller wants to view bids on their auctions (seller dashboard).             | User calls `Bid.getBidsOnMyAuctions()`      | Optional  |
| Bids → User        | Bid validation needs buyer information (userId); prevent self-bidding.      | Bid module calls `User.getUserById()`       | Yes       |
| Bids → User        | Bid history requires displaying buyer username.                             | Bid module calls `User.getUserById()`       | Optional  |
| User → Watchlist   | User adds auction to watchlist.                                             | User module calls `Watchlist.addToWatchlist()` | Yes    |
| User → Watchlist   | User views all watched auctions.                                            | User module calls `Watchlist.getWatchlistByUser()` | Yes |
| User → Watchlist   | User removes auction from watchlist.                                        | User module calls `Watchlist.removeFromWatchlist()` | Yes |
| Watchlist → Auction| Watchlist page requires item/auction details (title, price, endTime, etc.). | Watchlist calls `Auction.getAuctionById()`  | Yes       |
| Bids → Auction     | After a successful bid, auction may need updating: winningBidId / price.    | Bid calls `Auction.updateWinningBid()`      | Optional  |
| Auction → Bids     | Auction detail page needs highest bid and bid list.                         | Auction calls `Bid.getHighestBid()` and `Bid.getBidsByAuctionId()` | Yes |
| Auction → User     | Auction detail/listing pages show seller username.                          | Auction calls `User.getUserById()`          | Optional  |
