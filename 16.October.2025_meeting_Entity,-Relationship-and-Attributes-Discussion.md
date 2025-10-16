Quick recap
The team met to discuss their auction website project, focusing on database design and task allocation, including the creation of an ER diagram and key database elements. They explored various aspects of the auction functionality, including user roles, auction and bid processes, and essential attributes for different entities like users, items, and categories. The team agreed to review all entities individually before their next meeting on Sunday, with plans to discuss entity relationships and finalize the database design.

Next steps
[All team members to research and understand the relationships between entities .](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd35bf-aacc-11f0-a6d3-82bec6c1612f)
[All team members to identify primary keys and foreign keys for each entity.](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd3c31-aacc-11f0-aa53-82bec6c1612f)
[All team members to create their own draft ER diagram before the next meeting.](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd3fc3-aacc-11f0-9398-82bec6c1612f)
[Caroline to send the meeting link for Sunday's meeting in the group chat.](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd42b8-aacc-11f0-a9cb-82bec6c1612f)
[Caroline to share the AI-generated meeting notes with the team.](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd45db-aacc-11f0-a1bd-82bec6c1612f)
[Leo to share his handwritten notes/ChatGPT summary with the team.](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd48be-aacc-11f0-bb72-82bec6c1612f)
[All team members to attend the next meeting on Sunday at 3:30 PM for 2-3 hours.](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd4b83-aacc-11f0-ab74-82bec6c1612f)
[All team members to meet in person next Monday or Tuesday to finalize the ER diagram.](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd4e17-aacc-11f0-9635-82bec6c1612f)
[All team members to prepare for submission by Wednesday/Thursday of next week.](https://us02tasks.zoom.us/?meetingId=qsioiqkETai8Yoh8uQ3P%2FQ%3D%3D&stepId=1ffd50ac-aacc-11f0-a76d-82bec6c1612f)


Summary
Auction Website Database Planning Meeting
The team discussed their auction website project, focusing on database design and task allocation. They agreed to create an ER diagram and decided on key database elements like users and auction items. Caroline proposed a plan to meet in person next week, with potential follow-up meetings on Saturday and Sunday. The team agreed to use an AI companion to take meeting notes and share them after the call. They also discussed the need to determine specific auction categories and data requirements, though they left this for future discussion.

Auction Website Design Discussion
The team discussed the key components of an auction website, including users, items, bids, and auctions. They clarified that users can have multiple roles (buyer, seller, or neither) and agreed that roles should not be included as a separate entity. Caroline expressed confusion about the need for roles, and Leo suggested that eBay's registration process could be a reference for their design. The team also discussed the need for starting price, reserve price, and end date for auctions.

Database Design and Entity Attributes
The team discussed database design, focusing on entities and their attributes. They agreed on five main entities: users, items, auction, bid, and category. For the user entity, they identified key attributes including user ID, name, email, password, phone number, home address, birthday, role, and rating. They also discussed the importance of showing primary keys and foreign keys in their ER diagram. The team decided to move forward with discussing what's included in each entity and deciding which ones can be primary keys or foreign keys.

Item Entity Attributes Discussion
The team discussed the attributes for an item entity, including item ID, title, description, seller ID, category ID, upload time, start auction time, end auction time, status, image, and condition. They agreed to store images as URLs in the database and decided to focus on essential attributes first, with the possibility of adding more later. Caroline suggested using "inspired," "sold," and "active" instead of auction time for the status.

Auction vs Bid Process Clarification
The team discussed the differences between auction and bid processes, with Caroline explaining that auctions track seller actions while bids track buyer actions. They clarified that one auction can have multiple bids but only one item, and each bid is recorded in the bid table while auction details are stored in the auction table. The team agreed to move forward with implementing the auction functionality after confirming they understood the key attributes including auction ID, item ID, and seller ID.

Auction Data Attributes Discussion
The team discussed auction data attributes, focusing on defining start price, end price, current highest price, and time-related elements. They agreed that while time remaining could be useful for user experience, it wasn't necessary as an attribute, and decided to keep end time as the primary time marker. Jiayu suggested keeping all bid prices, and the team concluded that this would be a good approach for the auction functionality.

Bidding System Field Requirements
The team discussed the required fields for a bidding system, agreeing on five key identifiers: Bid ID, Auction ID, Buyer ID, Bid time, and Bid price. They clarified that sellers cannot withdraw bids, but buyers cannot withdraw bids once placed. The group debated whether to include payment status, with Jiayu suggesting it could belong to either the user or auction entity, while Leo and Caroline leaned towards keeping it simple by not including it. Mekial proposed adding account balance to prevent users from bidding more than they have, but Caroline and Leo agreed this would be too intrusive.

Category Attributes and Entity Relationships
The team discussed the attributes of categories and items, agreeing on category ID, item ID, and name as key attributes. They decided to focus on critical functions first and add more features later. The group planned to research entity relationships and reconvene on Sunday afternoon to discuss their findings and thoughts on the relationships between entities.

ER Diagram Review Planning Meeting
The team agreed to review all entities and draw ER diagrams individually before their next meeting on Sunday at 3:30 PM for 2 hours. Caroline emphasized the importance of understanding relationships between entities and identifying primary and foreign keys. Leo offered to share handwritten notes and a visual summary generated by ChatGPT. The group decided to share meeting notes in the group chat, and Caroline committed to sending the meeting link.