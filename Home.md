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
``` Golang
// In your config.yml
...
[app]
base_url = "/trinity_test"
...

// In your controller 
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

* self check 

don't worry about that the handler will not be found when your application starting, the trinitygo will check if the method is register in your handler .

eg: check method "GetUserByID" is registered in *userControllerImpl

``` golang
// Successful Example 
$ go run main.go
...
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.463 booting installing controller start
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.463 booting installing controller : GET ==> /trinity_test/users/:id  -> GetUserByID ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.463 booting installing controller : GET ==> /trinity_test/users  -> GetUserList ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.463 booting installing controller : POST ==> /trinity_test/users  -> CreateUser ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.463 booting installing controller : PATCH ==> /trinity_test/users/:id  -> UpdateUserByID ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.463 booting installing controller : DELETE ==> /trinity_test/users/:id  -> DeleteUserByID ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.463 booting installing controller : DELETE ==> /trinity_test/users  -> MultiDeleteUserByID ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.479 booting installed 6 controller pool successfully
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.479 booting installing instance : *repository.userRepositoryImpl ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.479 booting installing instance : *service.userServiceImpl ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.479 booting installing instance : *http.userControllerImpl ...installed
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.479 booting installed 3 instance pool successfully
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.479 booting self func checking controller GET@/trinity_test/users/:id , func GetUserByID checked 
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.479 booting self func checking controller GET@/trinity_test/users , func GetUserList checked 
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.479 booting self func checking controller POST@/trinity_test/users , func CreateUser checked 
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.482 booting self func checking controller PATCH@/trinity_test/users/:id , func UpdateUserByID checked 
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.482 booting self func checking controller DELETE@/trinity_test/users/:id , func DeleteUserByID checked 
[trinity_test@v1.0][INFO] 2020-11-05 10:13:21.482 booting self func checking controller DELETE@/trinity_test/users , func MultiDeleteUserByID checked 
...

// self check failed example 
$ go run main.go
[█████████████████████████                         ] 50% init instance pool[trinity_test@v1.0][FTAL] 2020-11-05 10:17:12.133 booting self func checking controller DELETE@/trinity_test/users , func MultiDeleteUserByID1 not registered , self check failed ...

```
## IOC container & Dependency Injection

* register your instance

Trinitygo will maintain a sync.Pool to manage the lifecycle of your instance . 
Each your registered instance will be a pool . 
Strongly recommend to tag each your instance to keep your dependency relationship is 1:1  .

```golang 
func init() {
        // Register Controller will also register the controller instance to IOC container
        trinitygo.RegisterController("/users", userControllerImpl{})

        // 1. passing your instance 
        // 2. resource tag for your instance -- optional
	trinitygo.RegisterInstance(userServiceImpl{}, "UserService")
        
	
}
```

* dependency injection

  - autowired = true , 

     - the trinitygo will inject the instance for you . 

  -resource tag 

     - if you set resource tag 

     - trinitygo will inject the instance with this tag name . 

     - if you not set resource tag 

        - if the type is struct or pointer , the trinitygo will inject the instance with this type. 
        - if the type is interface , the trinitygo will inject the instance who implement this interface . 

```golang
// only autowired = true , the trinitygo will inject the instance for you . 
// if you set resource tag ,  the trinitygo will inject the instance with this tag name . 
// if you not set resource tag , the trinitygo will inject the instance with has the same type 
//  
type userControllerImpl struct {
	UserSrv service.UserService `autowired:"true" resource:"UserService"`
	Tctx    application.Context `autowired:"true" transaction:"true"`
}
```

* circular dependency 

the trinitygo will detect the circular dependency and inject them with themselves . 

```
// error case 
...
type userServiceImpl struct {
	UserRepo repository.UserRepository `autowired:"true"  resource:"UserRepository"`
        AddressSrv  AddressService         `autowired:"true"  resource:"AddressService"`
	Tctx     application.Context       `autowired:"true"`
}

type addressServiceImpl struct {
        UserSrv  UserService               `autowired:"true"  resource:"UserService"`
	UserRepo repository.UserRepository `autowired:"true"  resource:"UserRepository"`
	Tctx     application.Context       `autowired:"true"`
}

// userServiceImpl 0x0001    ==> addressServiceImpl  0x0002
// addressServiceImpl 0x0002 ==> userServiceImpl 0x0001

// execution e.g :
// addressServiceImpl.UserSrv.AddressSrv.UserSrv.AddressSrv.UserSrv
// = 0x0002.0x0001.0x0002.0x0001.0x0002
...

```

## customize middleware

## customize runtime
## atomic request
## customize validator
## URL query analyzer
## model register
## code generator