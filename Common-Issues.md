* If you really want to test your method properly, you can test it against Array#inject itself
* You can use empty? rather than self == []
* inject doesn't return nil if you pass a value to inject, it will return the value you pass to the method
