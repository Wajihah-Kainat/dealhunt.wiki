# Server Rendenerd Page

## TEAM MEMBERS:

Lamiaa Sahtout- implemented favorites page
Marwah Al-Aswadi - implemented Deals page
Wajihah Kainat - implemented Admin Dashboard page
Based on the Click Prototype from Lab 1, we implement the Admin Dashboard. This view was designed to give administrators a centralized place to monitor all deals, users, and categories. For this, we added:

1. dependencies in pom.xml
2. AdminMvcController
3. Thymeleaf Template (located: src/main/resources/templates/admin/dashboard.html)
4. The following MVC page URLs are available: http://localhost:8080/mvc/favorites?email=demo%40dealhunt.local opens the favorites page for the demo user (email passed as a query parameter), http://localhost:8080/mvc/deals opens the deals list page, and http://localhost:8080/admin opens the admin page.
<img width="1862" height="921" alt="image" src="https://github.com/user-attachments/assets/1553f785-f6f8-406f-8922-488e1ae70db6" />


Controller Implementation (AdminMvcController) We implemented a dedicated controller to handle the server-side logic. The controller is responsible for the /admin/dashboard URL path. It requires the DealService to fetch the list of deals from the database.(business logic) It uses the Spring Model object to pass the list of deals to the Thymeleaf template.

Thymeleaf Template Implementation We used the HTML and CSS from our Lab 1 prototype. We used the th:each attribute to dynamically generate a table row for every deal found in the database. CSS files and dashboard icons were served from src/main/resources/static/.

The goal of this lab is to learn how the server can build a page before sending it to the browser

The ss below show how the data get show on the page vs Database: 
<img width="1866" height="867" alt="image" src="https://github.com/user-attachments/assets/0568e83a-e1ea-4400-a1f3-d4a63c61f38f" />
<img width="1826" height="578" alt="image" src="https://github.com/user-attachments/assets/e6b5149d-183b-4a09-81ce-49a7261c2912" />

