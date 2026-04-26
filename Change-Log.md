## Change Log – Sprint 2

- Implemented CSV parsing for menu items, ingredients, and customer trend data using Papa Parse
- Added validation to ensure correct CSV format before analysis
- Developed profit optimization logic:
  - Dish cost calculation from ingredient data
  - Profit margin calculation
  - Suggested price based on target profit percentage
  - Total profit per item
- Created a dynamic results page:
  - Menu item tabs generated from uploaded data
  - Overview metrics (total profit, average margin, top item)
  - Item-specific insights
- Implemented customer trends visualization:
  - Aggregated monthly demand
  - Generated dynamic bar graph
  - Added trend insight summary
- Improved UI with CSV format hints and structured upload sections
- Added user login and session handling (localStorage)
  - Implemented analysis history with save and reload functionality