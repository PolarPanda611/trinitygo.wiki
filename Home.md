Welcome to the trinitygo wiki!

Table of Contents
=================
+ [Installation](#installation)
+ [Declarative router](#declarative-router)
+ [IOC container & Dependency Injection](#dependency-injection)
+ [customize middleware](#customize-middleware)
+ [customize runtime](#customize-runtime)
+ [atomic request](#automic-request)
+ [customize validator](#customize-validator)
+ [URL query analyzer](#url-query-analyzer)
+ [model register](#model-register)
+ [code generator](#code-generator)

## Installation

```bash
$ go get github.com/PolarPanda611/trinitygo/trinitygo
$ trinitygo NewHttp [Your Project Name]
$ cd [Your Project Name] 
$ trinitygo NewCrud [Your Model Name]
$ swag init

// start your journey in Trinity
// you can check the demo under example folder 
```

## Declarative router
* Register Router
``` Register Router
// In your config.yml
...
[app]
base_url = "/trinity_test"
...

// In your controller 
// don't worry about that the handler will not be found 
// when your application starting, the trinitygo will check if 
// the method is register in your handler .
// eg: check method "GetUserByID" is registered in *userControllerImpl
func init() {
	trinitygo.RegisterController("/users", userControllerImpl{},
		application.NewRequestMapping(httputil.GET, "/:id", "GetUserByID"),        // GET /trinity_test/users/:id => userControllerImpl.GetUserByID
		application.NewRequestMapping(httputil.GET, "", "GetUserList"),            // GET /trinity_test/users => userControllerImpl.GetUserList
		application.NewRequestMapping(httputil.POST, "", "CreateUser"),            // POST /trinity_test/users => userControllerImpl.CreateUser
		application.NewRequestMapping(httputil.PATCH, "/:id", "UpdateUserByID"),   // PATCH /trinity_test/users/:id => userControllerImpl.UpdateUserByID
		application.NewRequestMapping(httputil.DELETE, "/:id", "DeleteUserByID"),  // DELETE /trinity_test/users/:id => userControllerImpl.DeleteUserByID
		application.NewRequestMapping(httputil.DELETE, "", "MultiDeleteUserByID"), // DELETE /trinity_test/users => userControllerImpl.MultiDeleteUserByID
	)
}

```

## IOC container & Dependency Injection

## customize middleware

## customize runtime
## atomic request
## customize validator
## URL query analyzer
## model register
## code generator