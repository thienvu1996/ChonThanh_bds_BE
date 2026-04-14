# ChonThanh Real Estate Backend

Backend system for the ChonThanh BĐS project, built with Node.js, Express, and MongoDB.

## Tech Stack
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (Mongoose)
- **Environment**: dotenv

## Prerequisites
- Node.js (v18+)
- MongoDB (Local or Atlas)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/thienvu1996/ChonThanh_bds_BE.git
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root directory:
   ```env
   PORT=3001
   MONGODB_URI=your_mongodb_connection_string
   ```

## Running the app

- Development mode (with nodemon):
  ```bash
  npm run dev
  ```
- Production mode:
  ```bash
  npm start
  ```

## API Documentation

### Properties
- `GET /properties`: List all properties.
- `GET /properties/:id`: Get property details.
- `POST /properties`: Create a new property.
- `PUT /properties/:id`: Update an existing property.
- `DELETE /properties/:id`: Remove a property.

### Settings
- `GET /settings`: Retrieve site settings.
- `PUT /settings`: Update site settings.

## License
ISC