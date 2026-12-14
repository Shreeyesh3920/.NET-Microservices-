# ASP.NET MVC -- 30 Interview Questions with Detailed Answers

> **Scope:** These notes primarily cover **classic ASP.NET MVC 5 on .NET
> Framework** (the MVC model commonly used with ASP.NET Framework 4.x
> projects). The image also asks about MVC 6, so that answer explains
> the transition to ASP.NET Core MVC.
>
> **How to study:** Read the short definition first, then the Hinglish
> explanation, then understand the code. In an interview, start with the
> definition and explain the example in your own words.

------------------------------------------------------------------------

## Q1. What is MVC (Model View Controller)?

### Simple definition

MVC is an architectural design pattern that divides an application into
three main components: **Model, View, and Controller**. Each component
has a separate responsibility.

### Explanation (Hinglish)

MVC ka main purpose hai application ke code ko properly separate karna,
taaki business logic, UI aur request handling ek hi jagah mix na ho.

-   **Model:** Application ka data aur business rules represent karta
    hai. Example: `Employee`, `Product`, validation rules,
    database-related logic.
-   **View:** User ko HTML/UI dikhata hai. ASP.NET MVC mein generally
    `.cshtml` Razor view hoti hai.
-   **Controller:** Browser se request receive karta hai, required
    processing karta hai, Model/service ko call karta hai aur decide
    karta hai ki kaunsi View ya response return karna hai.

Typical flow:

1.  User browser mein `/Employee/Details/10` request karta hai.
2.  Routing decide karti hai ki `EmployeeController` ka `Details` action
    call hoga.
3.  Controller employee ID `10` ke basis par data retrieve karta hai.
4.  Controller data ko View ke saath bhejta hai.
5.  View HTML generate karti hai.
6.  Browser ko HTML response milta hai.

### Example

**Model -- Employee.cs**

``` csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Salary { get; set; }
}
```

**Controller -- EmployeeController.cs**

``` csharp
public class EmployeeController : Controller
{
    public ActionResult Details(int id)
    {
        var employee = new Employee
        {
            Id = id,
            Name = "Rahul",
            Salary = 45000
        };

        return View(employee);
    }
}
```

**View -- Details.cshtml**

``` cshtml
@model Employee

<h2>Employee Details</h2>
<p>Id: @Model.Id</p>
<p>Name: @Model.Name</p>
<p>Salary: @Model.Salary</p>
```

### Important interview points

-   MVC is a **design pattern / architectural pattern**, not a
    programming language.
-   It improves separation of concerns, maintainability and testability.
-   A Controller should coordinate work; it should not contain all
    business logic.
-   In a well-structured application, business logic is usually placed
    in service/domain layers rather than directly inside controllers.

------------------------------------------------------------------------

## Q2. Explain MVC application life cycle.

### Simple definition

The MVC application life cycle is the sequence of steps through which an
incoming HTTP request passes before an HTTP response is returned.

### Explanation (Hinglish)

Jab browser request bhejta hai, MVC directly View execute nahi karta.
Request multiple stages se pass hoti hai.

### Main stages

1.  **Application receives request:** IIS / ASP.NET pipeline receives
    the HTTP request.
2.  **Routing:** MVC routing URL ko match karke controller, action aur
    route values identify karti hai.
3.  **MVC handler and controller creation:** MVC request ko appropriate
    MVC handler tak bhejta hai. Controller factory required controller
    ka instance create karti hai.
4.  **Controller initialization:** Controller context and related
    information initialize hoti hai.
5.  **Authentication and authorization:** Application configuration and
    authorization filters ke through user access check ho sakta hai.
6.  **Model binding:** Route values, query-string values and form values
    ko action method ke parameters ya model properties mein convert kiya
    jata hai.
7.  **Action filters:** Action execute hone se pehle/baad filters run ho
    sakte hain.
8.  **Action execution:** Selected controller action execute hota hai.
9.  **Result execution:** ActionResult execute hota hai. Agar
    `ViewResult` hai, to View Engine view locate karke Razor rendering
    karta hai.
10. **Response returned:** Generated HTML/JSON/redirect etc. browser ko
    return hota hai.

### Example

``` csharp
public class EmployeeController : Controller
{
    public ActionResult Details(int id)
    {
        // Model binding converts route value "10" to int 10.
        return View();
    }
}
```

For URL `/Employee/Details/10`, conventional routing typically maps: -
Controller = `Employee` - Action = `Details` - id = `10`

### Remember

**Routing → Controller creation → Model binding → Filters → Action →
ActionResult execution → HTTP response**

Actual pipeline details can vary depending on configured modules,
filters and application settings. Authentication is not necessarily one
single fixed MVC stage; it can also be handled by the ASP.NET/IIS
pipeline.

------------------------------------------------------------------------

## Q3. List different return types of a controller action method.

### Simple definition

A controller action returns an `ActionResult` (or a type derived from
it) to tell MVC what kind of response should be produced.

### Common return types

  Return type               Purpose
  ------------------------- -------------------------------------
  `ViewResult`              Renders a full View
  `PartialViewResult`       Renders a Partial View
  `RedirectResult`          Redirects to a URL
  `RedirectToRouteResult`   Redirects using route values
  `JsonResult`              Returns JSON data
  `ContentResult`           Returns plain text or other content
  `FileResult`              Returns a file
  `HttpStatusCodeResult`    Returns an HTTP status code
  `EmptyResult`             Produces no response content

Most of these derive from `ActionResult`.

### Examples

**1. View**

``` csharp
public ActionResult Index()
{
    return View();
}
```

**2. Partial View**

``` csharp
public ActionResult EmployeeSummary()
{
    return PartialView("_EmployeeSummary");
}
```

**3. Redirect to another action**

``` csharp
public ActionResult Save()
{
    return RedirectToAction("Index");
}
```

**4. JSON**

``` csharp
public ActionResult GetEmployee()
{
    var employee = new { Id = 1, Name = "Rahul" };

    return Json(employee, JsonRequestBehavior.AllowGet);
}
```

In classic ASP.NET MVC, GET JSON requests are restricted by default to
reduce JSON hijacking risks. Use `AllowGet` only when appropriate.

**5. Content**

``` csharp
public ActionResult Message()
{
    return Content("Employee saved successfully.");
}
```

**6. File**

``` csharp
public ActionResult Download()
{
    byte[] data = System.IO.File.ReadAllBytes(
        Server.MapPath("~/Files/report.pdf"));

    return File(data, "application/pdf", "report.pdf");
}
```

**7. HTTP status**

``` csharp
public ActionResult NotFoundPage()
{
    return new HttpStatusCodeResult(404);
}
```

### Interview point

`ActionResult` is the common base abstraction. Returning `View()` is not
the same as returning HTML directly: MVC returns a `ViewResult`, which
is executed later to render the view.

------------------------------------------------------------------------

## Q4. Explain routing in MVC.

### Simple definition

Routing is the mechanism that maps an incoming URL to a controller
action and extracts values such as controller name, action name and ID.

### Explanation (Hinglish)

Routing decide karti hai ki URL aane par kaunsa controller aur kaunsa
action execute hona chahiye. Isse har URL ke liye separate physical
`.aspx` page banane ki zaroorat nahi hoti.

### Conventional routing

Classic MVC routes are commonly configured in
`App_Start/RouteConfig.cs`.

``` csharp
public class RouteConfig
{
    public static void RegisterRoutes(RouteCollection routes)
    {
        routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

        routes.MapRoute(
            name: "Default",
            url: "{controller}/{action}/{id}",
            defaults: new
            {
                controller = "Home",
                action = "Index",
                id = UrlParameter.Optional
            }
        );
    }
}
```

For `/Employee/Details/25`: - `controller` = Employee - `action` =
Details - `id` = 25

Controller:

``` csharp
public class EmployeeController : Controller
{
    public ActionResult Details(int id)
    {
        return Content("Employee ID: " + id);
    }
}
```

### Route registration

In `Global.asax`:

``` csharp
protected void Application_Start()
{
    AreaRegistration.RegisterAllAreas();
    RouteConfig.RegisterRoutes(RouteTable.Routes);
}
```

### Important points

-   Route order matters. More specific routes should generally be
    registered before broad routes.
-   Route constraints can restrict which values match.
-   Routing identifies the endpoint; model binding then converts route
    values into action parameters.
-   A route does not automatically guarantee that the action exists or
    that the user is authorized.

------------------------------------------------------------------------

## Q5. What are Filters in MVC?

### Simple definition

Filters are attributes or components that allow code to run at specific
points in the MVC request-processing pipeline, such as before or after
an action executes.

### Explanation (Hinglish)

Suppose har action ke liye logging, authorization ya exception handling
ka common code chahiye. Agar hum ye code har action mein likhenge to
duplication hoga. Filters se common behavior centrally apply kar sakte
hain.

### Main filter types in classic ASP.NET MVC

1.  **Authorization filters:** Check whether the current user is allowed
    to access a resource.
2.  **Action filters:** Run before and after an action method.
3.  **Result filters:** Run before and after an action result executes.
4.  **Exception filters:** Handle unhandled exceptions from
    action/result execution within their scope.

### Example

``` csharp
[Authorize]
public class EmployeeController : Controller
{
    public ActionResult Index()
    {
        return View();
    }
}
```

Only an authenticated/authorized user can access the controller, subject
to the configured authentication system.

### Registering a global filter

``` csharp
public class FilterConfig
{
    public static void RegisterGlobalFilters(
        GlobalFilterCollection filters)
    {
        filters.Add(new HandleErrorAttribute());
    }
}
```

And call `FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters)`
from `Application_Start`.

### Interview point

Filters are useful for cross-cutting concerns: authorization, logging,
caching, exception handling and common request behavior. They should not
become a place to hide core business logic.

------------------------------------------------------------------------

## Q6. What are Action Filters in MVC?

### Simple definition

An Action Filter is a filter that executes code before and/or after a
controller action method runs.

### Explanation (Hinglish)

Action Filter specifically action method ke around execute hota hai.
Example: action execute hone se pehle log karna ki kaunsa action call
hua, aur action complete hone ke baad execution time log karna.

In classic MVC 5, create a custom filter by inheriting from
`ActionFilterAttribute`.

### Example

``` csharp
public class LogActionAttribute : ActionFilterAttribute
{
    public override void OnActionExecuting(
        ActionExecutingContext filterContext)
    {
        // Runs before the action method.
        System.Diagnostics.Debug.WriteLine(
            "Action is starting: " +
            filterContext.ActionDescriptor.ActionName);
    }

    public override void OnActionExecuted(
        ActionExecutedContext filterContext)
    {
        // Runs after the action method.
        System.Diagnostics.Debug.WriteLine("Action has completed.");
    }
}
```

Apply it:

``` csharp
public class EmployeeController : Controller
{
    [LogAction]
    public ActionResult Index()
    {
        return View();
    }
}
```

### Important methods

-   `OnActionExecuting`: before action execution.
-   `OnActionExecuted`: after action execution.
-   `OnResultExecuting`: before result execution.
-   `OnResultExecuted`: after result execution.

The last two are result-filter hooks inherited from the same attribute
base class.

### Action Filter vs other filters

Action filters focus on action execution. Authorization filters run for
access checks, result filters wrap result execution, and exception
filters handle eligible unhandled exceptions.

------------------------------------------------------------------------

## Q7. What is Partial View in MVC?

### Simple definition

A Partial View is a reusable piece of a View that renders a portion of
HTML instead of a complete page.

### Explanation (Hinglish)

Agar multiple pages par same UI component dikhana hai, jaise employee
details, address section, menu ya notification panel, to same HTML
baar-baar likhne ki jagah Partial View bana sakte hain.

Partial View usually has a name starting with `_`, for example
`_EmployeeDetails.cshtml`. Underscore naming is a convention, not a
strict requirement.

### Example

\*\*\_EmployeeDetails.cshtml\*\*

``` cshtml
@model Employee

<div class="employee-card">
    <h3>@Model.Name</h3>
    <p>Employee ID: @Model.Id</p>
</div>
```

**Index.cshtml**

``` cshtml
@model Employee

<h2>Employee Page</h2>

@Html.Partial("_EmployeeDetails", Model)
```

Controller:

``` csharp
public ActionResult Index()
{
    var employee = new Employee
    {
        Id = 10,
        Name = "Amit"
    };

    return View(employee);
}
```

### `Html.Partial` vs `Html.RenderPartial`

-   `Html.Partial()` returns an `MvcHtmlString`, so it can be used
    inside an expression.
-   `Html.RenderPartial()` writes directly to the response output and
    returns `void`.

``` cshtml
@Html.Partial("_EmployeeDetails", Model)

@{ Html.RenderPartial("_EmployeeDetails", Model); }
```

### Partial View vs Layout

A Layout defines the common outer page structure (header, navigation,
footer). A Partial View defines a reusable section/component inside a
page.

------------------------------------------------------------------------

## Q8. Difference between TempData, ViewData and ViewBag.

### Simple definition

All three are used to pass data from a controller to a View, but they
differ in lifetime and access style.

  ---------------------------------------------------------------------------------
  Feature           ViewData               ViewBag           TempData
  ----------------- ---------------------- ----------------- ----------------------
  Type              `ViewDataDictionary`   Dynamic wrapper   `TempDataDictionary`
                                           over ViewData     

  Access            Dictionary key         Dynamic property  Dictionary key

  Lifetime          Current request        Current request   Usually available
                                                             until read, commonly
                                                             across a redirect

  Type safety       No; casting may be     No; dynamic       No; casting may be
                    needed                                   needed

  Common use        Controller to View     Controller to     Temporary message
                                           View              across redirect
  ---------------------------------------------------------------------------------

### Explanation (Hinglish)

-   **ViewData:** Dictionary jaisa hai. Key-value pair store karte hain.
    Value read karte waqt type cast karna pad sakta hai.
-   **ViewBag:** ViewData ka dynamic wrapper hai. Syntax easy hai, lekin
    compile-time type checking nahi hoti.
-   **TempData:** Mostly redirect ke baad next request mein message pass
    karne ke liye use hota hai. Example: record save hone ke baad
    success message show karna.

### Examples

**Controller**

``` csharp
public ActionResult Index()
{
    ViewData["Message"] = "Welcome using ViewData";
    ViewBag.Title = "Employee Page";
    return View();
}

[HttpPost]
public ActionResult Save()
{
    TempData["Success"] = "Employee saved successfully.";
    return RedirectToAction("Index");
}
```

**View**

``` cshtml
<p>@ViewData["Message"]</p>
<h2>@ViewBag.Title</h2>
```

On the redirected Index view:

``` cshtml
@if (TempData["Success"] != null)
{
    <div class="alert alert-success">
        @TempData["Success"]
    </div>
}
```

### TempData: Peek and Keep

By default, reading a TempData item marks it for removal after the
request.

``` csharp
var message = TempData["Success"]; // read; normally consumed
```

To read without consuming:

``` csharp
var message = TempData.Peek("Success");
```

To retain an item for another request:

``` csharp
TempData.Keep("Success");
```

### Interview point

For complex data and strong compile-time checking, prefer a strongly
typed ViewModel rather than putting lots of values in ViewBag/ViewData.

------------------------------------------------------------------------

## Q9. What are HTML Helpers in MVC?

### Simple definition

HTML Helpers are methods used in Razor Views to generate HTML elements
such as links, forms, labels, text boxes and validation messages.

### Explanation (Hinglish)

View mein manually HTML likh sakte hain, lekin HTML Helpers MVC ke model
aur routing ke saath integrate hote hain. Isse strongly typed controls
aur validation messages generate karna easier hota hai.

### Common HTML Helpers

``` cshtml
@Html.LabelFor(m => m.Name)
@Html.TextBoxFor(m => m.Name)
@Html.PasswordFor(m => m.Password)
@Html.HiddenFor(m => m.Id)
@Html.CheckBoxFor(m => m.IsActive)
@Html.ValidationMessageFor(m => m.Name)
@Html.ValidationSummary()
@Html.ActionLink("View Employees", "Index", "Employee")
```

### Example

Model:

``` csharp
public class EmployeeViewModel
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

View:

``` cshtml
@model EmployeeViewModel

@using (Html.BeginForm("Save", "Employee", FormMethod.Post))
{
    @Html.HiddenFor(m => m.Id)

    @Html.LabelFor(m => m.Name)
    @Html.TextBoxFor(m => m.Name)
    @Html.ValidationMessageFor(m => m.Name)

    <button type="submit">Save</button>
}
```

### Strongly typed vs non-strongly typed helpers

-   `TextBox("Name")` uses a string field name.
-   `TextBoxFor(m => m.Name)` uses a lambda expression and is strongly
    typed.

Strongly typed helpers provide better refactoring support and work
naturally with model metadata and validation.

### HTML Helpers vs Tag Helpers

Tag Helpers are an ASP.NET Core feature. Classic MVC 5 primarily uses
HTML Helpers and Razor syntax.

------------------------------------------------------------------------

## Q10. Explain attribute-based routing in MVC.

### Simple definition

Attribute routing allows routes to be defined directly on controller
classes and action methods using route attributes, instead of defining
every route centrally.

### Explanation (Hinglish)

Conventional routing mein URL pattern `RouteConfig.cs` mein define hota
hai. Attribute routing mein hum controller/action ke upar hi URL define
kar sakte hain. Complex URLs ko manage karna easier hota hai.

### Enable attribute routing

In classic MVC 5:

``` csharp
public static void RegisterRoutes(RouteCollection routes)
{
    routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

    routes.MapMvcAttributeRoutes();

    routes.MapRoute(
        name: "Default",
        url: "{controller}/{action}/{id}",
        defaults: new
        {
            controller = "Home",
            action = "Index",
            id = UrlParameter.Optional
        }
    );
}
```

### Example

``` csharp
[RoutePrefix("employees")]
public class EmployeeController : Controller
{
    [Route("")]
    public ActionResult Index()
    {
        return View();
    }

    [Route("{id:int}")]
    public ActionResult Details(int id)
    {
        return Content("Employee ID: " + id);
    }

    [Route("department/{departmentId:int}")]
    public ActionResult ByDepartment(int departmentId)
    {
        return Content("Department ID: " + departmentId);
    }
}
```

URLs: - `/employees` - `/employees/10` - `/employees/department/5`

### Route constraints

`{id:int}` means the route segment must be an integer. If it is not,
this route will not match.

### Interview point

Attribute routing is useful when routes should be close to the actions
they map to, especially for REST-style URLs. It can coexist with
conventional routing.

------------------------------------------------------------------------

## Q11. Difference between View and Partial View.

### Simple definition

A View represents a complete page response, while a Partial View
represents a reusable section of a page.

  -----------------------------------------------------------------------
  View                                Partial View
  ----------------------------------- -----------------------------------
  Usually represents a complete page  Represents a section/component

  Commonly uses a Layout              Usually does not define/use a page
                                      Layout

  Can contain page-level structure    Contains only the required
                                      section's markup

  Returned using `View()`             Returned using `PartialView()` or
                                      rendered by a helper

  Example: Employee Index page        Example: Employee card/list section
  -----------------------------------------------------------------------

### Explanation (Hinglish)

View ko full page samjho: header, body, footer etc. Layout common outer
structure provide karta hai. Partial View page ka ek chhota reusable
part hai, jaise employee card.

### Example

Controller:

``` csharp
public ActionResult Index()
{
    return View();
}

public ActionResult EmployeeCard()
{
    return PartialView("_EmployeeCard");
}
```

View:

``` cshtml
<h1>Employee Directory</h1>
@Html.Partial("_EmployeeCard")
```

### Important clarification

A Partial View does not automatically mean AJAX. It can be rendered as
part of a normal page response or returned separately from an action and
loaded through AJAX.

------------------------------------------------------------------------

## Q12. Explain Areas in MVC.

### Simple definition

Areas are a way to divide a large MVC application into smaller
functional sections, each with its own controllers, views and routes.

### Explanation (Hinglish)

Suppose application mein Admin, HR, Sales aur Customer modules hain.
Saare controllers ek hi folder mein rakhne se project messy ho sakta
hai. Areas se module-wise organization kar sakte hain.

### Example folder structure

``` text
MyApplication
│
├── Areas
│   ├── Admin
│   │   ├── Controllers
│   │   │   └── DashboardController.cs
│   │   ├── Views
│   │   │   └── Dashboard
│   │   │       └── Index.cshtml
│   │   └── AdminAreaRegistration.cs
│   │
│   └── HR
│       ├── Controllers
│       ├── Views
│       └── HRAreaRegistration.cs
│
├── Controllers
├── Models
├── Views
└── App_Start
```

### Area registration

``` csharp
public class AdminAreaRegistration : AreaRegistration
{
    public override string AreaName
    {
        get { return "Admin"; }
    }

    public override void RegisterArea(AreaRegistrationContext context)
    {
        context.MapRoute(
            "Admin_default",
            "Admin/{controller}/{action}/{id}",
            new
            {
                action = "Index",
                id = UrlParameter.Optional
            }
        );
    }
}
```

Areas are registered through:

``` csharp
AreaRegistration.RegisterAllAreas();
```

### URL example

`/Admin/Dashboard/Index`

### Interview point

Areas provide logical organization and route separation. They are not
separate applications by themselves; they are sections within the same
MVC application.

------------------------------------------------------------------------

## Q13. Explain the concept of MVC Scaffolding.

### Simple definition

Scaffolding is a code-generation feature that creates common application
files, such as controllers and views, based on a Model or Entity
Framework context.

### Explanation (Hinglish)

Suppose Employee CRUD functionality banana hai. Manually Index, Create,
Edit, Details, Delete actions aur unki Views likhne mein time lagega.
Scaffolding initial boilerplate code generate kar deta hai.

### Typical generated CRUD actions

-   Index -- list records
-   Details -- show one record
-   Create -- display form and save record
-   Edit -- display and update form
-   Delete -- confirm and delete record

### Example model

``` csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Salary { get; set; }
}
```

Using Visual Studio's MVC Controller with views, using Entity Framework
scaffolding, you can generate an `EmployeeController` and corresponding
views.

A generated controller may contain:

``` csharp
public ActionResult Index()
{
    return View(db.Employees.ToList());
}

public ActionResult Details(int id)
{
    Employee employee = db.Employees.Find(id);

    if (employee == null)
        return HttpNotFound();

    return View(employee);
}
```

### Advantages

-   Saves time for repetitive CRUD code.
-   Gives a working starting point.
-   Helps developers understand standard MVC structure.

### Limitations

-   Generated code may need modification for business rules, security
    and performance.
-   Do not blindly expose every database field to the UI.
-   Validate input and enforce authorization on the server.
-   Scaffolding is a starting point, not a substitute for application
    design.

------------------------------------------------------------------------

## Q14. What are Route Constraints in MVC?

### Simple definition

Route constraints restrict which URL values are accepted by a route.

### Explanation (Hinglish)

Agar route mein `id` integer hona chahiye, to constraint laga sakte
hain. Isse `/Employee/Details/abc` route match nahi karega, while
`/Employee/Details/10` match karega.

### Common inline constraints

``` csharp
routes.MapRoute(
    name: "EmployeeDetails",
    url: "Employee/Details/{id}",
    defaults: new { controller = "Employee", action = "Details" },
    constraints: new { id = @"\d+" }
);
```

Here `\d+` means one or more digits.

In attribute routing:

``` csharp
[Route("employees/{id:int}")]
public ActionResult Details(int id)
{
    return View();
}
```

Other common constraints include: - `int` - `bool` - `datetime` -
`decimal` - `guid` - `min`, `max`, `range` - `alpha` - `regex`

### Example

``` csharp
[Route("orders/{id:int:min(1)}")]
public ActionResult Details(int id)
{
    return Content("Order ID: " + id);
}
```

This route requires an integer ID of at least 1.

### Important point

A route constraint decides whether a route matches. It is not a
replacement for business validation or authorization. For example,
`id:int` does not prove that the order exists or that the current user
can view it.

------------------------------------------------------------------------

## Q15. What happens if you return a View from a controller action, but the corresponding .cshtml file is missing? How would MVC handle it?

### Simple definition

MVC's View Engine tries to locate the requested view. If the view cannot
be found, MVC throws an `InvalidOperationException` indicating that the
view or its master/layout could not be found.

### Explanation (Hinglish)

For example:

``` csharp
public ActionResult Index()
{
    return View();
}
```

MVC convention ke according `Index` action ke liye generally ye location
check hoti hai:

``` text
Views/ControllerName/Index.cshtml
```

Agar file missing hai, View Engine configured view locations mein search
karega. Agar kahin bhi nahi milti, to runtime error aayega.

### Example error (typical)

``` text
The view 'Index' or its master was not found or no view engine supports the searched locations.
```

### How to fix

1.  Ensure the `.cshtml` file exists.
2.  Ensure the folder name matches the controller name.
3.  Check the view name and spelling.
4.  If the view is in a custom location, return the correct view path.

``` csharp
return View("~/Views/Shared/CustomIndex.cshtml");
```

### Interview point

`return View()` does not immediately render the HTML at the line where
it is called. It creates a `ViewResult`; the MVC result-execution stage
later asks the View Engine to locate and render the view.

------------------------------------------------------------------------

## Q16. What is Bundling and Minification in MVC?

### Simple definition

Bundling combines multiple CSS or JavaScript files into fewer bundles,
while minification removes unnecessary characters from those files to
reduce their size.

### Explanation (Hinglish)

Suppose page 10 JavaScript files aur 5 CSS files load kar raha hai. Har
file ke liye separate request ho sakti hai. Bundling files combine karta
hai, aur minification spaces, comments aur unnecessary characters remove
karke file size reduce karti hai.

### Example -- BundleConfig.cs

``` csharp
public class BundleConfig
{
    public static void RegisterBundles(BundleCollection bundles)
    {
        bundles.Add(new ScriptBundle("~/bundles/jquery")
            .Include("~/Scripts/jquery-{version}.js"));

        bundles.Add(new ScriptBundle("~/bundles/app")
            .Include("~/Scripts/app.js",
                     "~/Scripts/employee.js"));

        bundles.Add(new StyleBundle("~/Content/css")
            .Include("~/Content/site.css",
                     "~/Content/employee.css"));
    }
}
```

Register it in `Application_Start`:

``` csharp
BundleConfig.RegisterBundles(BundleTable.Bundles);
```

Use in a Razor View:

``` cshtml
@Scripts.Render("~/bundles/jquery")
@Scripts.Render("~/bundles/app")
@Styles.Render("~/Content/css")
```

### Enable/disable optimization

``` csharp
BundleTable.EnableOptimizations = true;
```

Typically, optimization is enabled in production and disabled during
local debugging, depending on the application's configuration.

### Benefits

-   Fewer browser requests in many cases.
-   Smaller transferred files.
-   Faster page loading, especially on slower networks.

### Important point

Bundling/minification is not the same as code compression at the
server/network layer. It changes the generated CSS/JS bundles. Modern
HTTP/2 and build pipelines can change the performance trade-offs, but
the MVC feature is still a common interview topic.

------------------------------------------------------------------------

## Q17. What is Validation Summary in MVC?

### Simple definition

Validation Summary displays validation error messages for a model or
form in one place.

### Explanation (Hinglish)

Suppose form mein Name, Email aur Age fields hain. Agar multiple fields
invalid hain, to har field ke paas message dikhane ke alawa form ke top
par saare errors ek jagah show kar sakte hain. Ye `ValidationSummary()`
karta hai.

### Model

``` csharp
public class EmployeeViewModel
{
    [Required(ErrorMessage = "Name is required.")]
    public string Name { get; set; }

    [Required(ErrorMessage = "Email is required.")]
    [EmailAddress(ErrorMessage = "Enter a valid email.")]
    public string Email { get; set; }
}
```

### View

``` cshtml
@model EmployeeViewModel

@using (Html.BeginForm())
{
    @Html.ValidationSummary(false, "", new { @class = "text-danger" })

    @Html.LabelFor(m => m.Name)
    @Html.TextBoxFor(m => m.Name)
    @Html.ValidationMessageFor(m => m.Name)

    @Html.LabelFor(m => m.Email)
    @Html.TextBoxFor(m => m.Email)
    @Html.ValidationMessageFor(m => m.Email)

    <button type="submit">Submit</button>
}
```

### `ValidationSummary` overload behavior

-   `ValidationSummary()` / `ValidationSummary(true)`: commonly displays
    model-level errors only.
-   `ValidationSummary(false)`: displays property-level errors as well
    as model-level errors.

### Interview point

`ValidationSummary` only displays errors that have been added to
`ModelState`. It does not itself validate the model.

------------------------------------------------------------------------

## Q18. What is Database First Approach in MVC using Entity Framework?

### Simple definition

Database First is an Entity Framework approach in which the database
already exists, and entity classes and mapping information are generated
from that database.

### Explanation (Hinglish)

Agar database pehle se bana hua hai --- tables, columns, relationships,
stored procedures --- aur humein us database ke basis par .NET
application develop karni hai, to Database First approach use kar sakte
hain.

### Typical workflow in classic EF designer-based projects

1.  Create/open the ASP.NET MVC project.
2.  Add an ADO.NET Entity Data Model (`.edmx`).
3.  Select **EF Designer from database**.
4.  Configure the database connection.
5.  Select tables, views and stored procedures to include.
6.  Visual Studio generates entity classes and a DbContext/model
    mapping.
7.  Use the generated context in controllers or, preferably, a
    service/repository layer.

### Example usage

``` csharp
public class EmployeeController : Controller
{
    private readonly CompanyEntities db = new CompanyEntities();

    public ActionResult Index()
    {
        var employees = db.Employees.ToList();
        return View(employees);
    }
}
```

### Database First vs Code First

  -----------------------------------------------------------------------
  Database First                      Code First
  ----------------------------------- -----------------------------------
  Database exists first               Classes are designed first

  Model is generated from database    Database schema can be
                                      created/updated from model and
                                      migrations

  Useful with an existing database    Useful when development starts from
                                      code/domain model

  EDMX is common in older EF          Fluent API / Data Annotations and
  workflows                           migrations are common
  -----------------------------------------------------------------------

### Important version note

The `.edmx` designer workflow is associated with Entity Framework 6 and
earlier tooling. EF Core does not use the same EDMX designer workflow;
it commonly supports reverse engineering/scaffolding entity classes and
a DbContext from an existing database.

------------------------------------------------------------------------

## Q19. What are the folders in an MVC application solution?

### Simple definition

An MVC project contains folders that organize controllers, models,
views, configuration and static content.

### Common classic ASP.NET MVC project structure

``` text
MyMvcApplication
│
├── App_Data
├── App_Start
│   ├── BundleConfig.cs
│   ├── FilterConfig.cs
│   ├── RouteConfig.cs
│   └── WebApiConfig.cs       (if Web API is included)
│
├── Content
│   ├── site.css
│   └── bootstrap.css
│
├── Controllers
│   ├── HomeController.cs
│   └── EmployeeController.cs
│
├── Models
│   ├── Employee.cs
│   └── EmployeeViewModel.cs
│
├── Scripts
│   ├── jquery.js
│   └── app.js
│
├── Views
│   ├── Home
│   │   └── Index.cshtml
│   ├── Employee
│   │   └── Index.cshtml
│   ├── Shared
│   │   ├── _Layout.cshtml
│   │   └── Error.cshtml
│   └── Web.config
│
├── Global.asax
└── Web.config
```

### Folder purpose

-   **Controllers:** Contains controller classes that handle incoming
    requests and return results.
-   **Models:** Contains domain models, data models and ViewModels.
    Large applications may separate these into other projects/layers.
-   **Views:** Contains Razor `.cshtml` files.
-   **Views/Shared:** Contains views shared by multiple controllers,
    such as `_Layout.cshtml` and shared error pages.
-   **App_Start:** Contains startup configuration classes for routes,
    filters, bundles and related features.
-   **Content:** Commonly contains CSS, images and other static content.
-   **Scripts:** Commonly contains JavaScript libraries and application
    scripts.
-   **App_Data:** Used for local data files such as databases; it is not
    a general-purpose folder for all application data.
-   **Areas:** Optional folder for functional modules such as Admin or
    HR.
-   **Global.asax:** Application-level event entry point, commonly used
    to register MVC configuration at application startup.
-   **Web.config:** Contains application and framework configuration.

### Interview point

This is the common Visual Studio classic MVC template structure. Real
projects may add folders such as Services, Repositories, Infrastructure,
DTOs and ViewModels, or split them into separate class-library projects.

------------------------------------------------------------------------

## Q20. What are the methods of handling an Error in MVC?

### Simple definition

Errors in MVC can be handled using try-catch blocks, exception filters,
global error handling, custom error configuration and logging.

### Explanation (Hinglish)

Application mein exception aa sakta hai --- database unavailable, null
reference, file missing, etc. Humein user ko technical stack trace nahi
dikhana chahiye. Error log karna chahiye aur user ko meaningful error
page/response dena chahiye.

### 1. try-catch

Use when you can handle a specific failure locally.

``` csharp
public ActionResult Details(int id)
{
    try
    {
        var employee = GetEmployee(id);

        if (employee == null)
            return HttpNotFound();

        return View(employee);
    }
    catch (Exception ex)
    {
        // Log ex using the application's logging framework.
        return View("Error");
    }
}
```

Do not catch every exception just to hide it. Handle exceptions you can
meaningfully recover from, and log unexpected failures.

### 2. HandleError attribute

``` csharp
[HandleError]
public class EmployeeController : Controller
{
}
```

Or register globally:

``` csharp
filters.Add(new HandleErrorAttribute());
```

Classic MVC's `HandleErrorAttribute` has configuration requirements and
commonly handles eligible unhandled exceptions by displaying an error
view. It is not a replacement for complete production error handling and
logging.

### 3. Custom exception filter

``` csharp
public class CustomExceptionFilter : HandleErrorAttribute
{
    public override void OnException(ExceptionContext filterContext)
    {
        // Log the exception here.

        filterContext.ExceptionHandled = true;
        filterContext.Result = new ViewResult
        {
            ViewName = "Error"
        };
    }
}
```

Register it globally or apply it where appropriate. Production code
should avoid swallowing important exception details and should log
correlation/request information.

### 4. Custom errors in Web.config

``` xml
<system.web>
  <customErrors mode="On" defaultRedirect="~/Error/Index">
    <error statusCode="404" redirect="~/Error/NotFound" />
  </customErrors>
</system.web>
```

### 5. Logging

Use a logging framework such as log4net, NLog, Serilog (where
supported/configured), or an organization's standard logging system. Log
the exception details securely; do not expose stack traces or secrets to
end users.

### Interview point

A good error-handling strategy includes logging, user-friendly error
responses, correct HTTP status codes, and not exposing sensitive
internal details.

------------------------------------------------------------------------

## Q21. How can we pass data from Controller to View in MVC?

### Simple definition

A controller can pass data to a View using a strongly typed
Model/ViewModel, ViewData, ViewBag or TempData.

### Explanation (Hinglish)

Controller data prepare karta hai aur View ko bhejta hai. Kaunsa method
use karna hai, wo data ke type aur lifetime par depend karta hai.

### 1. Strongly typed Model (recommended for page data)

Controller:

``` csharp
public ActionResult Details()
{
    var employee = new Employee
    {
        Id = 10,
        Name = "Rahul"
    };

    return View(employee);
}
```

View:

``` cshtml
@model Employee

<h2>@Model.Name</h2>
```

### 2. ViewData

``` csharp
public ActionResult Index()
{
    ViewData["Message"] = "Hello from controller";
    return View();
}
```

``` cshtml
<p>@ViewData["Message"]</p>
```

### 3. ViewBag

``` csharp
public ActionResult Index()
{
    ViewBag.Message = "Hello from ViewBag";
    return View();
}
```

``` cshtml
<p>@ViewBag.Message</p>
```

### 4. TempData

``` csharp
public ActionResult Save()
{
    TempData["Message"] = "Saved successfully";
    return RedirectToAction("Index");
}
```

``` cshtml
<p>@TempData["Message"]</p>
```

### Which should you use?

-   Use a **strongly typed ViewModel** for the main data required by a
    page.
-   Use ViewBag/ViewData for small additional values, such as a page
    title or dropdown options (though a ViewModel is often cleaner).
-   Use TempData for short-lived messages across a redirect.

------------------------------------------------------------------------

## Q22. What is ViewStart?

### Simple definition

`_ViewStart.cshtml` is a Razor file that runs before a full View is
rendered and is commonly used to set the Layout for Views in its folder
hierarchy.

### Explanation (Hinglish)

Agar har View mein manually ye likhna pade:

``` cshtml
@{
    Layout = "~/Views/Shared/_Layout.cshtml";
}
```

to duplication hoga. `_ViewStart.cshtml` mein Layout set kar do, to uske
scope mein aane wali Views us Layout ko use kar sakti hain.

### Example -- Views/\_ViewStart.cshtml

``` cshtml
@{
    Layout = "~/Views/Shared/_Layout.cshtml";
}
```

### Folder-level ViewStart

``` text
Views
├── _ViewStart.cshtml
├── Shared
│   └── _Layout.cshtml
└── Admin
    ├── _ViewStart.cshtml
    └── Dashboard.cshtml
```

An Area or nested folder can have its own `_ViewStart.cshtml` to
configure a different Layout for that scope.

### Important points

-   `_ViewStart.cshtml` is not itself a View shown to the user.
-   It is used to set common Razor View settings, especially Layout.
-   A View can override the Layout by assigning a different value.
-   Partial Views generally do not use the normal full-view layout
    behavior.

------------------------------------------------------------------------

## Q23. What are Data Annotation Validator Attributes in MVC?

### Simple definition

Data Annotation attributes are attributes applied to model properties to
define validation rules and metadata.

### Explanation (Hinglish)

Validation rules ko controller mein manually baar-baar likhne ki jagah
Model properties par attributes laga sakte hain. MVC model validation ke
time in rules ko check karta hai.

### Common validation attributes

  Attribute                       Purpose
  ------------------------------- ------------------------------
  `[Required]`                    Value is required
  `[StringLength]`                Limits string length
  `[MinLength]` / `[MaxLength]`   Minimum/maximum length
  `[Range]`                       Restricts numeric/date range
  `[RegularExpression]`           Checks a regex pattern
  `[EmailAddress]`                Validates email format
  `[Compare]`                     Compares two properties
  `[Phone]`                       Validates phone-like format
  `[Url]`                         Validates URL format

### Example

``` csharp
using System.ComponentModel.DataAnnotations;

public class RegisterViewModel
{
    [Required(ErrorMessage = "Name is required.")]
    [StringLength(50, MinimumLength = 2)]
    public string Name { get; set; }

    [Required]
    [EmailAddress(ErrorMessage = "Invalid email address.")]
    public string Email { get; set; }

    [Range(18, 60, ErrorMessage = "Age must be between 18 and 60.")]
    public int Age { get; set; }

    [Required]
    [StringLength(20, MinimumLength = 8)]
    public string Password { get; set; }

    [Compare("Password", ErrorMessage = "Passwords do not match.")]
    public string ConfirmPassword { get; set; }
}
```

### Controller validation

``` csharp
[HttpPost]
public ActionResult Register(RegisterViewModel model)
{
    if (ModelState.IsValid)
    {
        // Save/register the user.
        return RedirectToAction("Success");
    }

    return View(model);
}
```

### Client-side and server-side validation

With the required unobtrusive validation scripts configured, MVC can
generate client-side validation metadata. But client-side validation can
be bypassed, so always validate on the server using
`ModelState.IsValid`.

### Custom validation

You can create a custom attribute by inheriting from
`ValidationAttribute` and overriding `IsValid`.

------------------------------------------------------------------------

## Q24. How can we create a Custom Error Page in MVC?

### Simple definition

A custom error page is a user-friendly page displayed when the
application encounters an error or a particular HTTP status code.

### Explanation (Hinglish)

Default error page user-friendly nahi ho sakta, aur kabhi technical
details expose kar sakta hai. Isliye hum custom 404, 500 ya general
error page bana sakte hain.

### Step 1: Create ErrorController

``` csharp
public class ErrorController : Controller
{
    public ActionResult Index()
    {
        Response.StatusCode = 500;
        return View();
    }

    public ActionResult NotFound()
    {
        Response.StatusCode = 404;
        return View();
    }
}
```

### Step 2: Create Views

Create:

``` text
Views/Error/Index.cshtml
Views/Error/NotFound.cshtml
```

Example `NotFound.cshtml`:

``` cshtml
<h1>Page not found</h1>
<p>The page you are looking for does not exist.</p>
<a href="@Url.Action("Index", "Home")">Go to Home</a>
```

### Step 3: Configure Web.config

``` xml
<system.web>
  <customErrors mode="On" defaultRedirect="~/Error/Index">
    <error statusCode="404" redirect="~/Error/NotFound" />
  </customErrors>
</system.web>
```

### Important details

-   `mode="On"` enables custom errors for remote users.
-   `mode="RemoteOnly"` shows detailed errors locally and custom errors
    remotely.
-   `mode="Off"` disables ASP.NET custom errors and may expose detailed
    error information; avoid this in production.
-   IIS also has its own `httpErrors` configuration. Depending on
    hosting and pipeline settings, IIS may replace an
    application-generated error response.
-   Make sure the custom error action itself does not cause another
    error.
-   Log the original exception; show users a safe message.

### Interview point

A custom error page improves user experience, but proper logging and
correct status codes are equally important.

------------------------------------------------------------------------

## Q25. What is Server-Side Validation in MVC?

### Simple definition

Server-side validation means validating submitted data on the server
before processing or saving it.

### Explanation (Hinglish)

Browser-side JavaScript validation user experience ke liye helpful hai,
lekin user JavaScript disable kar sakta hai ya direct Postman se request
bhej sakta hai. Isliye server par validation compulsory hai.

### Example using Data Annotations

Model:

``` csharp
public class EmployeeViewModel
{
    [Required]
    public string Name { get; set; }

    [Range(10000, 200000)]
    public decimal Salary { get; set; }
}
```

Controller:

``` csharp
[HttpPost]
[ValidateAntiForgeryToken]
public ActionResult Create(EmployeeViewModel model)
{
    if (!ModelState.IsValid)
    {
        return View(model);
    }

    // Only valid data reaches this point.
    // Save employee using a service/repository.
    return RedirectToAction("Index");
}
```

View:

``` cshtml
@model EmployeeViewModel

@using (Html.BeginForm())
{
    @Html.AntiForgeryToken()

    @Html.TextBoxFor(m => m.Name)
    @Html.ValidationMessageFor(m => m.Name)

    @Html.TextBoxFor(m => m.Salary)
    @Html.ValidationMessageFor(m => m.Salary)

    <button type="submit">Save</button>
}
```

### How ModelState works

1.  Model binder maps request values to the model.
2.  MVC runs model validation.
3.  Validation errors are stored in `ModelState`.
4.  `ModelState.IsValid` tells you whether model binding and validation
    succeeded.
5.  If invalid, return the View with the model so errors can be
    displayed.

### Important distinction

-   **Client-side validation:** Runs in the browser; improves user
    experience.
-   **Server-side validation:** Runs on the server; must be trusted.
-   **Business validation:** Rules such as "employee code must be
    unique" or "user cannot approve their own request." These may
    require database/service checks and are not always expressible
    through simple Data Annotations.

------------------------------------------------------------------------

## Q26. What are Exception Filters in MVC?

### Simple definition

Exception Filters handle unhandled exceptions that occur during action
execution or result execution within the filter pipeline.

### Explanation (Hinglish)

Suppose controller action mein unhandled exception aa gaya. Har action
mein try-catch likhne ke bajaye exception filter se common
handling/logging kar sakte hain.

### Create a custom exception filter

``` csharp
public class CustomExceptionFilter : FilterAttribute, IExceptionFilter
{
    public void OnException(ExceptionContext filterContext)
    {
        if (filterContext.ExceptionHandled)
            return;

        // Log the exception securely here.

        filterContext.ExceptionHandled = true;
        filterContext.Result = new ViewResult
        {
            ViewName = "Error"
        };
    }
}
```

Apply to controller:

``` csharp
[CustomExceptionFilter]
public class EmployeeController : Controller
{
    public ActionResult Index()
    {
        throw new Exception("Something went wrong.");
    }
}
```

Or register it globally:

``` csharp
GlobalFilters.Filters.Add(new CustomExceptionFilter());
```

### Important points

-   Exception filters are for unhandled exceptions in the MVC
    action/result filter pipeline.
-   They do not catch every possible error in the entire application or
    every error that occurs before MVC handles the request.
-   They do not replace logging or application-level error handling.
-   In production, do not display raw exception messages or stack traces
    to users.

### Exception Filter vs Action Filter

Action filters run before/after an action. Exception filters run when an
eligible unhandled exception occurs.

------------------------------------------------------------------------

## Q27. Explain RenderSection in MVC.

### Simple definition

`RenderSection` is a Razor Layout method that defines a named
placeholder where individual Views can inject page-specific content.

### Explanation (Hinglish)

Layout mein common header, footer aur navigation hota hai. Lekin kisi
specific page ko extra JavaScript ya CSS chahiye ho sakta hai. Har page
ke liye Layout change nahi karna. `RenderSection` se placeholder bana
sakte hain.

### Layout -- \_Layout.cshtml

``` cshtml
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>

    @RenderSection("styles", required: false)
</head>
<body>
    <header>My Application</header>

    <main>
        @RenderBody()
    </main>

    <footer>Copyright</footer>

    @RenderSection("scripts", required: false)
</body>
</html>
```

### View -- Index.cshtml

``` cshtml
@{
    ViewBag.Title = "Employee Page";
}

<h2>Employee List</h2>

@section scripts {
    <script>
        console.log("Employee page script loaded");
    </script>
}
```

### `RenderBody` vs `RenderSection`

-   `RenderBody()` is where the main content of the View is inserted
    into the Layout.
-   `RenderSection("scripts")` is where optional or required named
    section content is inserted.

### Required vs optional

``` cshtml
@RenderSection("scripts", required: true)
```

Every View using this Layout must define the `scripts` section.

``` cshtml
@RenderSection("scripts", required: false)
```

The View may omit it.

### Important point

A section is defined by a View for its Layout. It is not a general
mechanism for a Partial View to define content for the parent Layout.

------------------------------------------------------------------------

## Q28. What are GET and POST action types?

### Simple definition

GET and POST are HTTP methods used by clients to communicate with the
server. In MVC, action methods can be restricted to a particular HTTP
method using attributes such as `[HttpGet]` and `[HttpPost]`.

### GET

-   Used to retrieve data or display a page.
-   Parameters commonly come from the URL/query string/route.
-   Should not be used to perform state-changing operations.
-   GET requests can be bookmarked and cached depending on response
    headers and browser behavior.

### POST

-   Commonly used to submit form data or request a state-changing
    operation.
-   Data is usually sent in the request body.
-   Not automatically secure: use HTTPS, validation, authorization and
    anti-forgery protection where applicable.

### Example

``` csharp
public class EmployeeController : Controller
{
    // Display the form.
    [HttpGet]
    public ActionResult Create()
    {
        return View();
    }

    // Receive submitted form data.
    [HttpPost]
    [ValidateAntiForgeryToken]
    public ActionResult Create(EmployeeViewModel model)
    {
        if (!ModelState.IsValid)
            return View(model);

        // Save employee.
        return RedirectToAction("Index");
    }
}
```

View:

``` cshtml
@model EmployeeViewModel

@using (Html.BeginForm("Create", "Employee", FormMethod.Post))
{
    @Html.AntiForgeryToken()

    @Html.TextBoxFor(m => m.Name)
    @Html.ValidationMessageFor(m => m.Name)

    <button type="submit">Create</button>
}
```

### Why two actions with the same name?

The HTTP method selector differentiates them: - GET `Create` displays
the form. - POST `Create` processes the submitted form.

### Important interview points

-   GET should be safe and should not change server state.
-   POST is commonly used for create/update operations, but HTTP also
    defines PUT, PATCH and DELETE.
-   POST does not encrypt data; HTTPS provides transport encryption.
-   `[ValidateAntiForgeryToken]` helps protect cookie-authenticated form
    submissions against CSRF when correctly used with the corresponding
    token in the form.

------------------------------------------------------------------------

## Q29. What's new in MVC 6?

### Simple definition

ASP.NET MVC 6 was the name used during the development of the
next-generation ASP.NET framework. It was released as **ASP.NET Core
MVC**, combining and evolving MVC and Web API capabilities on the new
ASP.NET Core platform.

### Explanation (Hinglish)

Classic ASP.NET MVC 5 .NET Framework ke upar run karta hai. MVC 6 ek
major redesign tha. Release ke time iska final product name ASP.NET Core
MVC ho gaya. Isliye modern interviews mein MVC 6 ke features ko
generally ASP.NET Core MVC ke context mein explain karna chahiye.

### Major changes compared with classic MVC 5

1.  **Cross-platform:** ASP.NET Core applications can run on Windows,
    Linux and macOS.
2.  **Unified MVC and Web API programming model:** MVC controllers can
    return views or API responses; the old separate ASP.NET Web API
    framework was unified into ASP.NET Core MVC.
3.  **Built-in Dependency Injection:** ASP.NET Core provides a built-in
    DI container and constructor injection support.
4.  **Middleware pipeline:** Request processing is configured using
    middleware in the application pipeline.
5.  **No System.Web dependency:** ASP.NET Core is not built on the old
    `System.Web` pipeline.
6.  **Configuration system:** Configuration can come from JSON files,
    environment variables, command-line arguments and other providers.
7.  **Kestrel web server:** Kestrel is the cross-platform web server
    commonly used by ASP.NET Core applications, often behind IIS, Nginx
    or another reverse proxy.
8.  **Tag Helpers:** Razor Tag Helpers provide a more HTML-friendly way
    to generate server-side content.
9.  **View Components:** View Components provide reusable UI logic and
    rendering, more capable than simple partial markup.
10. **Improved hosting and deployment:** Flexible hosting and deployment
    options are available.

### Small example -- ASP.NET Core MVC controller

``` csharp
public class EmployeeController : Controller
{
    private readonly IEmployeeService _employeeService;

    public EmployeeController(IEmployeeService employeeService)
    {
        _employeeService = employeeService;
    }

    public IActionResult Index()
    {
        var employees = _employeeService.GetAll();
        return View(employees);
    }
}
```

In ASP.NET Core, services are registered in the DI container, for
example:

``` csharp
builder.Services.AddScoped<IEmployeeService, EmployeeService>();
```

### Important version clarification

-   ASP.NET MVC 5 is the classic framework used with .NET Framework.
-   MVC 6 became ASP.NET Core MVC.
-   Current ASP.NET Core versions have evolved significantly beyond the
    original MVC 6 release.
-   Do not say MVC 6 is simply MVC 5 with a few extra features; it was a
    major platform redesign.

------------------------------------------------------------------------

## Q30. What is the purpose of the Web.config file in an ASP.NET MVC application?

### Simple definition

`Web.config` is an XML configuration file used by classic ASP.NET
applications to define application, framework, runtime, security and
hosting settings.

### Explanation (Hinglish)

Application ka configuration code se separate rakhne ke liye
`Web.config` use hota hai. Example: database connection string,
authentication settings, custom errors, compilation settings etc. Isse
configuration change karne ke liye har baar source code change karna
zaroori nahi hota.

### Common uses

**1. Connection strings**

``` xml
<connectionStrings>
  <add name="CompanyDb"
       connectionString="Data Source=.;Initial Catalog=CompanyDb;Integrated Security=True"
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

**2. Custom errors**

``` xml
<system.web>
  <customErrors mode="On" defaultRedirect="~/Error/Index" />
</system.web>
```

**3. Authentication**

``` xml
<system.web>
  <authentication mode="Forms">
    <forms loginUrl="~/Account/Login" timeout="30" />
  </authentication>
</system.web>
```

**4. Compilation / target framework**

``` xml
<system.web>
  <compilation targetFramework="4.8" />
  <httpRuntime targetFramework="4.8" />
</system.web>
```

**5. App settings**

``` xml
<appSettings>
  <add key="EnvironmentName" value="Development" />
</appSettings>
```

Read an app setting:

``` csharp
string environment =
    ConfigurationManager.AppSettings["EnvironmentName"];
```

Read a connection string:

``` csharp
string connectionString =
    ConfigurationManager.ConnectionStrings["CompanyDb"].ConnectionString;
```

### Why are there multiple Web.config files?

Classic MVC projects can have: - Root `Web.config`: application-level
configuration. - `Views/Web.config`: Razor view configuration and
settings that apply to the Views folder. - Area-level `Web.config` files
in some project structures.

The `Views/Web.config` is not normally where you store the application's
database connection string. It helps configure view
compilation/namespaces and restrict direct access to view files.

### Security points

-   Do not commit production passwords or secrets to source control.
-   Protect sensitive configuration and use secure
    deployment/secret-management practices.
-   Use HTTPS and appropriate authentication/authorization settings.
-   Avoid exposing detailed errors in production.

### ASP.NET Core difference

ASP.NET Core does not use the classic `Web.config` as its main
application configuration system. It commonly uses `appsettings.json`,
environment variables and the modern configuration providers. When
hosted behind IIS, a generated/used `web.config` may still be present
for IIS hosting configuration, but it is not the old application
configuration model.

------------------------------------------------------------------------

# Quick Revision -- One-line answers

  ---------------------------------------------------------------------------
  Q                       Topic                       Remember this
  ----------------------- --------------------------- -----------------------
  1                       MVC                         Separates Model, View
                                                      and Controller
                                                      responsibilities.

  2                       MVC Life Cycle              Request → Routing →
                                                      Controller → Model
                                                      Binding → Filters →
                                                      Action → Result →
                                                      Response.

  3                       Action return types         View, PartialView,
                                                      Redirect, JSON,
                                                      Content, File, Status
                                                      and Empty results.

  4                       Routing                     Maps a URL to a
                                                      controller action and
                                                      route values.

  5                       Filters                     Add reusable behavior
                                                      at defined points in
                                                      the MVC pipeline.

  6                       Action Filters              Execute before/after an
                                                      action method.

  7                       Partial View                Reusable portion of a
                                                      page.

  8                       ViewData/ViewBag/TempData   Current-request
                                                      dictionary, dynamic
                                                      wrapper, short-lived
                                                      cross-request data.

  9                       HTML Helpers                Generate HTML controls
                                                      integrated with MVC
                                                      model metadata and
                                                      routing.

  10                      Attribute Routing           Define URL routes
                                                      directly on
                                                      controllers/actions.

  11                      View vs Partial             Full page vs reusable
                                                      page section.

  12                      Areas                       Organize a large
                                                      application into
                                                      functional modules.

  13                      Scaffolding                 Generate boilerplate
                                                      CRUD controllers and
                                                      views.

  14                      Route Constraints           Restrict which URL
                                                      values match a route.

  15                      Missing View                View Engine searches
                                                      configured locations,
                                                      then throws if not
                                                      found.

  16                      Bundling/Minification       Combine assets and
                                                      reduce their file size.

  17                      Validation Summary          Display ModelState
                                                      validation errors
                                                      together.

  18                      Database First              Generate EF
                                                      model/mapping from an
                                                      existing database.

  19                      MVC folders                 Organize controllers,
                                                      models, views, scripts
                                                      and configuration.

  20                      Error handling              try-catch, filters,
                                                      custom errors and
                                                      logging.

  21                      Controller to View          Prefer a strongly typed
                                                      Model/ViewModel.

  22                      ViewStart                   Set common Razor View
                                                      settings, especially
                                                      Layout.

  23                      Data Annotations            Define model validation
                                                      and metadata through
                                                      attributes.

  24                      Custom Error Page           Display safe,
                                                      user-friendly error
                                                      pages.

  25                      Server Validation           Validate submitted
                                                      input on the server
                                                      before processing.

  26                      Exception Filters           Handle eligible
                                                      unhandled exceptions in
                                                      the MVC filter
                                                      pipeline.

  27                      RenderSection               Insert View-specific
                                                      content into a named
                                                      Layout placeholder.

  28                      GET vs POST                 GET retrieves; POST
                                                      commonly submits data
                                                      or changes state.

  29                      MVC 6                       Evolved into ASP.NET
                                                      Core MVC, a major
                                                      platform redesign.

  30                      Web.config                  Classic ASP.NET
                                                      application and
                                                      framework
                                                      configuration.
  ---------------------------------------------------------------------------

------------------------------------------------------------------------

# Important interview advice

1.  **Explain the request flow clearly.** Routing selects the action,
    model binding prepares parameters, the action executes, and the
    result is rendered.
2.  **Do not confuse ViewBag and TempData.** ViewBag is for the current
    request; TempData is commonly used to carry a short-lived message
    across a redirect.
3.  **Do not trust client-side validation alone.** Always validate on
    the server.
4.  **Do not put all business logic in the Controller.** Use
    services/domain layers where appropriate.
5.  **Know your framework version.** Classic ASP.NET MVC 5 on .NET
    Framework 4.8 and ASP.NET Core MVC are different platforms with
    different startup, hosting, configuration and middleware models.
6.  **Be able to write a small CRUD flow.** An interviewer may ask you
    to create a GET form action, a POST action, validate `ModelState`,
    save data and redirect.
