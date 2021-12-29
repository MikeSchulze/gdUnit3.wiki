# GdUnit3 - Godot Unit Test Framework
![Godot v3.2.3](https://img.shields.io/badge/Godot-v3.2.3-%23478cbf?logo=godot-engine&logoColor=white)
![Godot v3.2.4](https://img.shields.io/badge/Godot-v3.2.4-%23478cbf?logo=godot-engine&logoColor=white)
![Godot v3.3](https://img.shields.io/badge/Godot-v3.3-%23478cbf?logo=godot-engine&logoColor=white)
![Godot v3.3.1](https://img.shields.io/badge/Godot-v3.3.1-%23478cbf?logo=godot-engine&logoColor=white)
![Godot v3.3.2](https://img.shields.io/badge/Godot-v3.3.2-%23478cbf?logo=godot-engine&logoColor=white)
![Godot v3.3.3](https://img.shields.io/badge/Godot-v3.3.3-%23478cbf?logo=godot-engine&logoColor=white)
![Godot v3.3.4](https://img.shields.io/badge/Godot-v3.3.4-%23478cbf?logo=godot-engine&logoColor=white)
![Godot v3.4](https://img.shields.io/badge/Godot-v3.4-%23478cbf?logo=godot-engine&logoColor=white)

***
## GdUnit3 V1.1.3

 * You are welcome to test in and send me your feedback
 * You are welcome to suggest improvements
 * You are welcome to report bugs
***

GdUnit is a testing framework for Godot. GdUnit is important in the development of test-driven development and will help you to get your code bug free.

[[https://github.com/MikeSchulze/gdUnit3/wiki/images/GdUnit.png]]

## Main Features
* Fully integrated in the Godot editor
* Run test-suite(s) by using the context menu on FileSystem, ScriptEditor or GdUnitInspector
* Create test's directly from the ScriptEditor
* Configurable template for the creation of a new test-suite
* A spacious set of Asserts use to verify your code
* Argument matchers to verify the behavior of a function call by a specified argument type.
* Fluent syntax support
* Test Fuzzing support
* Mocking a class to simulate the implementation which you define the output of certain function
* Spy on a instance to verify that a function has been called with certain parameters.
* Mock or Spy on a Scene 
* Provides a scene runner to simulate interactions on a scene 
  * Simulate by Input events like mouse and/or keyboard
  * Simulate scene processing by a certain number of frames
  * Simulate scene proccessing by waiting for a specific signal
* Update Notifier to install latest version from GitHub
* Command Line Tool


## Example
``` python
extends GdUnitTestSuite

func test_example():
	assert_str("This is a example message").has_length(25).starts_with("This is a ex")
```

## Getting Started
* [Install](Install)
* [Settings](Settings)
* [Create your first Test](FirstStep)
* [Advanced Testing](advanced_testing)
* [Test Suite](TestSuite)
* [Asserts](Asserts)
* [Mocking](Mocking)
* [Spy](Spy)
* [Scene Runner](SceneRunner)
* [Fuzzing](Fuzzing)
* [Tools and Monitoring](Tools)
* [Command Line Tool](Command-Line-Tool)

## License
Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you shall be licensed under the MIT license, without any additional terms or conditions.

## Contributors welcome!
If you find bugs or have suggestions for improvement, feel free to open a issue!

