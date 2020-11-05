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
func init() {
	trinitygo.RegisterController("/users", userControllerImpl{},
		application.NewRequestMapping(httputil.GET, "/:id", "GetUserByID"),
		application.NewRequestMapping(httputil.GET, "", "GetUserList"),
		application.NewRequestMapping(httputil.POST, "", "CreateUser"),
		application.NewRequestMapping(httputil.PATCH, "/:id", "UpdateUserByID"),
		application.NewRequestMapping(httputil.DELETE, "/:id", "DeleteUserByID"),
		application.NewRequestMapping(httputil.DELETE, "", "MultiDeleteUserByID"),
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