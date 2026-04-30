# System Overview

## Overview
The **Restaurant Budget and Profit Optimization System (RBO)** is a web-based platform designed to help restaurant owners and managers make smarter financial and operational decisions. 

Small and medium-sized restaurants often rely on intuition or spreadsheets to manage pricing, purchasing, and staffing, which can lead to inefficient spending, food waste, and reduced profit margins. RBO addresses these challenges by providing a centralized system for analyzing and optimizing restaurant operations.

---

## Key Capabilities
- Upload or manually enter restaurant data  
- Track ingredient costs and analyze menu profitability  
- Generate pricing recommendations based on target profit  
- Visualize customer demand trends over time  
- Save, reload, and manage past analyses  
- Download analysis results  

---

## How the System Works

Through an intuitive interface, users can either upload CSV files or manually enter data related to menu items, ingredients, and customer trends. The system processes this data and generates analytics such as profit margins, pricing recommendations, and demand trends. Results are displayed in a dynamic dashboard, and users can save, reload, or manage past analyses when logged in.

By combining cost tracking, data analysis, and optimization techniques in one platform, RBO enables restaurant managers to:
- Identify inefficiencies  
- Reduce food waste  
- Improve pricing strategies  
- Maximize profitability  

---

## System Architecture
Below is a high-level overview of the system architecture:

<img width="321" height="294" alt="Screenshot 2026-03-24 at 2 01 52 PM" src="https://github.com/user-attachments/assets/9d41d5cf-5899-45ea-81c7-8b21c34094c2" />

---

## Data Flow
The diagram below illustrates how data moves through the system:

<img width="192" height="482" alt="Screenshot 2026-03-24 at 2 02 12 PM" src="https://github.com/user-attachments/assets/4cf6a812-93e2-46c5-82b6-a9b05e06d447" />

---

## Summary
The goal of the Restaurant Budget and Profit Optimization System is to make advanced financial insights accessible and actionable for restaurant owners. By transforming raw operational data into meaningful recommendations, the system helps users run their restaurants more efficiently and confidently.

---

## Related Feature Issues

- [Feature 1: User Account](https://github.com/EternalW0lf/CS321-Group/issues/1)
- [Feature 2: Menu Profit Optimization](https://github.com/EternalW0lf/CS321-Group/issues/3)
- [Feature 3: Interactive Dashboard](https://github.com/EternalW0lf/CS321-Group/issues/2)
- [Feature 4: Data Parser](https://github.com/EternalW0lf/CS321-Group/issues/4)
- [Feature 5: Analysis History & Export](https://github.com/EternalW0lf/CS321-Group/issues/17)
- [Feature 6: Analysis History & Export](#17)

---

## Challenges

During Sprint 1, the main challenge was designing a user interface that matched the storyboard without implementing backend logic. The team needed to decide how to represent features like menu optimization, dashboard insights, and user accounts in a simple but realistic way for the MVP. Additionally, organizing GitHub issues, assigning responsibilities, and maintaining a clear sprint timeline required coordination among team members. During Sprint 2, additional challenges included integrating manual data entry with CSV-based processing, ensuring consistent data validation across multiple input methods, and managing persistent data storage using localStorage for user sessions and analysis history.

---

## Implementation Summary

The MVP was implemented using HTML, CSS, and JavaScript to demonstrate the user interface and workflow of the Restaurant Budget Optimizer. The `index.html` file provides the main data input interface, `results.html` displays the optimization results with tabbed sections, and `login.html` and `signup.html` where the user can sign up/log in to save past analyses. Styling is handled in `style.css`, while `script.js` manages navigation, input validation, data processing (CSV and manual input), analysis calculations, and user session and history management using localStorage.