SPIR-V output writes `length()` of an element of a structured or byte-address buffer array, such as
`bufs[1].length()`, as `OpArrayLength` of that buffer, as it already did for `buffer_dimensions(bufs[1])`.
It used to refuse the call as a call through a function pointer (#3812).
