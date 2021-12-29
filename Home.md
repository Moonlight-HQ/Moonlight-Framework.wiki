**Experimental Branch**
# Welcome
Welcome to the Moonlight Framework community! We are here to make development easier for developers, of all scale, beginner or advanced. With a simple line of code, you can import a massive library of useful functions for your experience on ROBLOX.

# What is Moonlight Framework?
The Moonlight Framework, developed by callmehSpear, with the Moonlight corporation, is a framework made for developers, by developers. The products provided by Moonlight use this framework to talk to each other, but you can also use the framework for your experience, your products.

# Installation
To install Moonlight Framework, you can paste the following line of code into the top of all the scripts which utilize the framework.
```
local moon = require(8288681721)
```
This will always pull the latest version of the framework. And you do not need to manually update it, it happens automatically whenever a new server is started. We declare the `moon` variable because we need to tell your script where the functions come from. Whenever using one of our functions, make sure it is suffixed with `moon`, for example, `moon.getVersion()`.

As new versions of the framework are developed, different syntax will be implemented, and that is why we will keep long term support on popular versions, until we can no longer maintainable, which is possible by using a different module ID (different require()). This will let developers stick with old versions of the framework but still being supported, and until deprecated have security updates.

# Testing the install.
To test that Moonlight Framework was implemented properly, use the following function to get the version printed to the output.
```
moon.getVersion()
```
This should post the current module's version to the output, grabbed from GitHub.
You can read up more on the `getVersion()` function <a href="https://github.com/callmehSpear/Moonlight-Framework/wiki/getVersion()">here</a>.

Good luck developing!