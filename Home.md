# CommuniCraft - Building Bridges Through Collaborative Craftsmanship.

Welcome to the CommuniCraft API wiki!

## Overview

The CommuniCraft API is a RESTful API built using Express.js. It serves as the backend for the CommuniCraft platform, providing various endpoints for managing user accounts, projects, invitations, resources ... and more.

This platform connects people with the joy of hands-on creation and foster meaningful connections through collaborative craft projects. 

### Key Features

- User authentication and authorization  
This API allows users to create accounts, by authenticating with third-party service such as Gmail or GitHub, this process done using OAuth0 authorization server. Then user will put an access token in Authorization header along with every API request, this will ensure authorization on resources by roles.

* Project management:  
Each user can manage several projects, he can create project, put required skills and materials for this project.
    + Manage project team by their roles (Admin/Collaborator).
    + Project admins can send invitations to other users to join this project.
    + Also, admins can put cards that is tasks and assign it with specific user with due date, users can update their cards, all CRUD operations are 
      supported for cards, admins can change card owner or content.

* Invitation system:  
    + Project admins can send invitations to other users to join this project.
    + Users can send join request to project admins to join project team.
    + admins and users can respond to invitations requests.
    + invitation sender also can delete this invitation request if it is not responded yet.

* WebSocket integration for real-time notifications  
We added the capabilities of WebSocket Technology in order to send notifications to users when invitations sent or if user cards updated.
but this technology not integrated in all APIs in version v1.0.0.

* Resource showing and buying.   
Users can offer their resources in the platform for sell. (all CRUD Operations are available).

* Skills, Interests and materials  
The platform has large pre-defined skills, interests and materials that is maintained by system administrator by (CRUD operations).
Users and projects can use them to describe themselves, this will simplifies and supports the searching for the approbriate projects or users depending on their skills and interests.
 
## Wiki Pages

- [API Documentation](https://ivsfuhklgk.apidog.io/doc-438792): Explore the API endpoints and usage documentation.
- [Developer Guide](developer-guide.md): Learn about the Repo and how to contribute to the Communi-craft API project.
- [Installation](installation.md): Get started with setting up the Communi-craft API on your local machine.
- [Tools and Technologies Used](tools-and-technologies-used.md): Explore the tools and technologies used in the development of the Communi-craft API.

## Additional Resources

- [GitHub Repository](https://github.com/AmroSousOrg/communi-craft): View the source code of the Communi-craft API on GitHub.

Feel free to contribute to the project and make it better for everyone!

