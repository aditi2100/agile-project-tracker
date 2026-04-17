# Agile Project Tracker

## Project Features
- Track your projects and tasks efficiently.
- Collaborative features for team management.
- Real-time updates and notifications.
- Customizable Kanban boards.
- Time tracking and reporting.

## Tech Stack
- **Frontend**: React, Redux, CSS
- **Backend**: Node.js, Express
- **Database**: MongoDB
- **Deployment**: Heroku

## Installation Instructions
1. Clone the repository:  
   `git clone https://github.com/aditi2100/agile-project-tracker.git`
2. Navigate to the project directory:  
   `cd agile-project-tracker`
3. Install dependencies:  
   `npm install`
4. Start the server:  
   `npm start`

## API Documentation
### Endpoints
- `GET /api/projects` - Retrieve all projects  
- `POST /api/projects` - Create a new project  
- `GET /api/projects/:id` - Retrieve a specific project  
- `PUT /api/projects/:id` - Update a project  
- `DELETE /api/projects/:id` - Delete a project  

### Example Request
```bash
curl -X GET http://localhost:5000/api/projects
```

## Data Models
### Project
- **id**: String
- **title**: String
- **description**: String
- **status**: String (e.g., 'active', 'completed')
- **createdAt**: Date

## Usage Examples
- To create a new project, send a POST request with the required data.
- To fetch existing projects, use the GET endpoint described above.

## Deployment Guide
1. Set up your Heroku account.
2. Create a new Heroku app:  
   `heroku create your-app-name`
3. Push to Heroku:  
   `git push heroku main`
4. Visit the deployed app:  
   `heroku open`

## License
This project is licensed under the MIT License.