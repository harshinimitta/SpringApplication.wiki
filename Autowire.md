# autowire by Name

autowire  by name looks for a setter with that particular name. Though the variable name is same but setter is different it will throw an error.

Example:
private CustomerRepository customerRepository;

if we rename the setter as setX insted of setCustomerRepository it will throw an error

`public setFoo(CustomerRepository customerRepository){`     
`this.customerRepository = customerRepository;`    
`}`

But if the varaiable name is different with correct setter method this is not a problem

private CustomerRepository foo;

`public setCustomerRepository (CustomerRepository customerRepository){`  
`this.foo = customerRepository;`  
`}` 

This problem can be resolved by using autowire byType

# Autowire by type

just change the the autowire to byType. It doesn't care the setmethod name. It just checks for the availability of some setter method with that type
