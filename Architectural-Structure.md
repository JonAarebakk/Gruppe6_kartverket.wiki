This code block follows the MVC (Model-View-Controller) architectural pattern. This pattern separates the application into three main components, providing a modular and easily maintainable structure.

# Model
The Model includes classes that represent the application's data structure and handle database interactions. These typically include database entities, application context, and data transfer objects. In this project, the ApplicationDbContext class is responsible for database operations, while additional classes represent the data used in the application.

<pre>
├── Database
│   ├── CaseLocation.cs
│   ├── CaseRecord.cs
│   ├── User.cs
│   ├── UserInfo.cs
│   ├── UserTypes.cs
├── Identity
│   ├── ApplicationUser.cs
├── ViewModels
    ├── CaseDetailsViewModel.cs
    ├── CaseRegistrationModel.cs
    ├── CaseWorkerPageV2ViewModel.cs
    ├── ErrorViewModel.cs
    ├── HomeViewModel.cs
    ├── LoginModel.cs
    ├── RegistrationFormModel.cs
    ├── SettingsModel.cs
    ├── UserPageViewModel.cs
</pre>

# View
The View is the layer responsible for the application's user interface. It contains Razor views (.cshtml files) to dynamically render data and layout pages shared across multiple views. Static files such as CSS, JavaScript, and images reside in the wwwroot folder.

<pre>
├── Account
│   ├── Login.cshtml
│   ├── Register.cshtml
│   ├── RegistrationSuccess.cshtml
├── CaseInfo
│   ├── CaseInfo.cshtml
├── CaseWorker
│   ├── _caseRecordsTable.cshtml
│   ├── CaseDetails.cshtml
│   ├── CaseWorkerPageV2.cshtml
├── Home
│   ├── Index.cshtml
│   ├── LeafletMapPage.cshtml
│   ├── Privacy.cshtml
├── LandingPage
│   ├── LandingPage.cshtml
│   ├── LinkPage.cshtml
├── MapPage
│   ├── MapPage.cshtml
├── Settings
│   ├── Settings.cshtml
├── Shared
│   ├── _Layout.cshtml
│   ├── _ValidationScriptsPartial.cshtml
├── UserPage
    ├── UserPage.cshtml
    ├── _ViewImports.cshtml
    ├── _ViewStart.cshtml
</pre>

# Controller
The Controller layer processes user requests, retrieves the necessary data through the Model, and returns the appropriate View. Each controller corresponds to a distinct set of application functionality, ensuring the separation of concerns.

<pre>
├── AccountController.cs
├── CaseInfoController.cs
├── CaseWorkerController.cs
├── HomeController.cs
├── LandingPageController.cs
├── MapPageController.cs
├── SettingsController.cs
├── UserPageController.cs
</pre>

