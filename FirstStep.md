# Create your first test 

The easiest way to create a test is to use the integrated "Create Test" functionalty.
To do this, simply open your class and press the right mouse button over the function you want to test and click "Create Test"

[[images/firststeps/create-test.png]]

Thats all, your first test is created!

[[images/firststeps/test-template.png]]

A test is defined as a function by given pattern ```test_name([args]):``` and must start with "test_" to be identified as a test.
The `name` is freely selectable, but should correspond to the function to be tested. 
Arguments are optional and will be explainted later in the advanced testing section.

Now your first test is created and can be executed by a simply click via right mouse button and click "Run Tests"

[[images/firststeps/first-test-run.png]]

As you can see your first test run results with an error. By default a generated test will fail with an error "Test not implemented".
[[images/firststeps/first-test-run-result.png]]


## Complete your first test
To fix your test you need to specify what to test. For verification GdUnit provides a spacious set of asserts to compare a current value with an expected value.

Remeber we generated a test for the function `func _to_string() -> String` with has a return type of **String**.
To verify the return value is very simple, replace the `assert_not_yet_implemented()` with:
``` python
   var person := Person.new()
   assert_str(person.name()).is_equal("Hoschi")
```

GdUnit offers [Asserts](Asserts) for all basic build-in types and much more. 

The pattern for using asserts is defined as `assert_<type>(<value to be test>).<compare func>()`.
If you don't know the type of your value now, use the general `assert_that(<current>)` to check it.

A collection of tests is called `Test Suite` in GdUnit, look into [Test Suite](TestSuite) for more details.

Now run your test again and it will complete successful. 
Congratulations you have successfully written your first test.


