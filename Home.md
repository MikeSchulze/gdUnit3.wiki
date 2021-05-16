# GdUnit3 - Godot Unit Test Framework ![Godot v3.2](https://img.shields.io/badge/Godot-v3.2-%23478cbf?logo=godot-engine&logoColor=white)

***
## GdUnit3 Beta Phase 
## Please notice the plugin is still in beta phase and has current no acceptance to be bug free or complete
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
* A spacious set of Asserts use to verfy your code
* Argument matchers to verify the behavior of a function call by a specified argument type.
* Fluentable syntax support
* Test Fuzzing support
* Mocking a class to simulate the implementation which you define the output of certain function
* Spy on a instance to verify that a function has been called with certain parameters.
* Mock or Spy on a Scene 
* Scene runner to simulate interactions on a scene (Input events like mouse and/or keyboard)
* Command Line Tool [[Command-Line-Tool]]


## Example
``` python
extends GdUnitTestSuite

func test_example():
	assert_str("This is a example message").has_length(25)
	assert_str("This is a example message").starts_with("This is a ex")
```

## Getting Started
* [Install](Install)
* [Create your first Test](FirstStep)
* [Advanced Testing](advanced_testing)
* [Test Suite](TestSuite)
* [Asserts](Asserts)
* [Mocking](Mocking)
* [Spy](Spy)
* [Fuzzing](Fuzzing)
* [Tools and Monitoring](Tools)
* [Command Line Tool](Command-Line-Tool)

## License
Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you shall be licensed under the MIT license, without any additional terms or conditions.

## Contributors welcome!
If you find bugs or have suggestions for improvement, feel free to open a issue!

