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