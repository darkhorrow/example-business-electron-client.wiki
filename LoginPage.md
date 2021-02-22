The **Login** page is the first one that a non-authenticated user visits. As expected, it permits the user to authenticate him/herself. It has the following appearance:

![Login Page](images/login.png)

If the user does not provide the correct user and password, or leaves it empty, an alert is displayed to provide information, based on the error emitted by the API:

![Login Page Error](images/login-fail.png)

If the authentication is successful, it redirects the user to the **Home** page.

---

**Note**:

Keep in mind that the user session lasts for 10 minutes. After that, the next reload or page switching will trigger a redirection to the **Login** page to authenticate again.

---
