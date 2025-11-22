# From the Other Side

A platform for sharing and reading paranormal sightings and ghostly encounters. Share your spooky experiences and explore the stories of others who have encountered the supernatural.

## Features

- **Browse Sightings**: Read through a collection of paranormal encounters shared by the community
- **Submit Sightings**: Share your own ghostly experiences with location, date, and detailed descriptions
- **Modern UI**: Clean, atmospheric interface designed for an immersive reading experience
- **Input Sanitization**: Secure handling of user-submitted content to prevent XSS attacks

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd fromTheOtherSide
```

2. Install dependencies:
```bash
npm install
```

## Usage

Start the server:
```bash
npm start
```

The application will be available at `http://localhost:8000`

### Pages

- **Home** (`/`): Landing page with site introduction
- **Read** (`/sightings.html`): Browse all submitted paranormal sightings
- **Upload** (`/upload-sighting.html`): Submit your own ghostly encounter

## API Endpoints

### GET `/api`
Retrieves all sightings in JSON format.

**Response:**
```json
[
  {
    "uuid": "a9f1c6e5-9383-4d12-b28d-734c9370f861",
    "location": "Exeter, UK",
    "timeStamp": "7 Jan 2025 at 09:30",
    "title": "The Phantom Warning",
    "text": "I was drifting through town..."
  }
]
```

### POST `/api`
Submits a new sighting.

**Request Body:**
```json
{
  "title": "Your Sighting Title",
  "text": "Your detailed encounter...",
  "location": "City, Country",
  "timeStamp": "Formatted date string"
}
```

**Response:**
- `201 Created`: Sighting successfully added
- `400 Bad Request`: Invalid input or error processing request

## Project Structure

```
fromTheOtherSide/
├── data/
│   └── data.json          # JSON storage for sightings
├── handlers/
│   └── routeHandlers.js   # GET and POST request handlers
├── public/
│   ├── index.html         # Home page
│   ├── index.css          # Stylesheet
│   ├── index.js           # Client-side JavaScript
│   ├── sightings.html     # Browse sightings page
│   ├── upload-sighting.html  # Submit sighting form
│   ├── upload-sighting.js    # Form submission handler
│   ├── 404.html           # Error page
│   └── images/            # Static images
├── utils/
│   ├── addNewSighting.js  # Add sighting to data store
│   ├── getData.js         # Read sightings from data store
│   ├── getContentType.js  # MIME type detection
│   ├── parseJSONBody.js   # Parse incoming JSON requests
│   ├── sanitizeInput.js   # Sanitize user input
│   ├── sendResponse.js    # HTTP response utility
│   └── serveStatic.js     # Static file server
└── server.js              # Main server file
```

## Technologies

- **Node.js**: Server runtime
- **Native HTTP Module**: Built-in HTTP server (no framework dependencies)
- **sanitize-html**: Input sanitization library
- **Vanilla JavaScript**: Client-side functionality
- **HTML/CSS**: Frontend interface

## Author

Tom Chant

## License

ISC

