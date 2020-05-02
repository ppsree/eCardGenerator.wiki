## Pre-requisites:
To start, install the below in your computer:
1. Node (v10+)
2. npm(v6+)
3. Angular 9 using the command `npm install -g @angular/cli`

## Creating the app:
1. Navigate to your working directory and use the below command to create the ecard-app:

    `ng new ecard-app`

2. Choose the pre-built theme and stylesheet framework that you would like to use when prompted. For this app, I have used the theme: deeppurple-amber and CSS framework.
3. If prompted whether to include routing, choose **Yes**
4. After installation, navigate to the ecard-app directory and run the below command:

    `ng serve`

    This will run the ecard app on http://localhost:4200. You should be able to see the new Angular App.

5. Go back to your code, and open the app.component.html file. Remove everything on the page except for the below:

    `<router-outlet></router-outlet>`

6. Include the below Link to use the **Lobster** google font:

    `<link href="https://fonts.googleapis.com/css2?family=Lobster&display=swap" rel="stylesheet">`

7. For this app, we are going to create three pages and a menu to navigate between these pages. Go ahead and run the below command to create the Home, About, and Cards pages:

    `ng generate component home`
    `ng generate component about`
    `ng generate component cards`

    The above commands will automatically add these components to the app.module.ts file.

8. Navigate to the app-routing.module.ts file and update the routes constant to the below:

`
const routes: Routes = [
      {path: "" ,component: HomeComponent },
      {path: "about", component: AboutComponent},
      {path: "cards", component: CardsComponent}
     ];
`

9. Create a new component: menu using the command: `ng generate component menu` and link the created pages using the html defined in `ecard-app/src/app/menu/menu.component.html` and the code in `ecard-app/src/app/menu/menu.component.ts`.

With this, you have a basic app with menu that navigates between created component pages.