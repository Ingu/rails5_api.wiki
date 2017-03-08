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

# Companies   
### Show all companies
GET    /companies     
### Create company                    
POST   /companies 
```
{
  "company":{
    "name": "Foo", # required, unique
    "sector": "Bar", # optional
    "industry" : "Zar", # optional
    "ceo_id" : 1 # optional, id of existing employee, hires him if not company employee
  }
}
```            
### Get company         
GET    /companies/:id               
### Update company
PATCH  /companies/:id                      
PUT    /companies/:id                    
```
{
  "name": "Foo", # unique
  "sector": "Bar", # 
  "industry" : "Zar", # 
  "ceo_id" : 1 # id of existing employee, hires him if not company employee
}
```   
### Delete company
DELETE /companies/:id
# Company Employees
### List all employees of company
GET    /companies/:company_id/employees    
### Hire employee into company
POST   /companies/:company_id/employees    
```
{
  "employee":{
    "id": 1, # if used then hires already existing employee, if not then creates new one
    "first_name": "foo",
    "last_name": "12",
    "social_number": "123456789"
  }
}
```    
### Get specific employee of company
GET    /companies/:company_id/employees/:id
### Update specific employee of company
PATCH  /companies/:company_id/employees/:id
PUT    /companies/:company_id/employees/:id
```
{
  "first_name": "foo",
  "last_name": "12",
  "social_number": "123456789"
}
```    
### Fire employee from company, if employee is CEO then it removes him from that position
DELETE /companies/:company_id/employees/:id  