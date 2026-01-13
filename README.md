# Secrets Project

A simple Express.js web application that displays random secrets and their authors fetched from the Secrets API. This project demonstrates how to build a full-stack application with server-side rendering and external API integration.

## Features

- Displays random secrets from users
- Shows the username of the person who shared the secret
- Clean and responsive user interface
- Server-side rendering with EJS templates
- Static file serving for CSS and images
- Error handling for API requests

## Technologies Used

- **Node.js**: JavaScript runtime
- **Express.js**: Web framework
- **Axios**: HTTP client for API requests
- **EJS**: Embedded JavaScript templating engine

## Prerequisites

- Node.js installed on your machine
- npm (Node Package Manager)
- Internet connection to access the Secrets API

## Installation

1. Navigate to the project directory:
   ```bash
   cd "2. Back-End/5.6 Secrets Project"
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Running the Application

### Using Node:
```bash
node index.js
```

### Using Nodemon (for development):
```bash
nodemon index.js
```

The server will start on `http://localhost:3000`

## How It Works

1. When a user visits the home page (`/`), the server makes a GET request to the Secrets API
2. The API returns a random secret along with the username of who posted it
3. The data is passed to the EJS template and rendered on the page
4. Each page refresh fetches a new random secret

## API Endpoint

The application uses the Secrets API:
- **URL**: `https://secrets-api.appbrewery.com/random`
- **Method**: GET
- **Authentication**: Not required
- **Response**: Returns a random secret with username

## Project Structure

```
5.6 Secrets Project/
├── node_modules/
├── public/
│   ├── images/
│   └── styles/
├── views/
│   └── index.ejs
├── .gitignore
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

## Routes

### Home Page
- **URL**: `/`
- **Method**: GET
- **Description**: Fetches and displays a random secret
- **Template**: `index.ejs`
- **Data Passed**:
  - `secret`: The secret text
  - `user`: The username of the person who shared it

## Dependencies

- **express**: ^4.18.2 - Web framework for Node.js
- **axios**: ^1.4.0 - Promise-based HTTP client
- **ejs**: ^3.1.9 - Template engine for rendering views

## Static Files

The application serves static files from the `public` directory:
- **CSS**: Located in `public/styles/`
- **Images**: Located in `public/images/`

## Error Handling

The application includes error handling for:
- Failed API requests
- Server errors (500 status code)
- Network connectivity issues

If an error occurs, it will be logged to the console and a 500 error page will be displayed.

## Development Tips

- Use `nodemon` for automatic server restart during development
- Static files are automatically served from the `public` folder
- The EJS template receives `secret` and `user` variables for rendering

## Troubleshooting

### Server Won't Start
- Check if port 3000 is already in use
- Ensure all dependencies are installed (`npm install`)

### No Secrets Displayed
- Check your internet connection
- Verify the Secrets API is accessible
- Check the console for error messages

### Static Files Not Loading
- Ensure the `public` folder exists
- Verify the correct path structure for CSS and images
- Check that `express.static` middleware is configured

## Future Enhancements

Possible improvements to consider:
- Add a "Get New Secret" button without page refresh (AJAX)
- Display multiple secrets in a gallery
- Add filtering by embarrassment score
- Implement user authentication to submit secrets
- Add animations and transitions
- Create a favorites feature
- Add social sharing capabilities

## License

ISC

## Author

Created as part of a web development course project.
