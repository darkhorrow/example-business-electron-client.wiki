# Introduction

The **Suppliers** page of the app displays a table with the main information of the suppliers existing in the database. The following image shows the page appearance.

![Suppliers Page](images/suppliers.png)


# Add Suppliers

When selecting a row from the table and clicking on the *Add supplier* button from the toolbar, a modal component with the information of the supplier that can be filled is displayed, as shown below.

If the action is successful, the page reloads itself and, therefore, reflects the new supplier (and other changes made by other users, if proceeds). In other case, the modal is closed and an alert with the error message is displayed. This applies to every action in each page.

For the possible error messages to be displayed, refer to [the suppliers section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/Suppliers).

![Suppliers Page Add Supplier](images/add-supplier.png)

# Edit Suppliers

When selecting a row from the table and clicking on the *Edit supplier* button from the toolbar, a modal component similar to the creation modal is displayed, as shown below. The inputs are filled with the current data of the supplier.

For the possible error messages to be displayed, refer to [the suppliers section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/Suppliers).

![Suppliers Page Edit Supplier](images/edit-supplier.png)
