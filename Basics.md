If you write unit tests, sometimes you want to test your classes in isolation. The class you are testing might call methods on another class. Changing the implementation of the other class might break your test. If you want to run separate tests for separate classes, you can use mocks. Wildmock is a framework that easily lets you create mocks, simulate their behaviour and verify their correct usage.

Suppose you wrote a ReportService and a SalesRepository. The SalesRepository queries a database. The ReportService uses the information from the SalesRepository to generate nicely formatted reports. The SalesRepository is already tested thoroughly and defines a clear API. You want to run the tests for your ReportService independently from how the SalesRepository was implemented. To do this, you replace the real implementation of the SalesRepository by a mock.

### Using the Wildmock API

First, you must import the Wildmock API into your class. Wildmock's whole API is exposed through one class. To use Wildmock, simply statically import all methods from this class into your test:

```java
import static com.github.mvollebregt.wildmock.Wildmock.*;
```

### Creating the mock

To replace the real implementation of the SalesRepository, you first have to create a mock for it. The Wildmock API we just imported exposes a mock method that does exactly this. Now in your test class, create the mock and assign it to a private field:

```java
private SalesRepository salesRepository = mock(SalesRepository.class);
```

### Using the mock

In the ReportService, replace the original implementation of the SalesRepository by the mock:

```java
reportService.setSalesRepository(salesRepository);
```

Now, each time the ReportService in the test calls a method on the SalesRepository, the mock for the SalesRepository is used instead of the real implementation. This allows us to intercept method calls, preprogram specific behaviour for each test case and verify which methods on the SalesRepository were called by the ReportService.

Want to know how you can verify the calls that were made on a mock? The read on in [[Verifying calls]].