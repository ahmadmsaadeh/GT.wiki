# Introduction

Welcome to the project wiki for Green Thumb! This repository contains an application built with Node.js, Express.js, and Sequelize ORM. The project aims  to provide a backend application programming interface (API) for a platform that supports community-driven food production, urban gardening, and sustainable living. The project's goal is to build a solid backend that enables people, groups, and organizations engaged in urban gardening and sustainable living practices to work together, share knowledge, and access resources.

## Table of Contents

- [Introduction](#introduction)
- [Database Setup](database-setup)
  - [Models](database-setup#models)
- [Controllers](controllers)
  - [AuthController](controllers#authcontroller)
  - [CropController](controllers#cropcontroller)
  - [CropScheduleController](controllers#cropschedulecontroller)
  - [GardenController](controllers#gardencontroller)
  - [GardenMembershipController](controllers#gardenmembershipcontroller)
  - [KnowledgeBaseController](controllers#knowledgebasecontroller)
  - [LocalPartnershipController](controllers#localpartnershipcontroller)
  - [ResourceController](controllers#resourcecontroller)
  - [SoilAndCropController](controllers#soilandcropcontroller)
  - [UserController](controllers#usercontroller)
  - [UserRoleController](controllers#userrolecontroller)
  - [VolunteersController](controllers#volunteerscontroller)
  - [WeatherController](controllers#weathercontroller)
- [Routes](routes)
  - [/auth](routes#auth)
  - [/Weather](routes#weather)
  - [/Resources](routes#resources)
  - [/Volunteers](routes#volunteers)
  - [/users](routes#users)
  - [/userroles](routes#userroles)
  - [/gardenMembership](routes#gardenmembership)
  - [/LocalPartnership](routes#localpartnership)
  - [/KnowledgeBase](routes#knowledgebase)
  - [/SoilAndCrop](routes#soilandcrop)
  - [/Crop](routes#crop)
  - [/CropSchedule](routes#cropschedule)
  - [/garden](routes#garden)
- [Conclusion](conclusion)


# Database Setup

The database for this project is configured using Sequelize, which is a promise-based Node.js ORM for PostgreSQL, MySQL, SQLite, and MSSQL databases. Below are the Sequelize models used in this project:

## Models

### User
- Attributes: `id`, `username`, `email`, `password`
- Relationships: 
  - `hasMany` relationship with `GardenMembership`
  - `hasMany` relationship with `KnowledgeBase`
  - `belongsTo` relationship with `UserRole`

### Garden
- Attributes: `id`, `name`, `location`, `size`
- Relationships: 
  - `hasMany` relationship with `GardenMembership`
  - `hasMany` relationship with `Crop`

### Crop
- Attributes: `id`, `name`, `garden_id`, `plant_date`, `harvest_date`
- Relationships: 
  - `hasMany` relationship with `CropSchedule`
  - `belongsTo` relationship with `Garden`

### CropSchedule
- Attributes: `id`, `crop_id`, `schedule`, `notes`
- Relationships: 
  - `belongsTo` relationship with `Crop`

### Resource
- Attributes: `id`, `name`, `type`, `quantity`, `available_from`, `createdAt`, `updatedAt` 

### Volunteer
- Attributes: `id`, `name`, `contact`, `role`, `createdAt`, `updatedAt` 

### KnowledgeBase
- Attributes: `id`, `title`, `content`, `contributor_id`
- Relationships: 
  - `belongsTo` relationship with `User`

### LocalPartnership
- Attributes: `id`, `name`, `type`, `contact`

### UserRole
- Attributes: `id`, `username`,`role_name`, `description`

### GardenMembership
- Attributes: `id`, `user_id`, `garden_id`
- Relationships:
  - `belongsTo` relationship with `User`
  - `belongsTo` relationship with `Garden`

# Controllers

The application implements the following controllers to handle various endpoints and business logic:

## AuthController
- Handles user authentication and authorization.

## CropController
- Manages CRUD operations for crops.

## CropScheduleController
- Manages CRUD operations for crop schedules.

## GardenController
- Handles CRUD operations for gardens.

## GardenMembershipController
- Manages user memberships in gardens.

## KnowledgeBaseController
- Handles CRUD operations for knowledge base entries.

## LocalPartnershipController
- Manages local partnerships.

## ResourceController
- Manages CRUD operations for resources.

## SoilAndCropController
- Provides specific functionality related to garden soil data.

## UserController
- Manages user-related operations.

## UserRoleController
- Manages CRUD operations for user roles.

## VolunteersController
- Handles CRUD operations for volunteers.

## WeatherController
- Provides weather information based on location.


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

# Conclusion

This concludes the overview of the project structure and functionality implemented in this repository. For detailed information on each endpoint, refer to the corresponding controller and route definitions above. If you have any questions or need further assistance, please reach out.
