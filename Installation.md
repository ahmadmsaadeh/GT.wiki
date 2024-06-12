# Installation

Follow these steps to install the GreenThumb application.

## Prerequisites
- Node.js (v20.11.0)
- MySQL Database

## Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/yourusername/GreenThumb.git

2. 
Writing a wiki on GitHub for your project is a great way to document your application, its setup, usage, and other relevant information. Here's a step-by-step guide to help you create a comprehensive wiki for your project.

1. Set Up the Wiki on GitHub
Navigate to Your Repository:

Go to your GitHub repository page.
Access the Wiki:

Click on the "Wiki" tab at the top of the page.
If this is your first time using the Wiki, click the "Create the first page" button.
2. Structure Your Wiki
Organize your wiki by creating pages for different sections of your documentation. Here’s an example structure:

Home
Introduction
Installation
Configuration
API Documentation
Resources API
Users API
Other APIs
Usage
Running the Application
Testing with Postman
Models
Controllers
Routes
Database Setup
3. Creating Pages
Home
This is the main page of your wiki.

markdown
Copy code
# GreenThumb Project Wiki

Welcome to the GreenThumb Project Wiki! Here you'll find detailed documentation on how to set up, configure, and use the GreenThumb application.

## Contents
- [Introduction](./Introduction)
- [Installation](./Installation)
- [Configuration](./Configuration)
- [API Documentation](./API-Documentation)
- [Usage](./Usage)
- [Models](./Models)
- [Controllers](./Controllers)
- [Routes](./Routes)
- [Database Setup](./Database-Setup)
Introduction
Provide a brief overview of your project.

markdown
Copy code
# Introduction

GreenThumb is an application designed to manage gardening resources, volunteers, crop schedules, and more. This documentation will guide you through the setup, configuration, and usage of the application.

## Features
- Manage gardening resources
- Track volunteers and their activities
- Schedule crop planting and maintenance
- Weather forecasting integration
Installation
Detail the steps needed to install the application.

markdown
Copy code
# Installation

Follow these steps to install the GreenThumb application.

## Prerequisites
- Node.js (v20.11.0)
- MySQL Database

## Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/yourusername/GreenThumb.git

2. **Navigate to the Project Directory:**
   ```bash
   cd GreenThumb

3. **Install Dependencies:**
   ```bash
   npm install

4. **Set Up Environment Variables:**
   Create a .env file in the root directory and add the following variables:
      DB_HOST=127.0.0.1
      DB_USER=root
      DB_PASSWORD=
      DB_NAME=greenthumb
      DB_PORT=3306

5. **Start the Application:**
   ```bash
   node app.js

The application should now be running on http://localhost:3000.