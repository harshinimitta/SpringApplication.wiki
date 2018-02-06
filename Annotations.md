If there is one implementation class @Autowire will map the class.
If multiple implementations are available, then use @Qualifier annotation

In the calling class we give the name of the implementation class to the qualifier annotation. It creates a bean for it.

If we need to change the name of the bean, then give the name in @Repository and specify the same name in @Qualifier annotation