# API Calls and Client Side Rendering

The goal of this assignment was to transition from server-side rendering (Thymeleaf) to Client-Side Rendering (CSR).

## TEAM MEMBERS:

Lamiaa Sahtout -implemented deals page
Marwah Al-Aswadi - implemented profile page
Wajihah Kainat - implemented Admin Dashboard page
STEPS:

Add @beans in main file
`@Bean`
`public CorsFilter corsFilter() {`
   `UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();`
   `CorsConfiguration config = new CorsConfiguration();`
   
   `// Allow Live Server on port 5500`
   `config.setAllowCredentials(true);`
   `config.addAllowedOrigin("http://localhost:5173"); // Your Vue App`
   `config.addAllowedOrigin("http://127.0.0.1:5501"); //make sure the port matches your live server port`
   `config.addAllowedOrigin("http://localhost:5501");`
   `config.addAllowedHeader("*");`
   `config.addAllowedMethod("*");`
   
   `source.registerCorsConfiguration("/**", config);`
   `return new CorsFilter(source);`
`}`
We created a Folder LAB7 - FRONTEND on the high-level and placed HTML, CSS, and JS files in it. The frontend files are hosted independently using a Live Server on port 5501, while the backend runs on port 8080
Used RestControllers for restAPI and Used GraphqlControllers for graphQL API.
Updated schemas accordingly
# Example:

API Integration (AJAX) We implemented a dashboard view that retrieves data using two different protocols:

## REST API: Used to fetch the list of "Recent Deals" and update the "Total Deals" stat card.

## GraphQL API: Used for "User Management" to fetch user names and emails via the /graphql endpoint.

## Note: Implemented a global CorsFilter bean in the Spring Boot main class to allow traffic from ports 5501 (Live Server) and 5173 (Vue).

<img width="1836" height="932" alt="image" src="https://github.com/user-attachments/assets/11482bfd-de15-4671-8d36-12df77f5b928" />
