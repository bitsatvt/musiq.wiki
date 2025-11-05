# Folder Structure

To run the web application:
`cd ./music-app/frontend`
`npm run dev`

## /src

Contains all of the code we will be working with. Just concern yourself with whatever is inside this folder.

## /src/app

The folder that shows everything about the app. It is essentially the 'root' of the website because the URL route is just [ placeholder.com/ ]. It contains all of the routes with the page contents. How NextJS organizes these routes are through named folders with a page.tsx file within the app folder. Essentially, it is trying to mimic the directory path of your folder structure as the URL path for navigating through the website's routes. If you create a 'contact' folder, you are creating the route: [ placeholder.com/contact ]. ONLY FOLDERS WITH page.tsx CAN MAKE PUBLIC ROUTES! 

There are also ways to make route groups (non-routable), private routes, and dynamic routes.

To learn more: https://nextjs.org/docs/app/getting-started/project-structure#nested-routes

## /src/components

Contains all of the code for the pages, custom UI, and imported Shadcn Libraries

### ../../pages

Use this folder to organize all of your code for each page of the website in the /src/app folder. 

### ../../shared

Use this folder to create UI elements that are shared between multiple pages.

### ../../ui

Use this folder to import shadcn components.


## /src/app/globals.css

@theme: json of premade css variables to implement fonts, theme colors, and sizes (when not specified: default font: Inter)

.root: json of theme colors for light mode

.dark: json of theme colors for dark mode

# Naming Conventions

In the app folder (/src/app): All routes are lowercase. 

In the pages folder within the components folder (/src/components/pages): page folders are in PascalCase (HomePage, AccountPage, etc.). File names in these folders are all lowercase.

In the shared and ui folders: All UI components made by YOU are named in PascalCase. All imported components are all lowercase. This is to differentiate between your components and shadcn or other imported components.