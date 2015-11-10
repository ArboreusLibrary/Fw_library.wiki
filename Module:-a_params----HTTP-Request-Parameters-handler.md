The main purpose of this module is handling the parameters that retuned from _yaws_api:parse_query(Yaws_arguments)_ This function return the list with in parsed parameters, for example:
* Request: `GET /examples/test.html?param1=value1&param2=value2&param3=value3 HTTP/1.1`
* Retuned List: 
`
[
    {"param1","value1"},
    {"param2","value2"},
    {"param3","value3"},
]
`


