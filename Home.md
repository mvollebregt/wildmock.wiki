Wildmock is a mocking framework for Java.

Input wildcards enable you to match method arguments with plain boolean expressions:

```java
// simulate behaviour for specific input values
when(a -> someMock.absolute(a), Integer.class).
                with(a -> a < 0).
                then(a -> -a);
```

Output wildcards enable you to check the usage of return values in subsequent method calls:

```java
// verify that the output of the first method is passed into the second method
        verify(() -> {
            String value = someMock.getValue();
            someOtherMock.call(value);
```
