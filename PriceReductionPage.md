# Introduction

The **Price Reductions** page of the app displays a table with the main information of the price reductions existing in the database. The following image shows the page appearance.

![Price Reductions Page](images/price-reductions.png)


# Add Price Reductions

When selecting a row from the table and clicking on the *Add price reduction* button from the toolbar, a modal component with the information of the price reduction that can be filled is displayed, as shown below.

If the action is successful, the page reloads itself and, therefore, reflects the new price reduction (and other changes made by other users, if proceeds). In other case, the modal is closed and an alert with the error message is displayed. This applies to every action in each page.

For the possible error messages to be displayed, refer to [the price reductions section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/PriceReductions).

![Price Reductions Page Add Reduction](images/add-price-reduction.png)

# Edit Price Reductions

When selecting a row from the table and clicking on the *Edit price reduction* button from the toolbar, a modal component similar to the creation modal is displayed, as shown below. The inputs are filled with the current data of the price reduction.

For the possible error messages to be displayed, refer to [the price reductions section of the API Wiki](https://github.com/darkhorrow/example-business-java-api/wiki/PriceReductions).

![Price Reductions Page Edit Reduction](images/edit-price-reduction.png)

---

**Note**:

Keep in mind that if you modify the associated item, the previous reduction owner will loose it. In other words, the price reductions are unique. If you want to have the same price reduction for two different items, you need two price reductions.

---
