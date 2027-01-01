# Project Title: SPCE


## Description
SPCE is a React,typescript-based application. This project leverages a proxy server and a JSON file to simulate a backend for development and testing purposes.

### Scripts
To run the project, you will need to execute the following commands in separate terminals (the last 2 are temporary and won't be required in future versions):

- ### `npm start`
  
  This command starts the React application in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

- **Proxy Server**:
   ### `npm start`
  
  This command runs the proxy server defined in `server.js`, allowing you to handle API requests for TLE data during development.

- **JSON Server**:
  ### `json-server --watch db.json --port 3005`
  
  This command starts a JSON server that watches the `db.json` file for changes and serves it on port 3005. This simulates a database for this application.

## GitHub Pages

The frontend is published at [https://manish9701.github.io/SPCE/](https://manish9701.github.io/SPCE/). GitHub Pages only hosts static files; the app's API calls currently point to `localhost:3001` and `localhost:3005`, so API-driven features need those services hosted separately and their URLs updated before they can work online.



## MORE ABOUT PROJECT

### Application 
https://github.com/user-attachments/assets/81041460-7676-4331-882d-57207782ff40

### Figma Presentation
https://www.figma.com/deck/VMMPyiIltyRo6oYj9wHi1q/Untitled?node-id=1-25&t=REk2EOBMpKJH5OuP-1

### Figma file
https://www.figma.com/design/RqXFYgo7kRtxpsxS74zbNB/SPCE?node-id=1787-930&t=BmWEQEPL7g6YPGVQ-1
