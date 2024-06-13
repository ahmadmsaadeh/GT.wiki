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

**Response:**

```json
{
  "message": "Login successful",
  "token": "exampleToken"
}