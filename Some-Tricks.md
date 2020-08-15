# Some Development Tricks Here

## "Page Update Problem" when changes done to view : 

While making code changes to a view ( a razor page ) it is not updated by the browser when we refresh the page, even if we clear the cache.
It is because razor pages are not rebuilt at run time, instead, they only compiled once when you build the project. 
To solve this problem we can activate the runtime build of razor pages in our project. But this triggers a performance decrease in production.
Therefore we can use c# preprocessor directives tı determine if we are in debug more or in release mode.
To do this, just install the "Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation" packet by NuGet and then add the below code to the startup.cs file 👍 

`      public void ConfigureServices(IServiceCollection services)
        {
            ......
            .... services.AddControllersWithViews();

      #if DEBUG
            services.AddRazorPages().AddRazorRuntimeCompilation();
      #else
            services.AddRazorPages();
      #endif
        }`