*** is_emitted
Waits until the given signal is emitted or the timeout occures and fails
#+BEGIN_QUOTE
``` python
func assert_signal(<instance :Object>).is_emitted(<signal_name>, [args :Array]) -> GdUnitSignalAssert
```
``` python
	# waits until the signal "door_opened" is emitted by the instance or fails after default timeout of 2s
	yield(assert_signal(instance).is_emitted("door_opened"), "completed")
```
#+END_QUOTE

*** is_not_emitted
Waits until the specified timeout to check if the signal was NOT sent
#+BEGIN_QUOTE
``` python
func assert_signal(<instance :Object>).is_not_emitted(<signal_name>, [args :Array]) -> GdUnitSignalAssert
```
``` python
	# waits until 2s and verifies the signal "door_locked" is not emitted
	yield(assert_signal(instance).is_not_emitted("door_locked"), "completed")
```
#+END_QUOTE


*** wait_until
Sets the timeout in ms to wait.
#+BEGIN_QUOTE
``` python
func assert_signal(<instance :Object>).wait_until(<timeout>) -> GdUnitSignalAssert
```
``` python
	# waits until 5s the signal "door_closed" is emitted or fail
	yield(assert_signal(instance).wait_until(5000).is_emitted("door_closed"), "completed")
```
#+END_QUOTE