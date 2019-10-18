First thing to note about this project - is that it's build on Dotnet Core 3.0, so you'll need to be running the latest version before you get started. There's been some breaking changes in 3.0 that are incompatible with 2.2 and below (i'm also really not wild about the idea of adding backwards compatibility so... sorry)

* Clone the repo
* Open the solution file in either Rider or Visual Studio
  * If you're on Rider, create a run config for dotnet watch by doing to Run/Debug Configurations > New > Native Executable;
EXE Path: `/path/to/your/dotnet/core/installation` (if you've run the official Dotnet Core SDK script from MS you'll find it at `/opt/dotnet/dotnet`, use the following settings;
```
Program arguments: `watch run`
Working Directory: `/path/to/your/project/clone/EnderstudyOAuthServer`
Environment variables: `ASPNETCORE_ENVIRONMENT=Development`
```
  * Run this instead of the premade run config Rider generates, this will automatically rebuild on file change, whereas the default does not. I think Visual Studio sets up it's own run configs like this by default.
* Make a copy of `appsettings.json.dist` and `appsettings.Development.json.dist`, remove the `.dist` extensions
* Adjust the `RootUser` section of `appsettings.Development.json` to your preference, if `Create` is set to false, flip it to true.
* Run the application and open in your browser
* Stop the application, open `appsettings.Development.json` again
* Flip the `Create` property back to false.
* Check your database, make sure there's a user in there with the same credentials you specified (with a hashed password of course), also check the `AspNetUserRoles` table, make sure there's a row in there linking your user account to the `Administrator` role.
