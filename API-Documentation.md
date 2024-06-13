# API Documentation

## Table of Contents

- [AuthController](#authcontroller)
- [WeatherController](#weathercontroller)
- [ResourceController](#resourcecontroller)
- [VolunteersController](#volunteerscontroller)
- [UserController](#usercontroller)
- [UserRoleController](#userrolecontroller)
- [GardenMembershipController](#gardenmembershipcontroller)
- [LocalPartnershipController](#localpartnershipcontroller)
- [KnowledgeBaseController](#knowledgebasecontroller)
- [SoilAndCropController](#soilandcropcontroller)
- [CropController](#cropcontroller)
- [CropScheduleController](#cropschedulecontroller)
- [GardenController](#gardencontroller)

## AuthController

### POST /auth/login

**Description:** Authenticates user login.

**Request:**
```json
`{`
  `"username": "exampleUser",`
  `"password": "examplePassword"`
`}`

**Response:**
`{`
  `"message": "Login successful",`
  `"token": "exampleToken"`
`}`


### POST /auth/signup

**Description:** Registers a new user.

**Request:**
```json
`{`
  `"username": "newUser",`
  `"email": "newUser@example.com",`
  `"password": "newPassword"`
`}`


**Response:**
```json
`{`
  `"message": "Signup successful",`
  `"user": {`
    `"id": 1,`
    `"username": "newUser",`
    `"email": "newUser@example.com"`
  `}`
`}`

## WeatherController

### GET /Weather

**Description:** Retrieves weather data based on latitude and longitude.

**Request:**
```json
`{`
  `"latitude": 40.7128,`
  `"longitude": -74.0060`
`}`



**Response:**
```json
`{`
  `"location": "New York",`
  `"temperature": "22°C",`
  `"humidity": "60%",`
  `"description": "Clear sky"`
`}`

## ResourceController

### GET /Resources

**Description:** Retrieves all resources.

**Response:**
```json
`[`
  `{`
    `"id": 1,`
    `"name": "Watering Can",`
    `"type": "Tool",`
    `"quantity": 5,`
    `"available_from": "2023-04-01T00:00:00.000Z"`
  `},`
  `...`
`]`

### POST /Resources

**Description:** Adds a new resource.

**Request:**
```json
`{`
  `"name": "Shovel",`
  `"type": "Tool",`
  `"quantity": 10,`
  `"available_from": "2023-04-01T00:00:00.000Z"`
`}`

**Response:**
```json
`{`
  `"message": "Resource added successfully",`
  `"resource": {`
    `"id": 2,`
    `"name": "Shovel",`
    `"type": "Tool",`
    `"quantity": 10,`
    `"available_from": "2023-04-01T00:00:00.000Z"`
  `}`
`}`

### GET /Resources/

**Description:** Retrieves a specific resource by ID.

**Response:**
```json
`{`
  `"id": 1,`
  `"name": "Watering Can",`
  `"type": "Tool",`
  `"quantity": 5,`
  `"available_from": "2023-04-01T00:00:00.000Z"`
`}`

### DELETE /Resources/

**Description:** Deletes a resource by ID.

**Response:**
```json
`{`
  `"message": "Resource deleted successfully"`
`}`

### PATCH /Resources/

**Description:** Updates a resource by ID.

**Request:**
```json
`{`
  `"quantity": 15`
`}`

**Response:**
```json
`{`
  `"message": "Resource updated successfully",`
  `"resource": {`
    `"id": 1,`
    `"name": "Watering Can",`
    `"type": "Tool",`
    `"quantity": 15,`
    `"available_from": "2023-04-01T00:00:00.000Z"`
  `}`
`}`
