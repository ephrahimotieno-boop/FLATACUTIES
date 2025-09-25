# Flatacuties

Flatacuties is a simple web application that lets users vote for the cutest animal character! You can view a list of adorable characters, vote for your favorite, reset votes, and even add new characters to the list.

## Features

- View a list of animal characters with images
- Vote for your favorite character
- Reset votes for any character
- Add new characters with a name and image URL

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) installed
- [json-server](https://github.com/typicode/json-server) installed globally

### Setup

1. **Clone or download this repository.**

2. **Install `json-server` if you haven't already:**
   ```sh
   npm install -g json-server

###   Start the backend server:
   json-server --watch db.json
   This will start a server at http://localhost:3000.

Open index.html in your browser.

### Project Structure
index.html - Main HTML file
style.css - Styles for the app
script.js - JavaScript logic for fetching, displaying, voting, and adding characters
db.json - Mock database for characters (used by json-server)
README.md - Project documentation
### Usage
Click on a character's name to view details and vote.
Click "Vote 👍" to increase the vote count.
Click "Reset Votes" to set the vote count back to zero.
Use the "Add New Character" form to add more cute animals!
### License
This project is for educational purposes.