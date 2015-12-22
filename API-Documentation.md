# Tracking Service API Documentation:
## - List of all endpoints
# Tracking Service API Documentation:
## - List of all endpoints

                             Prefix Verb        URI Pattern                        Controller#Action
                     v1_companies GET         /v1/companies(.:format)            v1/companies#index
                                  POST        /v1/companies(.:format)            v1/companies#create
                       v1_company GET         /v1/companies/:id(.:format)        v1/companies#show
                                  PATCH       /v1/companies/:id(.:format)        v1/companies#update
                                  PUT         /v1/companies/:id(.:format)        v1/companies#update
                                  DELETE      /v1/companies/:id(.:format)        v1/companies#destroy
            v1_point_of_interests GET         /v1/poi(.:format)                  v1/point_of_interests#index
                                  POST        /v1/poi(.:format)                  v1/point_of_interests#create
             v1_point_of_interest GET         /v1/poi/:id(.:format)              v1/point_of_interests#show
                                  PATCH       /v1/poi/:id(.:format)              v1/point_of_interests#update
                                  PUT         /v1/poi/:id(.:format)              v1/point_of_interests#update
                                  DELETE      /v1/poi/:id(.:format)              v1/point_of_interests#destroy
              v1_tracking_devices GET         /v1/tracking_devices(.:format)     v1/tracking_devices#index
                                  POST        /v1/tracking_devices(.:format)     v1/tracking_devices#create
               v1_tracking_device GET         /v1/tracking_devices/:id(.:format) v1/tracking_devices#show
                                  PATCH       /v1/tracking_devices/:id(.:format) v1/tracking_devices#update
                                  PUT         /v1/tracking_devices/:id(.:format) v1/tracking_devices#update
                                  DELETE      /v1/tracking_devices/:id(.:format) v1/tracking_devices#destroy
                         v1_users GET         /v1/users(.:format)                v1/users#index
                                  POST        /v1/users(.:format)                v1/users#create
                          v1_user GET         /v1/users/:id(.:format)            v1/users#show
                                  PATCH       /v1/users/:id(.:format)            v1/users#update
                                  PUT         /v1/users/:id(.:format)            v1/users#update
                                  DELETE      /v1/users/:id(.:format)            v1/users#destroy
                         v1_login OPTIONS|GET /v1/login(.:format)                v1/users#login
             `

## - /v1/users
### Get all users of a company: 'v1/users'

	 Headers:      Authorization => Token token=session_key  
     Request type: GET  
     Params:       None  
     Request body: None  
     Note:         Based on session key, filters only useers of
                   one company  
     Example:      'GET tracking-service-api.herokuapp.com/v1/users/'
<hr>
### Get one user of a company: 'v1/users/:id'

    Headers:      Authorization => Token token=session_key
    Request type: GET
    Params:       None
    Request body: None
    Note:         Based on session key, will return 401 if user is
                  not in the same company as the user sending the
                  request
    Example:      'GET tracking-service-api.herokuapp.com/v1/users/1'   
<hr>
### Create user: 'v1/users'

    Headers:      Authorization => Token token=session_key
                  Content-Type  => application/json
    Request type: POST
    Params:       None
    Request body: 
    			 { "user": 
				    { 
				        "username": "new_username",
				        "password": "new_password",
				        "date_of_birth": "1990-01-01",
				        "email": "user@mail.com",
				        "first_name": "name",
				        "last_name": "name",
				        "company_id": 1
				    }
		          }
		          
    Note:         Based on session key, will return 401 if user is
                  not in the same company_id
                  as the user sending the request
    Example:      'POST tracking-service-api.herokuapp.com/v1/users'   
<hr>
### Update user: 'v1/users/:id'

    Headers:      Authorization => Token token=session_key
                  Content-Type  => application/json
    Request type: PUT/PATCH
    Params:       None
    Request body: 

    			 {   "user": 
				    { 
				        "username": "new_username",
				        "password": "new_password",
				        "date_of_birth": "1990-01-01",
				        "email": "user@mail.com",
				        "first_name": "name",
				        "last_name": "name",
				        "company_id": 1
				    }
			   }
			   
    Note:         Based on session key, will return 401 if user is
                  not in the same company_id
                  as the user sending the request
    Example:      'PUT tracking-service-api.herokuapp.com/v1/users/1'   
<hr>
### Delete user of a company: 'v1/users/:id'

    Headers:      Authorization => Token token=session_key
    Request type: GET
    Params:       None
    Request body: None
    Note:         Based on session key, will return 401 if user is
                  not in the same company
                  as the user sending the request
    Example:      'DELETE tracking-service-api.herokuapp.com/v1/users/1'


  
## - /v1/users
### Get all users of a company: 'v1/users'

	 Headers:      Authorization => Token token=session_key  
     Request type: GET  
     Params:       None  
     Request body: None  
     Note:         Based on session key, filters only useers of
                   one company  
     Example:      'GET tracking-service-api.herokuapp.com/v1/users/'
<hr>
### Get one user of a company: 'v1/users/:id'

    Headers:      Authorization => Token token=session_key
    Request type: GET
    Params:       None
    Request body: None
    Note:         Based on session key, will return 401 if user is
                  not in the same company as the user sending the
                  request
    Example:      'GET tracking-service-api.herokuapp.com/v1/users/1'   
<hr>
### Create user: 'v1/users'

    Headers:      Authorization => Token token=session_key
                  Content-Type  => application/json
    Request type: POST
    Params:       None
    Request body: 
    			 { "user": 
				    { 
				        "username": "new_username",
				        "password": "new_password",
				        "date_of_birth": "1990-01-01",
				        "email": "user@mail.com",
				        "first_name": "name",
				        "last_name": "name",
				        "company_id": 1
				    }
		          }
		          
    Note:         Based on session key, will return 401 if user is
                  not in the same company_id
                  as the user sending the request
    Example:      'POST tracking-service-api.herokuapp.com/v1/users'   
<hr>
### Update user: 'v1/users/:id'

    Headers:      Authorization => Token token=session_key
                  Content-Type  => application/json
    Request type: PUT/PATCH
    Params:       None
    Request body: 

    			 {   "user": 
				    { 
				        "username": "new_username",
				        "password": "new_password",
				        "date_of_birth": "1990-01-01",
				        "email": "user@mail.com",
				        "first_name": "name",
				        "last_name": "name",
				        "company_id": 1
				    }
			   }
			   
    Note:         Based on session key, will return 401 if user is
                  not in the same company_id
                  as the user sending the request
    Example:      'PUT tracking-service-api.herokuapp.com/v1/users/1'   
<hr>
### Delete user of a company: 'v1/users/:id'

    Headers:      Authorization => Token token=session_key
    Request type: GET
    Params:       None
    Request body: None
    Note:         Based on session key, will return 401 if user is
                  not in the same company
                  as the user sending the request
    Example:      'DELETE tracking-service-api.herokuapp.com/v1/users/1'


  