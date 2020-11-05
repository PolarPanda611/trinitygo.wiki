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
// In your config.toml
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

  - resource tag 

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
* dependency self check 

During your booting your application , the trinitygo will do the self check to ensure all your instance with autowired is true , in the IOC container has one and only one instance can inject . 

So if your application is started , be confident , your application is well injected . 

* dependency caching

If the dependency inject happens when each request comming ,looping all the instance , to check the type or check the implement, and do the injection ,  it is very low efficient . 
So trinitygo will make a caching to mapping the relation of between instance and instance during dependency self check . 
When find the dependency injection from IOC container , it is O(1) . 
 
* param inject 

  - path_param

    e.g : 

    router : /user/:id

    requestURL : /user/1

    Inject : 

        ID  string `path_param:"id"`   == > will get id from the router definition "/user/:id"  ,ID = "1"

  - query_param

    e.g : 

       router : /user/:id

       requestURL : /user/1?name=daniel&code=0001

       Inject : 

          Name  string `query_param:"name"`   == > will get name from query   , Name = "name" 

          Query string `query_param:""`       == > will get full from query   , Query = "name=daniel&code=0001"

  - body_param

    the trinitygo will read the copy of the body buffer , so you still can read the body data if you want in your service .

    e.g : 

       requestbody : {"name":"daniel","code":"0001"}

       Inject : 

           Body string `body_param:""`          ==> will get full from body , body = "{\"name\":\"daniel\",\"code\":\"0001\"}"

           Body model.User `body_param:""`      ==> will get full from body , body = User{Name:"daniel",Code:"0001"}"

           Body map[string]interface{} `body_param:""`      ==> will get full from body , body = map[string]interface{}{Name:"daniel",Code:"0001"}

           Name string `body_param:"name"`     ==> will get name from body , Name = "daniel"

  - type convert

    according your type for the param , the trinitygo will try to convert to the source data to the target type .

```
type UserController interface {
	GetUserByID(args struct {
		ID int64 `path_param:"id"`
	}) (*model.User, error)
	GetUserList(args struct {
		Query string `query_param:""`
	}) (interface{}, error)
	CreateUser(args struct {
		User model.User `body_param:""`
	}) (*model.User, error)
	UpdateUserByID(args struct {
		ID       int64                  `path_param:"id"`
		Change   map[string]interface{} `body_param:""`
		DVersion string                 `body_param:"d_version"`
	}) error
	DeleteUserByID(args struct {
		ID       int64  `path_param:"id"`
		DVersion string `body_param:"d_version"`
	}) error
	MultiDeleteUserByID(args struct {
		DeleteParamList []modelutil.DeleteParam `body_param:""`
	}) error
}
```

## atomic request

  - atomic_request if true , when the request come in , it will start transaction . and when response successfully, the transaction will auto commit , if failed , the transaction will be rollback .  
```
// in your config.toml
...
[app]
atomic_request = true 
...

```
## customize validator
## URL query analyzer

   - __like , __ilike

   - __in , __notin

   - __start , __end

   - __lt , __lte , __gt , __gte

   - __isnull , __isempty

## model register

```
// In your model.go
func init() {
        // the registered model will be auto migrated . 
        // you can also register the default value . Trinitygo will do the update/insert action . 
        // the default value should be a pointer of this model . 
        trinitygo.RegisterModel(&Address{})
	trinitygo.RegisterModel(&User{},
		&User{Code: "001"},
		&User{Code: "002"},
	)
}

```

## code generator

```
// Model Name should be CamelCase  like User , UserAddress 
$ trinitygo NewCrud [Your Model Name]
$ swag init
```