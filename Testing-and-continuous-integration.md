# Testing
In the Plan2Go project, we took a combination of unit and integration tests, mainly on the Service folders in each repository, resulting in a final line coverage rate of over 85%. The interface was also tested for the Controller folders in each repository, resulting in a line coverage of over 95%.
## Test method
### Unit test
Unit test is an effective software development practice that improves code quality, reduces errors, enhances maintainability, and promotes teamwork and development efficiency. We performed unit tests on all the methods in the Service folder to ensure that each method performed as expected.
### Integration test
For some important features that require interaction between different repositories (e.g. you receive a message in real time when a user comments on your post), additional integration testing was carried out to ensure that data, controls, messages etc. are passed and processed correctly between the different components.
### API test
Test methods in the Controller folder using the WebMvcTest tool to send requests, validate responses, write test cases and generate reports to support the automation and repeatability of interface testing and to verify the functionality, performance and security of the interface.
## Why test the Controller and Service folders?
### Controller
The Controller is the component in Spring MVC that handles user requests and returns responses. It receives HTTP requests and calls the appropriate Service methods to handle the business logic based on the content of the request.  
By testing the methods in the Controller, you can verify that the request is being processed correctly, including operations such as parameter parsing, validation and conversion, and that the route mapping is configured correctly to ensure that the request is routed correctly to the appropriate processing method. It also ensures that the expected behavior and conventions of the interface are met and helps to verify that the interface documentation and conventions are being implemented correctly.
### Service
Service is a component that handles business logic, encapsulates interaction with data persistence and other external systems, and provides a set of public methods for the Controller or other components to call. Service usually contains business methods to perform complex business logic, data processing and validation operations.  
As the Service layer usually contains the core business logic of the application. By testing the Service, the correctness and expected behavior of this business logic can be verified, ensuring that business rules are implemented correctly. The Service layer may invoke other components, and by testing this, the correct coordination and integration of the Service with these dependent components can be verified, ensuring that data is passed and processed correctly.
## Line coverage
In our projects, we use line coverage to assess how many lines of source code are executed during the execution of a test case. Below is the line coverage of the Controller and Service folders for each repository.
1. UserServer
   * Controller test in UserServer
![U-C.png](https://s2.loli.net/2023/05/20/8yOsDKvJdN26ToG.png)
   * Service test in UserServer
![U-S.png](https://s2.loli.net/2023/05/20/FSHiOplefn4M6G2.png)
2. TravelNoteServer
   * Controller test in TravelNoteServer
![T-C.png](https://s2.loli.net/2023/05/20/Gv5DbKZCgq21M46.png)
   * Service test in TravelNoteServer
![T-S.png](https://s2.loli.net/2023/05/20/k2RhAV4TH1e9XLo.png)
3. PostServer
   * Controller test in PostServer
![P-C.png](https://s2.loli.net/2023/05/20/4gHA9vqmp3nxfWI.png)
   * Service test in PostServer
![P-S.png](https://s2.loli.net/2023/05/20/oWeDrLpQhdsHPbv.png)
## Note
1. In TravelNoteServer and PostServer, there are some methods (e.g. creatComment) that use
```java
private RestTemplate restTemplate = new RestTemplateBuilder()
        .errorHandler(new RestTemplateErrorHandler())
        .build();
```
cannot be unit tested directly via mock. The reason why it is difficult to mock the above code is that some private and static methods will be called during the execution of the code.  
2. Integration tests are used in `createCommentTest` method and `userLikesNoteTest` method in TravelNoteSrever, `createCommentTest` method and `userLikesPostTest_Success` method in PostServer. They have an interaction with the user server, which means that the user server needs to be kept running while testing the above methods.  
3. User’s attribute `userId` is used in the execution of integration tests, but they are generated randomly. It is therefore highly recommended to create a fake user to complete the test before executing it. For example:
```java
User userForTest = new User("test","123456","");
userForTest.setUserId("1");
repository.save(userForTest);
```

# Continuous integration