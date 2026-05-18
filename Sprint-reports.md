# Disclaimer:
**This sprint report represent both the backend (IDATA2306) and frontend (IDATA2301) sprints in one document.**

# Week 20: FINAL WEEK OF WORK
## Overview:
Last changes before exam hand-in.

## What went well:
Improve interactive feedback responses to the user. Now able to create and edit events. Email setup on purchase. OpenAPI documentation and Postman tests finished. New additional testing database. More security features. Lots and lots of fixing bugs. Some styling fixes. Finished README.md. Some backend fixes and changes to prepare for 1.0 version.


# Week 19:
## Overview:
Getting login page to work and having a logged in user persist between pages and to be used across the site. 

## What went well:
Set up dedicated frontend, backend and database hosting through Netlify and Digital Ocean. Started using Claude to help with UX design, which helped us design better in accordance with universal design/WCAG. A user is now able to log in and the id of the user is now usable elsewhere. This gives us the ability to present users with more relevant events and using/presenting a users info where needed.

## Next steps:
Make userPage fully functional, admin functionality and more stying.

# Week 18:
## Overview:
This week will focus on getting a unregistered user id persist on a page to be used to keep track of clicks and when registering a user, and continue work on registering a user. Work on stying and switching from hardcoded events to fetching event data from backend.

## What went well:
Things related to unregistered users should work fine now with some guardchecks to prevent error, and now registering a user works. Cors has been implemented through a global Cors file on backend. Some security features implemented. Events now load data from the database.

## Next steps:
Login page and user persistency, and more design and connections to database.


# Week 17:
## Overview:
This week we will work on getting a proper connection between frontend and backend through registering a user, and functionality and styling on events.

## Next steps:
Get register page working and more styling


# Week 16:
## Overview:
This week we hope to finalize, or almost finalize the service classes and controller classes. As for the frontend, work towards getting login page, user page, and register user page, to render, not necessarily with good styling yet. Also connect the frontend to the backend.

## What went well:
The team decided to work from home. With online communication. This has increased productivity. For what the frontend can currently do, the backend classes and the database is finished. 

Decently big sized change on database. Event_clicks to be used to limit clicks per x time. User_interest to have date time instead of a single interest field. User_interest also now has its own primary key instead of composite key.

On frontend, a crude version of the login/ register user and user page has been made. And now there is a working, but simple connection to the backend which now enables the possibility to display/edit information stored in the database.

## Next steps:
Continue with designing frontend pages and functionality. 


# Week 15:
## Overview: 
No planned sprint. This week is used to get those who relaxed in the holidays up to speed on what's been done on the project.

## What was done:
### Frontend:
Some structural changes of the project. Made functionality to render different pages, some work towards rendering different event pages was done.

### Backend:
Worked towards finishing the controller and services classes. 

# Week 14
## Overview:
This week is easter holidays, so no there was no planned sprint.

## What was done:
### Frontend: 
Overhauled the project structure with directories for different parts of the project for better scaleability.
Finished up most of the main page on the frontend for desktop, and did some work for phone layout.

### Backend:
Set up the application.properties file to allow incoming connections. Tested that postman could connect to the backend, and send requests to the database. Fixed errors where database and backend entities were not correctly setup in relation to each other. Worked on controller classes, and service classes, aswell as setup some custom queries for the repository interfaces.


#Week 13 (Frontend + backend)
## Overview:
This sprint built on the previous. Still work on the frontend layout.

## What went well:
Made some basic css styling look good, and made a basic container be able to slide its content.
Set up some basic service logic for backend. Mostly learning still.

## Next steps:
Easter holidays are coming up, so we plan accordingly, if anyone works.

# Week 12 (Frontend)
## Overview:
The focus of this sprint revolved around making our website layout fully functional (statically), aswell as working on mobile layouts.

# Week 11 (Backend + frontend)
## Overview:
The focus of this sprint revolved around expanding the html skeleton with css, working further on mockups for additional webpage layouts, and lastly keep working on springboot backend.

## What went well:
We now have multiple figma wireframe reference gui's, the html/css frontend page has stated taking shape, and as for the backend, the general layout has been nearly completed, with all (current) database entities having been created, repository interfaces for these entities have been created. Some work has been started on services and controller classes, but it's minimal.

## Next steps:
Try to finish the static webpage layout, and create a mockup sketch for responsive design, so it can work for computers and phones.


# Week 10 (Backend + frontend)
## Overview:
The focus of this sprint revolved around setting up the basics of the backend, and connecting the backend to the database. Updating the database for more accurate and useful tables are also in the cards. For the frontend, the main page wireframe should be revised, to better fit the newly selected colour scheme.

## What went well:
- Basic setup of backend.
- Updated some DB tables.
- Created more DB tables.
- Wireframe revised.
- Created some entity classes for DB in java.
- Made updates to design guidelines.

## Next steps:
- Keep working on the backend, DB setup.
- Create wireframe for additional webpage layouts.
- If plausible, consider creating the actual website layout in html + styling.
- Make technical decisions for the design (Design Checklist part 3) 


# Week 8 (2 week sprint) (Backend)
## Overview:
The focus of this sprint revolved around database setup and creating database schema.
The team created a PostgreSQL database, and schema for it. We also set up ssh tunneling with DBeaver to get access to the server.

## What went well:
The database and schema was successfully set up in the allocated time.

## Next steps:
Although the initial database schema is set up, if other needs arise, the team will have to meet those demands in the future.
As for what the next sprint should revolve around, the team will focus on design guidelines in regards to the general theme and feel of the website/project; Colour scheme, layout, Typography, etc...



# Week 7 :
Other school activities took precedence.



# Week 6 ( < 1 week sprint) (Frontend)
## Overview:
The focus of this sprint revolved around wireframe of the main website page. 
The team created a simple wireframe, but was kept short due to workload from other school courses.

## What went well:
The team created a simple wireframe with no conflicting visions, in short time.

## Next steps:
Further work on the wireframe is needed, however the more pressing matter is setting up the schema for the database, and getting the database to work on the server.