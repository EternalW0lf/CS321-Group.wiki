## Contributions and Design Decisions

### Manav Mam

- Implemented CSV parsing for menu, ingredient, and customer data
- Built core profit optimization logic
- Created dynamic results dashboard
- Developed customer trends visualization
- Added CSV validation and format guidance
- Implemented user authentication (login/signup)
- Developed analysis history feature (save/reload per user)

### Yousef Web
- Implemented manual data entry for menu items, ingredients, and customer data
- Developed dynamic form inputs (add/remove rows)
- Integrated manual input with the existing analysis methods
- Ensured compatibility between manual data and CSV-based processing
- Improved user flexibility by supporting both CSV and manual input methods


### Design Decisions

- CSV input was chosen for flexibility and real-world usability
- LocalStorage used to pass data between pages without backend
- Trends aggregated by month for clarity
- Dynamic UI generation supports any number of menu items