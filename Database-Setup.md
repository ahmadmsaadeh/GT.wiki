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
