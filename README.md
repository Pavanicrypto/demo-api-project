🧪 Testing the API with Postman & JSON
You can run this Spring Boot application locally and interact with it using Postman or any REST client. Here's how:
✅ Steps to Test
- Start the Spring Boot Application
- The app will run on http://localhost:8080 by default.
- Open Postman and Create Requests
- Set the request type (GET, POST, PUT, DELETE)
- Use the appropriate endpoint (e.g., http://localhost:8080/api/items)
- For POST/PUT, use raw body and select JSON format
📥 Sample JSON Payload{
  "title": "Learn Spring Boot",
  "description": "Build a REST API project",
  "status": "In Progress"
}
📋 Example Use CaseYou can paste the above JSON into Postman’s body section to create a new challenge or task. The API will respond with the saved object and assign it an ID. You can then:- GET all challenges: GET /api/challenges
- POST a new challenge: POST /api/challenges
- PUT to update: PUT /api/challenges/{id}
- DELETE a challenge: DELETE /api/challenges/{id}
This setup is perfect for tracking tasks, learning goals, or coding challenges — making it a great personal productivity tool as well.
you can reach out to me if there is any queries so i can enhance my skills and contribute to other projects.
