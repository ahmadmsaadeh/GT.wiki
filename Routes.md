# Routes

The application uses the following routes to expose endpoints that interact with the controllers:

## /auth
- POST `/login`: Authenticates user login.
- POST `/signup`: Registers a new user.

## /Weather
- GET `/`: Retrieves weather data based on latitude and longitude.

## /Resources
- GET `/`: Retrieves all resources.
- POST `/`: Adds a new resource.
- GET `/:id`: Retrieves a specific resource by ID.
- DELETE `/:id`: Deletes a resource by ID.
- PATCH `/:id`: Updates a resource by ID.

## /Volunteers
- GET `/`: Retrieves all volunteers.
- POST `/`: Adds a new volunteer.
- GET `/:id`: Retrieves a specific volunteer by ID.
- DELETE `/:id`: Deletes a volunteer by ID.
- PATCH `/:id`: Updates a volunteer by ID.

## /users
- GET `/`: Retrieves all users.
- GET `/:username`: Retrieves a user by username.

## /userroles
- GET `/`: Retrieves all user roles.
- GET `/:id`: Retrieves a user role by ID.
- DELETE `/username/:username`: Deletes a user role by username.
- DELETE `/id/:id`: Deletes a user role by ID.
- PUT `/id/:id`: Updates a user role by ID.
- PUT `/username/:username`: Updates a user role by username.

## /gardenMembership
- GET `/`: Retrieves all garden memberships.
- GET `/:id`: Retrieves a garden membership by ID.
- GET `/user_id/:id`: Retrieves garden memberships by user ID.
- GET `/garden_id/:id`: Retrieves garden memberships by garden ID.
- DELETE `/user_id/:user_id/garden_id/:garden_id`: Deletes a garden membership.
- PUT `/garden_id/:id`: Updates a garden membership's garden ID.
- PUT `/user_id/:id`: Updates a garden membership's user ID.
- POST `/`: Creates a new garden membership.

## /LocalPartnership
- GET `/LocalPartnerships`: Retrieves all local partnerships.
- GET `/PartnershipById`: Retrieves a partnership by ID.
- POST `/AddPartnership`: Adds a new partnership.
- POST `/DeletePartnership`: Deletes a partnership.
- POST `/UpdatePartnership`: Updates a partnership.

## /KnowledgeBase
- GET `/KnowledgeBases`: Retrieves all knowledge base entries.
- GET `/KnowledgeBasesById`: Retrieves a knowledge base entry by ID.
- POST `/AddKnowledge`: Adds a new knowledge base entry.
- POST `/DeleteKnowledge`: Deletes a knowledge base entry.
- POST `/UpdateKnowledge`: Updates a knowledge base entry.

## /SoilAndCrop
- POST `/getGardenSoilData`: Retrieves soil data for a garden.

## /Crop
- GET `/`: Retrieves all crops.
- POST `/`: Adds a new crop.
- GET `/:id`: Retrieves a crop by ID.
- PUT `/:id`: Updates a crop by ID.
- DELETE `/:id`: Deletes a crop by ID.

## /CropSchedule
- GET `/`: Retrieves all crop schedules.
- POST `/`: Adds a new crop schedule.
- GET `/:id`: Retrieves a crop schedule by ID.
- PUT `/:id`: Updates a crop schedule by ID.
- DELETE `/:id`: Deletes a crop schedule by ID.

## /garden
- GET `/`: Retrieves all gardens.
- POST `/`: Adds a new garden.
- GET `/:id`: Retrieves a garden by ID.
- PUT `/:id`: Updates a garden by ID.
- DELETE `/:id`: Deletes a garden by ID.
