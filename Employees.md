#Employees
### Show all employees
GET    /employees  
### Create new employee                       
POST   /employees     
```
{
  "employee":{
    "first_name": "Foo", # required
    "last_name": "Bar", # required
    "social_number" # optional, length = 9
  }
}
```  
### Get employee               
GET    /employees/:id                    
### Update employee
PATCH  /employees/:id                      
PUT    /employees/:id   
```
{
    "first_name": "foo",
    "last_name": "12",
    "social_number": "123456789"
}
```
### Delete employee               
DELETE /employees/:id  
