Wildmock is a mocking framework for Java.


```java
// simulate behaviour for for specific inputs
when(a -> someMock.absolute(a), Integer.class).
                with(a -> a < 0).
                then(a -> -a);

```java
// verify that the output of the first method is passed into the second method
        verify(() -> {
            String value = someMock.getValue();
            someOtherMock.call(value);
