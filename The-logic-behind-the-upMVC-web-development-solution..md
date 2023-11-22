Welcome to the upMVC wiki!

# “Simplicity is the ultimate sophistication.” – Leonardo da Vinci

### upMVC is based on MMVC, which is developed from HMVC, as explained here:

The reasoning behind upMVC is as follows:
The Modular MVC, which is naturally evolved from HMVC with very little changes, is the system power. Modular MVC is built utilizing the HMVC architecture.
To have order, you must employ powerful architectural models, not merely your soul's desires. Because the system must be comprehended
Readers are users/developers.

This is why we have so many frameworks that are difficult to grasp. They are not based on a solid architecture. They are usually made by home users, which is not a terrible thing, and they are locked in their codding habits, never interested in theory.
They are similar to musicians who have little grasp of music theory yet can sing well. But it is their route, and you are not compelled to follow it.
You must realize that codding is a form of freedom with some internal restrictions.
Go to the source of a problem if you want to understand it. 
PHP 8 is excellent at all levels. But when you add 10 levels of abstraction, it gets difficult, not because of PHP, but because of what is built atop it.


index.php - forward all requests to the router only once dispatcher() has determined that the requested route exists. 
If a function/method exists, the request is sent to the Module Controller.
Note that instead of feeling all routes in routes one by one, we have initMOD, which initaliases all known setted routes by system admin for the system and his modules, and by users for their own modules.

That is why each module has its own set of routes. To be independent of the primary routes, and if the system administrator decides to enable developers to code modules and add their own routes.
Furthermore, when you work on a sample/test module, the system is unaffected.

We now have common/bmvc - Base MVC - baseModel, baseView, and baseController in common.

This can be invoked or not in your module; it is not obligatory. They can assist you, for example, in eliminating certain typical repetitive tasks such as CRUD operations - see basemodel; if you just expand it in your model, you have ready-made - CRUD queries. If you want additional functionality, you may create your own queries in your module controller.

Api may be created using tools such as We developed several models, views, and controllers in modules to demonstrate that there is no one method to utilize them, but that there is a governing RULE that governs them - MVC - model - who divides the queries, views, and logic.

Everything is coordinated by the controller, who sends data to the model, view, gets data, processes it, and then sends it to the web.

Modules are, in reality, self-contained applications within the main app. They can interface with the entire system or only certain sections of it using SQL or API, such as HASURA or stepZen. We will investigate this more in the future.

The module may be anything, including an SPA (an app within the main app) that works with SQL developed in any server supported language, a REACT app, a TS, a JS, but you can also construct an API module that responds to requests on every module if you don't want them to interface with direct SQL queries.



