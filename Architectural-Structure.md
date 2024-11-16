This code block follows the MVC (Model-View-Controller) architectural pattern. This pattern separates the application into three main components, providing a modular and easily maintainable structure.

## Models

* **Model**
  Includes data models such as the `AppDbContext` class and other related classes. Database operations and user authorization processes are handled in this layer.



  ```
  │   ├── **UserModel.cs**
  │   ├── **CaseModel.cs**
  │   ├── **MapModel.cs**
  │   ├── **ErrorViewModel.cs**
  ```

## Views

* **View**
  Includes elements related to the user interface, such as Razor pages in the `Views` folder and static files (CSS, JavaScript, etc.) in the `wwwroot` folder.



  ```
  │   ├── **Home**
  │   │   ├── **Index.cshtml**
  │   ├── **User**
  │   │   ├── **Profile.cshtml**
  │   │   ├── **Settings.cshtml**
  │   │   ├── **UserPage.cshtml**
  │   ├── **Map**
  │   │   ├── **MapPage.cshtml**
  │   ├── **Shared**
  │   │   ├── **_Layout.cshtml**
  │   │   ├── **_ValidationScriptsPartial.cshtml**


## Controllers
  

* **Controller**
  Controller classes like `HomeController` receive HTTP requests, initiate processes, and redirect to the appropriate view to display results.


  ```
  │   ├── **HomeController.cs**
  │   ├── **UserController.cs**
  │   ├── **MapController.cs**
  ```

## Docker Compose Configuration
* **Docker Compose Configuration

