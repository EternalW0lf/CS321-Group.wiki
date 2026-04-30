### Notes on Changes

Most changes were identified during Sprint 2 development and testing phases as new usability needs and edge cases emerged (e.g., lack of CSV availability, need for clearer feedback, and improved data management). The team accommodated these changes by incrementally extending the system while maintaining compatibility with the existing architecture, ensuring that new features (manual input, history, validation improvements) integrated cleanly with the original design.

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
  - Added the ability to name analyses for better organization in history
  - Enhanced results dashboard with detailed feedback and ingredient breakdown per menu item

- Implemented customer trends visualization:
  - Aggregated monthly demand  
  - Generated dynamic bar graph  
  - Added trend insight summary  

- Improved UI with CSV format hints and structured upload sections  

- Added manual data entry support:
  - Menu items, ingredients, and customer trends  
  - Dynamic add/remove input rows  
  - Clear all functionality for manual input  

- Added file handling improvements:
  - Ability to remove uploaded CSV files individually  
  - Enforced stricter CSV format validation  

- Added user login and session handling (localStorage)  

- Implemented analysis history features:
  - Save and reload past analyses  
  - Sort analyses (newest to oldest)  
  - Delete saved analyses  

- Added result export functionality (download analysis results)