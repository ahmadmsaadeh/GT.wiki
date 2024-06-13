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
{
  "username": "exampleUser",
  "password": "examplePassword"
}
```
##
**Response:**
```json
{
  "message": "Login successful",
  "token": "exampleToken"
}
```
### POST /auth/signup

**Description:** Registers a new user.

**Request:**
```json
{
  "username": "newUser",
  "email": "newUser@example.com",
  "password": "newPassword"
}
```

**Response:**
```json
{
  "message": "Signup successful",
  "user": {
    "id": 1,
    "username": "newUser",
    "email": "newUser@example.com"
  }
}
```
## WeatherController

### GET /api/Weather?lat=value&lon=value

**Description:** Retrieves weather data based on latitude and longitude.

**Response:**
```json
{
    "location": {
        "name": "Nabulus",
        "region": "",
        "country": "Palestine",
        "lat": 32.22,
        "lon": 35.26,
        "tz_id": "Asia/Hebron",
        "localtime_epoch": 1718293623,
        "localtime": "2024-06-13 18:47"
    },
    "current": {
        "last_updated": "2024-06-13 18:45",
        "temp_c": 32.1,
        "is_day": 1,
        "condition": {
            "text": "Sunny"
        },
        "wind_kph": 11.2,
        "pressure_mb": 1008,
        "cloud": 0
    }
}
```

## ResourceController

### GET /api/Resources

**Description:** Retrieves all resources.

**Response:**
```json
[
  "status": "success",
    "results": 3,
    "data": {
        "resources": [
            {
                "id": 10,
                "name": "r1",
                "type": "t1",
                "quantity": 10,
                "available_from": null,
                "createdAt": null,
                "updatedAt": null
            },
            {
                "id": 20,
                "name": "r2",
                "type": "t2",
                "quantity": 20,
                "available_from": null,
                "createdAt": null,
                "updatedAt": null
            },
            ...
        ]
    }
  
]
```

### POST /api/Resources

**Description:** Adds a new resource.

**Request:**
```json
{
    "name": "resTest",
    "type": "typeTest",
    "quantity": 169,
    "available_from": "2012-12-12"
}
```

**Response:**
```json
{
    "message": "Resource added successfully.",
    "resource": {
        "id": 26,
        "name": "resTest",
        "type": "typeTest",
        "quantity": 169,
        "available_from": "2012-12-12T00:00:00.000Z",
        "updatedAt": "2024-06-13T15:52:33.867Z",
        "createdAt": "2024-06-13T15:52:33.867Z"
    }
}
```

### GET /api/Resources/id

**Description:** Retrieves a specific resource by ID.

**Response:**
```json
{
    "status": "success",
    "data": {
        "resource": {
            "id": 26,
            "name": "resTest",
            "type": "typeTest",
            "quantity": 169,
            "available_from": "2012-12-12T00:00:00.000Z",
            "createdAt": "2024-06-13T15:52:33.000Z",
            "updatedAt": "2024-06-13T15:52:33.000Z"
        }
    }
}
```

### DELETE /api/Resources/26

**Description:** Deletes a resource by ID.

**Response:**
```json
{
    "status": "success",
    "message": "Resource deleted successfully"
}
```

### PATCH /api/Resources/20

**Description:** Updates a resource by ID. You can leave any field empty in the request body to keep it as is.

**Request:**
```json
{
    "name": "updateTest",
    "type": "updateTest",
    "quantity": 10,
    "available_from": "2023-10-12"
}
```

**Response:**
```json
{
    "status": "success",
    "message": "Resource updated successfully",
    "data": {
        "resource": {
            "id": 20,
            "name": "updateTest",
            "type": "updateTest",
            "quantity": 100,
            "available_from": "2023-12-12T00:00:00.000Z",
            "createdAt": null,
            "updatedAt": "2024-06-13T15:55:05.356Z"
        }
    }
}
```

## VolunteersController
### GET /api/Volunteers
**Description:** Retrieves all volunteers.

**Response:**

```json
{
    "status": "success",
    "results": 6,
    "data": {
        "volunteers": [
            {
                "id": 2,
                "name": "nameTest",
                "contact": "contactTest",
                "role": "role",
                "createdAt": "2024-06-10T07:45:10.000Z",
                "updatedAt": "2024-06-10T07:45:10.000Z"
            },
            {
                "id": 3,
                "name": "nameTest",
                "contact": "contactTest",
                "role": "role",
                "createdAt": "2024-06-10T07:45:12.000Z",
                "updatedAt": "2024-06-10T07:45:12.000Z"
            },
            ...
        ]
    }
}
```
### POST /api/Volunteers
**Description:** Adds a new volunteer.

**Request:**

```json
{
    "name": "nameTest",
    "contact": "contactTest",
    "role": "role"
}
```
**Response:**

```json
{
    "message": "Volunteer added successfully.",
    "volunteer": {
        "id": 9,
        "name": "nameTest",
        "contact": "contactTest",
        "role": "role",
        "updatedAt": "2024-06-13T16:00:34.360Z",
        "createdAt": "2024-06-13T16:00:34.360Z"
    }
}
```
### GET /api/Volunteers/id
**Description:** Retrieves a specific volunteer by ID.

**Response:**

```json
{
    "status": "success",
    "data": {
        "volunteer": {
            "id": 7,
            "name": "updateTest",
            "contact": "updateTest",
            "role": "updateTest",
            "createdAt": "2024-06-10T07:45:16.000Z",
            "updatedAt": "2024-06-10T07:47:50.000Z"
        }
    }
}
```
### DELETE /api/Volunteers/id
**Description:** Deletes a volunteer by ID.

**Response:**

```json
{
    "status": "success",
    "message": "Volunteer deleted successfully"
}
```
### PATCH /api/Volunteers/id
**Description:** Updates a volunteer by ID. You can leave any field empty in the request body to keep it as is.

**Request:**

```json
{
    "name": "updateTest",
    "contact": "updateTest",
    "role": "updateTest"
}
```
**Response:**

```json
{
    "status": "success",
    "message": "Volanteer updated successfully",
    "data": {
        "volanteer": {
            "id": 9,
            "name": "updateTest",
            "contact": "updateTest",
            "role": "updateTest",
            "createdAt": "2024-06-13T16:00:34.000Z",
            "updatedAt": "2024-06-13T16:03:49.268Z"
        }
    }
}
```
## UserController
### GET /users
**Description:** Retrieves all users.

**Response:**

```json
[
  {
    "id": 1,
    "username": "exampleUser",
    "email": "exampleUser@example.com"
  },
  ...
]
```
### GET /users/
**Description:** Retrieves a user by username.

**Response:

```json
{
  "id": 1,
  "username": "exampleUser",
  "email": "exampleUser@example.com"
}
```
## UserRoleController
### GET /userroles
**Description:** Retrieves all user roles.

**Response:**

```json
[
  {
    "id": 1,
    "role_name": "Admin",
    "description": "Administrator with full access"
  },
  ...
]
```
### GET /userroles/
**Description:** Retrieves a user role by ID.

**Response:**

```json
{
  "id": 1,
  "role_name": "Admin",
  "description": "Administrator with full access"
}
```
### DELETE /userroles/username/
**Description:** Deletes a user role by username.

**Response:**

```json
{
  "message": "User role deleted successfully"
}
```
### DELETE /userroles/id/
**Description:** Deletes a user role by ID.

**Response:**

```json
{
  "message": "User role deleted successfully"
}
```
### PUT /userroles/id/
**Description:** Updates a user role by ID.

**Request:**

```json
{
  "description": "Updated description"
}
```
**Response:**

```json
{
  "message": "User role updated successfully",
  "userRole": {
    "id": 1,
    "role_name": "Admin",
    "description": "Updated description"
  }
}
```
### PUT /userroles/username/
**Description:** Updates a user role by username.

**Request:**

```json
{
  "description": "Updated description"
}
```
**Response:**

```json
{
  "message": "User role updated successfully",
  "userRole": {
    "id": 1,
    "role_name": "Admin",
    "description": "Updated description"
  }
}
```
## GardenMembershipController
### GET /gardenMembership
**Description:** Retrieves all garden memberships.

**Response:**

```json
[
  {
    "id": 1,
    "user_id": 1,
    "garden_id": 1
  },
  ...
]
```
### GET /gardenMembership/
**Description:** Retrieves a garden membership by ID.

**Response:**

```json
{
  "id": 1,
  "user_id": 1,
  "garden_id": 1
}
```
### GET /gardenMembership/user_id/
**Description:** Retrieves garden memberships by user ID.

**Response:**

```json
[
  {
    "id": 1,
    "user_id": 1,
    "garden_id": 1
  },
  ...
]
```
### GET /gardenMembership/garden_id/
**Description:** Retrieves garden memberships by garden ID.

**Response:**

```json
[
  {
    "id": 1,
    "user_id": 1,
    "garden_id": 1
  },
  ...
]
```
### DELETE /gardenMembership/user_id//garden_id/
**Description:** Deletes a garden membership.

**Response:**

```json
{
  "message": "Garden membership deleted successfully"
}
```
### PUT /gardenMembership/garden_id/
**Description:** Updates a garden membership by garden ID.

**Request:**

```json
{
  "user_id": 2
}
```
**Response:**

```json
{
  "message": "Garden membership updated successfully",
  "gardenMembership": {
    "id": 1,
    "user_id": 2,
    "garden_id": 1
  }
}
```
## LocalPartnershipController
### GET /localPartnership
**Description:** Retrieves all local partnerships.

**Response:**

```json
[
  {
    "id": 1,
    "partner_name": "Local Farm",
    "contact_info": "contact@localfarm.com",
    "partnership_type": "Supplier"
  },
  ...
]
```
### GET /localPartnership/
**Description:** Retrieves a local partnership by ID.

**Response:**

```json
{
  "id": 1,
  "partner_name": "Local Farm",
  "contact_info": "contact@localfarm.com",
  "partnership_type": "Supplier"
}
```
### POST /localPartnership
**Description:** Adds a new local partnership.

**Request:**

```json
{
  "partner_name": "Community Garden",
  "contact_info": "contact@communitygarden.com",
  "partnership_type": "Collaborator"
}
```
**Response:**

```json
{
  "message": "Local partnership added successfully",
  "localPartnership": {
    "id": 2,
    "partner_name": "Community Garden",
    "contact_info": "contact@communitygarden.com",
    "partnership_type": "Collaborator"
  }
}
```
### DELETE /localPartnership/
**Description:** Deletes a local partnership by ID.

**Response:**

```json
{
  "message": "Local partnership deleted successfully"
}
```
### PATCH /localPartnership/
**Description:** Updates a local partnership by ID.

**Request:**

```json
{
  "contact_info": "newcontact@localfarm.com"
}
```
**Response:**

```json
{
  "message": "Local partnership updated successfully",
  "localPartnership": {
    "id": 1,
    "partner_name": "Local Farm",
    "contact_info": "newcontact@localfarm.com",
    "partnership_type": "Supplier"
  }
}
```
## KnowledgeBaseController
### GET /knowledgeBase
**Description:** Retrieves all knowledge base entries.

**Response:**

```json
[
  {
    "id": 1,
    "title": "Planting Tips",
    "content": "Here are some tips for planting..."
  },
  ...
]
```
### GET /knowledgeBase/
**Description:** Retrieves a knowledge base entry by ID.

**Response:**

```json
{
  "id": 1,
  "title": "Planting Tips",
  "content": "Here are some tips for planting..."
}
```
### POST /knowledgeBase
**Description:** Adds a new knowledge base entry.

**Request:**

```json
{
  "title": "Watering Guide",
  "content": "Here is a guide for watering plants..."
}
```
**Response:**

```json
{
  "message": "Knowledge base entry added successfully",
  "knowledgeBase": {
    "id": 2,
    "title": "Watering Guide",
    "content": "Here is a guide for watering plants..."
  }
}
```
### DELETE /knowledgeBase/
**Description:** Deletes a knowledge base entry by ID.

**Response:**

```json
{
  "message": "Knowledge base entry deleted successfully"
}
```
### PATCH /knowledgeBase/
**Description:** Updates a knowledge base entry by ID.

**Request:**

```json
{
  "content": "Updated content for planting tips..."
}
```
**Response:**

```json
{
  "message": "Knowledge base entry updated successfully",
  "knowledgeBase": {
    "id": 1,
    "title": "Planting Tips",
    "content": "Updated content for planting tips..."
  }
}
```
## SoilAndCropController
### GET /soilAndCrop
**Description:** Retrieves all soil and crop data.

**Response:**

```json
[
  {
    "id": 1,
    "soil_type": "Loam",
    "crop_type": "Tomatoes",
    "recommended_fertilizer": "Organic"
  },
  ...
]
```
### GET /soilAndCrop/
**Description:** Retrieves soil and crop data by ID.

**Response:**

```json
{
  "id": 1,
  "soil_type": "Loam",
  "crop_type": "Tomatoes",
  "recommended_fertilizer": "Organic"
}
```
### POST /soilAndCrop
**Description:** Adds new soil and crop data.

**Request:**

```json
{
  "soil_type": "Sandy",
  "crop_type": "Carrots",
  "recommended_fertilizer": "Compost"
}
```
**Response:**

```json
{
  "message": "Soil and crop data added successfully",
  "soilAndCrop": {
    "id": 2,
    "soil_type": "Sandy",
    "crop_type": "Carrots",
    "recommended_fertilizer": "Compost"
  }
}
```
### DELETE /soilAndCrop/
**Description:** Deletes soil and crop data by ID.

**Response:**

```json
{
  "message": "Soil and crop data deleted successfully"
}
```
### PATCH /soilAndCrop/
**Description:** Updates soil and crop data by ID.

**Request:**

```json
{
  "recommended_fertilizer": "Organic Compost"
}
```
**Response:**

```json
{
  "message": "Soil and crop data updated successfully",
  "soilAndCrop": {
    "id": 1,
    "soil_type": "Loam",
    "crop_type": "Tomatoes",
    "recommended_fertilizer": "Organic Compost"
  }
}
```
## CropController
### GET /crops
**Description:** Retrieves all crops.

**Response:**

```json
[
  {
    "id": 1,
    "name": "Tomato",
    "variety": "Cherry",
    "planting_season": "Spring"
  },
  ...
]
```
### GET /crops/
**Description:** Retrieves a crop by ID.

**Response:**

```json
{
  "id": 1,
  "name": "Tomato",
  "variety": "Cherry",
  "planting_season": "Spring"
}
```
### POST /crops
**Description:** Adds a new crop.

**Request:**

```json
{
  "name": "Lettuce",
  "variety": "Romaine",
  "planting_season": "Fall"
}
```
**Response:**

```json
{
  "message": "Crop added successfully",
  "crop": {
    "id": 2,
    "name": "Lettuce",
    "variety": "Romaine",
    "planting_season": "Fall"
  }
}
```
### DELETE /crops/
**Description:** Deletes a crop by ID.

**Response:**

```json
{
  "message": "Crop deleted successfully"
}
```
### PATCH /crops/
**Description:** Updates a crop by ID.

**Request:**

```json
{
  "planting_season": "Summer"
}
```
**Response:**

```json
{
  "message": "Crop updated successfully",
  "crop": {
    "id": 1,
    "name": "Tomato",
    "variety": "Cherry",
    "planting_season": "Summer"
  }
}
```
## CropScheduleController
### GET /cropSchedule
**Description:** Retrieves all crop schedules.

**Response:**

```json
[
  {
    "id": 1,
    "crop_id": 1,
    "planting_date": "2023-04-01",
    "harvest_date": "2023-08-01"
  },
  ...
]
```
### GET /cropSchedule/
**Description:** Retrieves a crop schedule by ID.

**Response:**

```json
{
  "id": 1,
  "crop_id": 1,
  "planting_date": "2023-04-01",
  "harvest_date": "2023-08-01"
}
```
### POST /cropSchedule
**Description:** Adds a new crop schedule.

**Request:**

```json
{
  "crop_id": 2,
  "planting_date": "2023-09-01",
  "harvest_date": "2023-11-15"
}
```
**Response:**

```json
{
  "message": "Crop schedule added successfully",
  "cropSchedule": {
    "id": 2,
    "crop_id": 2,
    "planting_date": "2023-09-01",
    "harvest_date": "2023-11-15"
  }
}
```
### DELETE /cropSchedule/
**Description:** Deletes a crop schedule by ID.

**Response:**

```json
{
  "message": "Crop schedule deleted successfully"
}
```
### PATCH /cropSchedule/
**Description:** Updates a crop schedule by ID.

**Request:**

```json
{
  "harvest_date": "2023-08-15"
}
```