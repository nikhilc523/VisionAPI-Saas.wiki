# Explanation

## Overview
This project is a Node.js application that leverages the Google Cloud Vision API to perform label detection on uploaded images. Users can upload an image file, and the application returns relevant labels identified in the image. The architecture consists of a simple front-end for file uploads and a back-end server that processes the image using the Vision API.

## Technologies Used

### Node.js: 
JavaScript runtime for building the server.

### Express: 
Web framework for Node.js to handle HTTP requests.

### express-fileupload:
 Middleware for handling file uploads.

### @google-cloud/vision: 
Google Cloud Vision API client for image processing.

### HTML/CSS/JavaScript: 
Front-end technologies for creating the user interface.

## Code Functionality

### Front-End (HTML & JavaScript)
- The front-end consists of an HTML form where users can select an image file to upload. When the "Upload" button is clicked, the application collects the file and sends it to the back-end server using a POST request.
- Upon receiving the response from the server, the application updates the UI to display the labels extracted from the image.

### Back-End (Node.js & Express)
- The back-end is built using Node.js and the Express framework. It includes middleware for handling file uploads and interacts with the Google Cloud Vision API.
- When an image is uploaded, the server processes the file, sending it to the Vision API for label detection. The detected labels are then sent back to the front-end in a JSON format.
- The server is structured to serve the HTML file at the root endpoint and manage the `/upload` endpoint for handling image uploads.
