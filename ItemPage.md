# Introduction

The **Items** page of the app displays a table with the main information of the items existing in the database. The following image shows the page when an admin logs in.

![Items Page ADMIN](images/items.png)

The difference between users and admins in this page is present in the toolbar over the table,changing the visibility of the *Remove item* action button.

![Items Page Toolbar Admin](images/items-toolbar.png)

<p align="center">VS</p>

![Items Page Toolbar User](images/items-toolbar-user.png)

Another feature to highlight is the filtering that can be done by *Item State*.

# Items Details

When selecting a row from the table and clicking on the *Details of item* button from the toolbar, a modal component with the full information of the item is displayed, as shown below.

![Items Page Details Item](images/item-details.png)

# Add Items

When selecting a row from the table and clicking on the *Add item* button from the toolbar, a modal component with the information of the item that can be filled is displayed, as shown below.

If the action is successful, the page reloads itself and, therefore, reflects the new item (and other changes made by other users, if proceeds). In other case, the modal is closed and an alert with the error message is displayed. This applies to every action in each page.

For the possible error messages to be displayed, refer to [the items section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/Items).

![Items Page Add Item](images/add-item.png)

# Deactivate Items

When selecting a row from the table and clicking on the *Deactivate item* button from the toolbar, a modal component with an input to introduce the deactivation reason is displayed, as shown below.

For the possible error messages to be displayed, refer to [the deactivation section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/DeactivationReasons).

![Items Page Deactivate Item](images/deactivate-item.png)

# Edit Items

When selecting a row from the table and clicking on the *Edit item* button from the toolbar, a modal component similar to the creation modal is displayed, as shown below. The inputs are filled with the current data of the item and the suppliers assigned to the item are checked and disabled (because at the moment, the API does not support removing suppliers).

For the possible error messages to be displayed, refer to [the items section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/Items).

![Items Page Edit Item](images/edit-item.png)

---

**Note**:

A DISCONTINUED item cannot be edited if the if the user´s role is not ADMIN.

---

# Remove items

When selecting a row from the table and clicking on the *Remove item* button from the toolbar, a modal component to confirm the deletion is displayed, as shown below.

For the possible error messages to be displayed, refer to [the items section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/Items).

![Items Page Remove Item](images/remove-item.png)
