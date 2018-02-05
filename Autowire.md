# autowire by Name

autowire  by name looks for a setter with that particular name. Though the variable name is same but setter is different it will throw an error.

Example:
private CustomerRepository customerRepository;

if we rename the setter as setX insted of setCustomerRepository it will throw an error

`public setFoo(CustomerRepository customerRepository){`     
`this.customerRepository = customerRepository;`    
`}`
