# Project Structure

This project has a strong distinction between the front-end and the backend.

## panda-pos

This folder contains all front-end components of the project. This means that the actual css, html, and javascript used to render the pages that the user sees is in this folder.

### Customer Facing Screens
* Customer View (CustomerView)
* Menu Board (MenuBoardView)
* Reviews (ReviewsPage)

### Manager Facing Screens
* Price and Inventory Editor (EditPrice_Inventory_MenuView)
* Emplyee Management (EmployeeManagement)
* Manager View (ManagerView)
* Reports (ReportsView)

### Cashier Facing Screen
* Cashier View (CashierView)

## express_backend

This folder contains the server code, along with the APIs we developed to enable the functionality of the application.