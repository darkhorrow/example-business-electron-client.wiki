# Introduction

The **Users** page of the app displays a table with the main information of the users existing in the database. The following image shows the page appearance.

**This can be accessed exclusively by ADMIN users.**

![Users Page](images/users.png)


# Add Users

When selecting a row from the table and clicking on the *Add user* button from the toolbar, a modal component with the information of the user that can be filled is displayed, as shown below.

If the action is successful, the page reloads itself and, therefore, reflects the new price reduction (and other changes made by other users, if proceeds). In other case, the modal is closed and an alert with the error message is displayed. This applies to every action in each page.

For the possible error messages to be displayed, refer to [the users section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/Users).

![Users Page Add User](images/add-price-reduction.png)

# Remove Users

When selecting a row from the table and clicking on the *Remove users* button from the toolbar, a modal component to confirm the deletion is displayed, as shown below.

For the possible error messages to be displayed, refer to [the users section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/Users).

![Users Page Remove User](images/remove-user.png)

---

**Note**:

At least a single admin must exist in the system, so deletion will be forbidden with the last one. However, the API permits self-deletion.

---