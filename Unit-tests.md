# Account 
<pre>
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using NSubstitute;
using Xunit;
using Gruppe6_Kartverket.Mvc.Controllers;
using Gruppe6_Kartverket.Mvc.Models;
using Gruppe6_Kartverket.Mvc.Models.Database;
using Gruppe6_Kartverket.Mvc.Data;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Http;

namespace Gruppe6_Kartverket.Mvc.Tests.ControllerTests
{
    public class AccountControllerTests
    {
        private readonly UserManager<IdentityUser> _userManager;
        private readonly SignInManager<IdentityUser> _signInManager;
        private readonly ApplicationDbContext _dbContext;
        private readonly AccountController _controller;

        public AccountControllerTests()
        {
            _userManager = Substitute.For<UserManager<IdentityUser>>(
                Substitute.For<IUserStore<IdentityUser>>(), null, null, null, null, null, null, null, null);
            _signInManager = Substitute.For<SignInManager<IdentityUser>>(
                _userManager, Substitute.For<IHttpContextAccessor>(), Substitute.For<IUserClaimsPrincipalFactory<IdentityUser>>(), null, null, null, null);
            _dbContext = Substitute.For<ApplicationDbContext>(new DbContextOptions<ApplicationDbContext>());

            _controller = new AccountController(_userManager, _signInManager, _dbContext);
        }

        [Fact]
        public async Task LogOut_ReturnsRedirectToActionResult()
        {
            // Arrange - Set up the SignOutAsync method to return a completed task
            _signInManager.SignOutAsync().Returns(Task.CompletedTask);

            // Act - Call the LogOut method
            var result = await _controller.LogOut();

            // Assert - Check that the result is a RedirectToActionResult
            // and that it redirects to the LandingPage action
            var redirectToActionResult = Assert.IsType<RedirectToActionResult>(result);
            Assert.Equal("LandingPage", redirectToActionResult.ActionName);
            Assert.Equal("LandingPage", redirectToActionResult.ControllerName);
        }

        [Fact]
        public void LogIn_Get_ReturnsViewResult()
        {
            // Act - Call the LogIn method
            var result = _controller.LogIn();

            // Assert - Check that the result is a ViewResult
            Assert.IsType<ViewResult>(result);
        }

        [Fact]
        public async Task LogIn_Post_InvalidModel_ReturnsViewResult()
        {
            // Arrange - Add a model error
            _controller.ModelState.AddModelError("Email", "Required");

            // Act - Call the LogIn method
            var result = await _controller.LogIn(new LogInModel());

            // Assert - Check that the result is a ViewResult
            var viewResult = Assert.IsType<ViewResult>(result);
            Assert.IsType<LogInModel>(viewResult.Model);
        }

        [Fact]
        public void Register_Get_ReturnsViewResult()
        {
            // Act - Call the Register method
            var result = _controller.Register();

            // Assert - Check that the result is a ViewResult
            var viewResult = Assert.IsType<ViewResult>(result);
        }

        [Fact]
        public async Task Register_Post_InvalidModel_ReturnsViewResult()
        {
            // Arrange - Add a model error
            _controller.ModelState.AddModelError("Email", "Required");

            // Act - Call the Register method
            var result = await _controller.Register(new RegistrationFormModel());

            // Assert - Check that the result is a ViewResult
            // and that the model is passed back to the view
            var viewResult = Assert.IsType<ViewResult>(result);
            Assert.IsType<RegistrationFormModel>(viewResult.Model);
        }
    }
}
</pre>


# CaseInfo
<pre>
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using NSubstitute;
using System;
using System.Threading.Tasks;
using Xunit;
using Gruppe6_Kartverket.Mvc.Controllers;
using Gruppe6_Kartverket.Mvc.Data;
using Gruppe6_Kartverket.Mvc.Models.Database;
using Gruppe6_Kartverket.Mvc.Models.ViewModels;

public class CaseInfoControllerTests
{
    [Fact]
    // checks if CaseInfo action in CaseInfoController returns a ViewResult.
    public async Task CaseInfoReturnsCorrectView()
    {
        // Arrange - Creates an instance of the CaseInfoController.
        var unitUnderTest = SetupUnitUnderTest();
        var caseRecordId = 1;

        // Act - Calls the CaseInfo method on the controller
        var result = await unitUnderTest.CaseInfo(caseRecordId) as ViewResult;

        // Assert - Checks if the result is of type ViewResult
        Assert.NotNull(result);
        Assert.IsType<ViewResult>(result);
    }

    // SetupUnitUnderTest: Creates and returns an instance of the CaseInfoController with a mocked ApplicationDbContext.
    private static CaseInfoController SetupUnitUnderTest()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: "TestDatabase")
            .Options;

        var context = new ApplicationDbContext(options);

        // Seed the in-memory database with test data
        context.CaseRecords.Add(new CaseRecord
        {
            CaseRecordId = 1, 
            CaseDate = DateTime.Now,
            CaseTitle = "Test Case",
            CaseIssueType = "Issue Type",
            CaseDescription = "Description",
            CaseStatus = "Open",
            CaseLocation = new CaseLocation
            {
                LocationId = 1,
                GeoJSON = "{}",
                Municipality = "Test Municipality",
                County = "Test County"
            },
            User = CreateTestUser()
        });
        context.SaveChanges();

        return new CaseInfoController(context);
    }

    // Factory method to create a test user with dynamically generated values
    private static User CreateTestUser()
    {
        return new User
        {
            UserId = Guid.NewGuid(),
            UserName = "TestUser_" + Guid.NewGuid(),
            UserPassword = "TestPassword_" + Guid.NewGuid(),
            UserType = "TU" // Ensure this is a valid value for UserType
        };
    }
}
</pre>


# LandingPage
<pre>
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Logging;
using NSubstitute;
using Xunit;
using Gruppe6_Kartverket.Mvc.Controllers;
using Gruppe6_Kartverket.Mvc.Models;

public class LandingPageControllerTests
{
    [Fact]
    // checks if LandingPage action in LandingPageController returns a ViewResult.
    public void LandingPageReturnsCorrectView()
    {
        // Arrange - Creates an instance of the LandingPageController.
        var unitUnderTest = SetupUnitUnderTest();

        // Act - Calls the LandingPage method on the controller
        var result = unitUnderTest.LandingPage() as ViewResult;

        // Assert - Checks if the result is of type ViewResult and not null
        Assert.NotNull(result);
        Assert.IsType<ViewResult>(result);
    }

    [Fact]
    // checks if LinkPage action in LandingPageController returns a ViewResult.
    public void LinkPageReturnsCorrectView()
    {
        // Arrange - Creates an instance of the LandingPageController.
        var unitUnderTest = SetupUnitUnderTest();

        // Act - Calls the LinkPage method on the controller
        var result = unitUnderTest.LinkPage() as ViewResult;

        // Assert - Checks if the result is of type ViewResult and not null
        Assert.NotNull(result);
        Assert.IsType<ViewResult>(result);
    }

    [Fact]
    // checks if Error action in LandingPageController returns a ViewResult with an ErrorViewModel.
    public void ErrorReturnsCorrectViewWithModel()
    {
        // Arrange - Creates an instance of the LandingPageController.
        var unitUnderTest = SetupUnitUnderTest();
        unitUnderTest.ControllerContext = new ControllerContext
        {
            HttpContext = new DefaultHttpContext()
        };
        unitUnderTest.HttpContext.TraceIdentifier = "TestTraceIdentifier";

        // Act - Calls the Error method on the controller
        var result = unitUnderTest.Error() as ViewResult;

        // Assert - Checks if the result and model are not null and of correct type
        Assert.NotNull(result);
        Assert.NotNull(result.Model);
        Assert.IsType<ErrorViewModel>(result.Model);
    }

    // SetupUnitUnderTest: Creates and returns an instance of the LandingPageController.
    private static LandingPageController SetupUnitUnderTest()
    {
        var unitUnderTest = new LandingPageController
        {
            ControllerContext = new ControllerContext
            {
                HttpContext = new DefaultHttpContext()
            }
        };
        return unitUnderTest;
    }
}
</pre>


# MapPage
<pre>
using Gruppe6_Kartverket.Mvc.Controllers;
using Gruppe6_Kartverket.Mvc.Data;
using Gruppe6_Kartverket.Mvc.Models.Database;
using Gruppe6_Kartverket.Mvc.Models.ViewModels;
using Gruppe6_Kartverket.Mvc.Services;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using NSubstitute;
using System.Security.Claims;

public class MapPageControllerTests
{
    private readonly UserManager<IdentityUser> _userManager;
    private readonly ApplicationDbContext _dbContext;
    private readonly IKartverketApiService _kartverketApiService;
    private readonly MapPageController _controller;

    // Constructor to set up the controller and its dependencies
    public MapPageControllerTests()
    {
        _userManager = Substitute.For<UserManager<IdentityUser>>(
            Substitute.For<IUserStore<IdentityUser>>(), null, null, null, null, null, null, null, null);
        _dbContext = Substitute.For<ApplicationDbContext>(new DbContextOptions<ApplicationDbContext>());
        _kartverketApiService = Substitute.For<IKartverketApiService>();
        _controller = new MapPageController(_userManager, _dbContext, _kartverketApiService);
    }
    
    [Fact]
    // Test that the MapPage action returns a ViewResult
    public void MapPage_Get_ReturnsViewResult()
    {
        // Arrange - Set up a mock user
        var user = new ClaimsPrincipal(new ClaimsIdentity(new Claim[]
        {
            new Claim(ClaimTypes.Name, "testuser"),
            new Claim(ClaimTypes.NameIdentifier, "1"),
            new Claim("name", "testuser"),
        }, "mock"));

        // Set the controller's context to use the mock user
        _controller.ControllerContext = new ControllerContext
        {
            HttpContext = new DefaultHttpContext { User = user }
        };

        // Act - Call the MapPage action
        var result = _controller.MapPage();

        // Assert - Check that the result is a ViewResult and that the HideFooter property is set to true
        var viewResult = Assert.IsType<ViewResult>(result);
        Assert.True((bool?)viewResult.ViewData["HideFooter"] ?? false);
    }

    [Fact]
    public async Task MapPage_Post_InvalidModel_ReturnsViewWithModel()
    {
        // Arrange - Create a new CaseRegistrationModel and add a model error
        var model = new CaseRegistrationModel();
        _controller.ModelState.AddModelError("CaseTitle", "Required");

        // Act - Call the MapPage action
        var result = await _controller.MapPage(model);

        // Assert - Check that the result is a ViewResult
        // and that the model is passed back to the view
        var viewResult = Assert.IsType<ViewResult>(result);
        Assert.Equal(model, viewResult.Model);
    }

}
</pre>
# Test resultater:
![image](https://github.com/user-attachments/assets/0eaa1f73-ccb9-4165-b394-53cc98e4cd3c)