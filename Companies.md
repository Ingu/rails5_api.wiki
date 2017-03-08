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