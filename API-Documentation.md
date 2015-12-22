# Tracking Service API Documentation:
## - List of all endpoints
##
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


  