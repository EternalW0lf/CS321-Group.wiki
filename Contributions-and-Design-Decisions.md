## Contributions and Design Decisions

### Manav Mam

- Implemented CSV parsing for menu, ingredient, and customer data
- Built core profit optimization logic
- Created dynamic results dashboard
- Developed customer trends visualization
- Added CSV validation and format guidance
- Implemented user authentication (login/signup)
- Developed analysis history feature (save/reload per user)

### Yousef Alhuraibi

- Implemented manual data entry for menu items, ingredients, and customer data
- Developed dynamic form inputs (add/remove rows)
- Integrated manual input with the existing analysis methods
- Ensured compatibility between manual data and CSV-based processing
- Improved user flexibility by supporting both CSV and manual input methods

### Prashiddha Subedi

- Added “Clear All” functionality to reset manual input fields and uploaded file selections
- Added “Load Sample Data” functionality for quick testing and demo use
- Improved the upload page workflow by making it easier to restart or test an analysis


### Roshan Kunwar

- Implemented file removal for individual uploaded CSVs
- Added result download functionality
- Added profit evaluation indicators (e.g., low/high profit feedback)
- Strengthened CSV format validation and input constraints
- Added ability to name analyses
- Implemented detailed result feedback for each menu item
- Added ingredient breakdown display in results dashboard
- Improved user experience with clearer output explanations

### Brian Mach
- Fixed analysis history saving bug (ensured proper function call)
- Implemented sorting of past analyses (newest to oldest)
- Added ability to delete saved analyses from history
- Contributed to system design discussions and data handling decisions


### Design Decisions

- CSV input was chosen for flexibility and real-world usability
- Manual data entry was added to support users without prepared datasets
- LocalStorage was used to persist user sessions and analysis history without a backend
- Trends were aggregated by month for clarity and simplicity
- Dynamic UI generation supports any number of menu items and inputs
- Input validation ensures correct CSV formatting and reduces user errors
- History management (save, sort, delete) improves usability and data organization