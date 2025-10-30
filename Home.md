Welcome to the Menza Admin wiki!

# Kitchen Staff Desktop Application

## Purpose
The purpose of the application is to provide kitchen staff with a simple and clear interface for managing daily and weekly orders, adding new dishes, and creating and printing menus. The system enables quick filtering, searching, and reviewing of aggregated orders.

## Target Group
- Kitchen staff
- Order processing personnel
- Management

## Main Functions
3.1 Daily Aggregated Order List
- The system displays all aggregated orders for the selected day.
- Each dish shows the total quantity ordered.
- Lists can be filtered by day or dish.

## 3.2 Adding New Dishes
- Add new dishes to the database.
- Recorded data: name, description, price, image (optional).
- The newly added dish automatically becomes available when creating the weekly menu and daily summaries.

## 3.3 Weekly Menu Creation
- User interface for editing the weekly menu, divided by days.
- Dropdown lists for selecting dishes.
- “Save” button to store the weekly menu in the database.

## 3.4 Simple Search/Filter
- Search by specific day or dish.
- Filtering options: daily breakdown, dish name.

## 3.5 Printable Daily Summary List
- Generate a PDF summary of daily aggregated orders.
- The PDF includes every dish and its corresponding quantity.
- Option to print or save the PDF.

## Non-Functional Requirements
### Platform: Windows desktop application (.NET WPF).
### User Interface: Clear, easy to use, with up-to-date statuses.
### Performance: Daily and weekly data should load quickly; PDF generation should take less than 5 seconds.
### Data Security: The system ensures data integrity and allows access only to authorized users.
