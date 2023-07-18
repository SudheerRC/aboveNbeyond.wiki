## Iteration - 1:
**Goal for iteration - 1:** The app will implement all user stories mentioned with priorities 1 and 2 with local database and it's script generated through visual studio.

**Completed items after iteration - 1:**

* Login and registration into the application
* Add/create a store for the user
* Displays all the stores for that user
* Add product to a store
* Add vendors to a store
* Add managers to a store
* To display the products of that store/store's inventory

**Testing for iteration - 1:** Since this is completely based on UI, we have tested manually all the above mentioned working features rigorously manually.

**Exe File Link for iteration -1:**
https://drive.google.com/file/d/1oZspk19_I-t03IjwtenLoUoaEp83mbt0/view?usp=drive_link

## Iteration - 2:
**Goal for iteration - 2:**

* We will work on implementing drop down menus for the navigation bars for consistency.
* Will work on implementing orders using information of the stores inventory availability.
* Will be working on implementing highlights panel with multiple sub blocks to display common information of the application.
* We will work on user stories with priority 3 and 4. The link for the user stories is in home page

**Completed items after iteration - 2:**
* Search inventory based on product criteria and view the product details.
* View user information after logging in
* Search on main dashboard(Global Search) based on product's name, store's name, vendor's name
* One can click on the global search result and view/edit the respective product or vendor. Clicking on a store will take you to the store's home page.
* Owner/Manager can place an order for products in a store based on store's inventory.
* Owner/Manager can receive an order for orders placed and modify the inventory.

**Exe File Link for iteration -2:**
https://drive.google.com/file/d/1_QAl6hRAK5kX4Yvcto7oo9kg2wtysieS/view?usp=sharing

**Testing for iteration - 2:**
Since this is completely based on UI, we have tested manually all the above mentioned working features rigorously manually. All the forms were tested for their ability to interact, and expected functionality of the buttons present in them. Rendering of data to and from the database to forms and list views/ data grid views has also been tested manually. The flow of the application has also been tested manually and its working as expected.

**Bug unable to fix in this iteration:**
The list views seem to be rendering in all the windows platforms as desired but there seems to be a resolution mismatch for mac devices that run the exe file through vlab.

## Iteration - 3:
**Goal for iteration - 3:**
* Implement to delete stores for a user.
* Implement to remove a product from store.
* Implement editing details of a product from store.
* Implement Sales feature for a store and update inventory based on sale.

**Completed items after iteration - 3:**
* User can delete the store's inventory item after searching for that product.
* Owner can delete their store when they no longer need it.
* User can view all the sales that occurred recently.
* User can view the detailed information of a sale by selecting a sale from the list of sales.
* User can view the sales and their details based on a date range.
* User can give the value for minimum quantity of any product that must be present in a store while adding product to store.
* Based on the default product's quantity value present and the product's quantity available at that time, one can place order for more products by just clicking some buttons.

### **Important Notes on Flow of the Application:**
* Add Product and Add vendor in the main dashboard - 
These are for users to add products or vendors to the global database, so that they can be used by any user to them to their stores.

* Add Vendor and Product to a store -
This feature lets users to add vendors to their stores. These vendors will be the ones that would serve products to the store.

Once a vendor is added to the store, user can now specify which products this vendors sells to them. This will now be added to their inventory. Here they can mention the quantity if they already have some in their store or start at 0.

At this point the user can now place an order to any vendor from the list of the vendors that they have added to their store. This is so they can continue their business going forward and keep adding stock to their inventory by placing more and more orders.

* Sales feature - 
Ideally this app will sync with the sales data from the local register of a store time to time. This will happen in the future.

To simulate this, we have added few sales data to one store - "Skyline View Shopette" of user with user email - "test123@gmail.com". Please refer to this to have an idea of how this feature would integrate with the app.

**Test report for iteration - 3:**
Since this is completely based on UI, we have tested manually all the above mentioned working features rigorously. All the forms were tested for their ability to interact, and expected functionality of the buttons present in them. Rendering of data to and from the database to forms and list views/ data grid views has also been tested manually. The flow of the application has also been tested manually and its working as expected.

All the model classes of the project has been tested using Nunit testing for creating objects, setting and getting the values of variables appropriately.

**Exe File Link for iteration - 3:**
https://drive.google.com/file/d/1z9XOKTlrcT_vYZAflwusemdmzR11oUsF/view?usp=sharing

**Future Scope of this Application:**

* Will work on integrating this desktop application for Android and IOS devices.
* Will work on integrating the application with the current register software available in local stores.
* Will work on updating the sales for physical register to the application for every given time period.
* Will work on integrating the barcode scanner with the application.