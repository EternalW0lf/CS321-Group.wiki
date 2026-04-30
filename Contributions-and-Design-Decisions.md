## Contributions and Design Decisions

### Work Distribution

The team divided work based on feature areas, with each member taking primary responsibility for specific components of the system while collaborating to ensure integration across features. All members contributed equally to the implementation phase, with each member responsible for approximately 20% of the overall work.

### Manav Mam (20%)

- Implemented CSV parsing for menu, ingredient, and customer data
- Built core profit optimization logic
- Created dynamic results dashboard
- Developed customer trends visualization
- Added CSV validation and format guidance
- Implemented user authentication (login/signup)
- Developed analysis history feature (save/reload per user)

### Yousef Alhuraibi (20%)

- Implemented manual data entry for menu items, ingredients, and customer data
- Developed dynamic form inputs (add/remove rows)
- Integrated manual input with the existing analysis methods
- Ensured compatibility between manual data and CSV-based processing
- Improved user flexibility by supporting both CSV and manual input methods

### Prashiddha Subedi (20%)

- Added “Clear All” functionality to reset manual input fields and uploaded file selections
- Added “Load Sample Data” functionality for quick testing and demo use
- Improved the upload page workflow by making it easier to restart or test an analysis


### Roshan Kunwar (20%)

- Implemented file removal for individual uploaded CSVs
- Added result download functionality
- Added profit evaluation indicators (e.g., low/high profit feedback)
- Strengthened CSV format validation and input constraints
- Added ability to name analyses
- Implemented detailed result feedback for each menu item
- Added ingredient breakdown display in results dashboard
- Improved user experience with clearer output explanations

### Brian Mach (20%)
- Fixed analysis history saving bug (ensured proper function call)
- Implemented sorting of past analyses (newest to oldest)
- Added ability to delete saved analyses from history
- Contributed to system design discussions and data handling decisions

### Collaboration Notes

Although responsibilities were divided by feature, team members collaborated to ensure that components such as manual input, CSV parsing, and analysis logic worked together seamlessly within the system.

### Design Decisions

- CSV input was chosen for flexibility and real-world usability
- Manual data entry was added to support users without prepared datasets
- LocalStorage was used to persist user sessions and analysis history without a backend
- Trends were aggregated by month for clarity and simplicity
- Dynamic UI generation supports any number of menu items and inputs
- Input validation ensures correct CSV formatting and reduces user errors
- History management (save, sort, delete) improves usability and data organization

### Design Diagram Responsibilities

Each team member created their own set of four design diagrams, including:
- Layered Architecture Diagram  
- Conceptual Class Diagram  
- Detailed Class Diagram  
- Sequence Diagram  

These diagrams were developed based on the system’s implementation to ensure consistency between design and code.  

Each diagram set was reviewed and verified by another team member, and approval was documented in the repository to satisfy the verification requirement.

The implementation was tested to ensure that the system runs correctly and remains consistent with the design diagrams.