*** is_null
Verifies that the current value is null.
#+BEGIN_QUOTE
``` python
func assert_dict(<current>).is_null() -> GdUnitDictionaryAssert
```
``` python
	# this assertion succeeds
  assert_dict(null).is_null()
	
	# should fail because the dictionary is not null
   assert_dict({}).is_null()
```
#+END_QUOTE

*** is_not_null
Verifies that the current value is not null.
#+BEGIN_QUOTE
``` python
func assert_dict(<current>).is_not_null() -> GdUnitDictionaryAssert
```
``` python
	# this assertion succeeds
	assert_dict({}).is_not_null()
	
	# should fail because the dictionary is null
	assert_dict(null).is_not_null()
```
#+END_QUOTE