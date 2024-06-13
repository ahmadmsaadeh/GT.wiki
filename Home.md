# Introduction

Welcome to the project wiki for [Project Name]! This repository contains an application built with Node.js, Express.js, and Sequelize ORM. The project aims to [briefly describe the purpose of the project and its goals].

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
- Attributes: `id`, `name`, `type`, `quantity`, `available_from`

### Volunteer
- Attributes: `id`, `name`, `contact`, `role`

### KnowledgeBase
- Attributes: `id`, `title`, `content`, `contributor_id`
- Relationships: 
  - `belongsTo` relationship with `User`

### LocalPartnership
- Attributes: `id`, `name`, `type`, `contact`

### UserRole
- Attributes: `id`, `role_name`, `description`

### GardenMembership
- Attributes: `id`, `user_id`, `garden_id`
- Relationships:
  - `belongsTo` relationship with `User`
  - `belongsTo` relationship with `Garden`

