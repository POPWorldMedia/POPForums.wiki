# Start Here

POP Forums v14 attempts to not get in the way of your application, by designating its views inside of an MVC area. You can choose whether or not you want the forum’s authorization. You can find more details in the integration section below.

How to use [[The Scoring Game]] in your own application.

## Upgrading?

This release has data changes. Run the PopForums13to14.sql script against your database, which is found in the `PopForums.Sql` project.

Updating your app from the legacy ASP.NET MVC world to ASP.NET Core is non-trivial, and well beyond the scope of this documentation.

## Prerequisites
You'll need the following locally:
* Visual Studio 2017 or later, with the Azure workload
* Node.js (comes with npm)
* SQL Server Developer
* Task Runner Explorer (let's you see how gulp tasks run)
* Optionally, Docker if you intend to run Redis, ElasticSearch, etc.

## Installation

* Download the latest source code from GitHub. Build it.
* The project files require an up-to-date version of Visual Studio 2017. It also appears to build in Visual Studio for Mac and Jetbrains' Rider.
* This project is built on ASP.NET Core v2.1.0.
* The `PopForums.Web` project is the template to use to include the forum in your app. It references `PopForums.Mvc`, which contains all of the web app-specific code. `PopForums.Sql` concerns itself only with data, while `PopForums` works entirely with business logic and defines interfaces used in the upstream projects. `PopForums.AzureKit` contains a number of items to facilitate using various Azure services.
* `PopForums.json`, in the root of the web project, is the basic configuration file for POP Forums. It works like any other config file in ASP.NET Core, so when you're running in Azure, you can use the colon notation in the App Service application settings to set these values (i.e., `PopForums:Cache:Seconds` as the key).
```js
{
	"PopForums": {
		"Database": {
			"ConnectionString": "server=localhost;Database=popforums14;Trusted_Connection=True;"
		},
		"Cache": {
			"Seconds": 180,
			"ConnectionString": "127.0.0.1:6379,abortConnect=false", // used for Redis cache in AzureKit
			"ForceLocalOnly": false // used for Redis cache in AzureKit
		},
		"Search": { // used for Azure Search in AzureKit
			"Url": "popforumsdev",
			"Key": "99011A70D3D50D251B0A6141A97B40E7"
		}
	}
}
```
* Attempt to run the app either locally, or in IIS, and go to the URL /Forums to see an error page. It will fail either because the database isn’t set up, or because it can’t connect to it. The biggest reason for failure is an incorrect connection string.
* If you want to use the setup page (and you should), don’t run the SQL script. Once the POP Forums tables exist in the database, the setup page will tell you that you’re prohibited from going there.
* Point the browser to /Forums/Setup now, and if your connection string is correct, you should see a page with some of the basic fields to set up.
* Building requires that you have Node.js (and therefore npm) installed to get the client side references and run Gulp tasks to copy them to the wwwroot folder. If you run the app and the scripts and CSS are broken, it's because you don't have this. To troubleshoot Gulp action, right-click `gulpfile.js` in the web project and choose "Task Runner Explorer" (this is the Task Runner Explorer extension).
* If you're using Azure functions in the background, instead of embedding the background work in the web app (see "Using AzureKit"), you'll want to run multiple startup projects, specifically the `PopForums.Web` and `PopForums.AzureKit.Functions`.

Here’s what each field does: 
* **Forum title:** This is what your forum will be called at the root, in an h1 tag. You can edit this (and everything else) later.
* **SMTP Server:** The host name of the server you’ll connect to for sending e-mail. Enabling this functionality on your server is beyond the scope of this document.
* **Port:** Typically 25, though some services (like Gmail) use others.
* **From e-mail address:** When a user receives e-mail from the forum, it will be “from” this address.
* **Use SSL:** Check if your server uses or requires SSL.
* **Use ESMTP for credentials:** Check this box if you have to authenticate with your server. Checking this makes the two boxes below it editable.
* **SMTP User:** User name (often the e-mail address) to authenticate with. Not editable unless the “Use ESMTP” box is checked.
* **SMTP Password:** Password to authenticate with. Not editable unless the “Use ESMTP” box is checked.
* **Time zone and Use daylight saving:** Determines how your forum should handle time. This will also be the time adjustment your admin account will use. Both can be changed later.
* **Display name:** How you want your name to appear in the forum.
* **E-mail:** The e-mail address you’ll use to login with.
* **Password:** The password you’ll use to login with.
* If you typed everything you need correctly, you should see a happy result, otherwise you’ll see a stack trace and exception.
* Restart the app.
* From here, you can follow the link to the admin home page and add categories and forums. You’ll be logged in as the user you created, and that account will be part of the Admin and Moderator roles.
* Once you’ve added some forums on the “Forums” admin page, you can go to /Forums to start posting.
* If you want to test your e-mail setup, go to /Forums/Account/Forgot and enter your e-mail address. Failures are also logged in the error log, which is found in the admin area.
* For future reference, you can revisit the admin area at /Forums/Admin

## Integration

The `PopForums.Web` project is the template you can use as the basis for your own POP Forums apps. The app uses the standard claims-based authentication, but it does not use Identity or Entity Framework. When you're logged in, you'll find the identity of the user on the User property of the controller as expected. The `PopForumsAuthorizationMiddleware` loads user and profile data into the request pipeline, so it can be loaded once and used throughout the request lifecycle.

Accessing the user data can be achieved via an instance of `IUserRetrievalShim`, which you can inject into your dependency chain. From a controller, simply call `_userRetrievalShim.GetUser(HttpContext)` to get the fully hydrated POP Forums `User`, or `_userRetrievalShim.GetProfile(HttpContext)` to get the profile. Under the hood, these are stored in the `Items` collection of the current `HttpContext`.

### Integration via NuGet and npm

If you're not interested in altering the app, you can also reference the compiled assemblies, including the MVC area compiled as a Razor Class Library. You'll still need the `Startup.cs` plumbing and script references, but it's less building.

The CI build packages can be obtained by a MyGet feed:
* https://www.myget.org/F/popforums/api/v3/index.json

For release version packages instead of the CI build, you'll need the following packages from the production NuGet feed:
* `PopForums.Mvc` - The MVC app (includes reference to the main `PopForums` package)
* `PopForums.Sql` - The SQL Server data plumbing

For the script, CSS and graphic assets, you'll need this npm package:
* `@popworldmedia/popforums`
Drill down into the package to find the folder with the script, CSS and assets and use your build automation to copy it to `webprojectname\wwwroot\lib\PopForums`.