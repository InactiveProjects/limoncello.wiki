## Controller helper

This package contains a trait ```JsonApiTrait``` which provides easy integration with [JSON API](https://github.com/neomerx/json-api/) for Controllers.
 
 ```php
 class Controller
 {
     use JsonApiTrait;
 
     public function __construct()
     {
         // this class should extend FrameworkIntegration class
         $this->integration = new ...;  
         $this->initJsonApiSupport();
     }
     
     ...
}
```

This trait adds to ```Controller``` properties and methods for

- Parsing Request parameters and headers.
- Validation for Request parameters and headers.
- Matching decoders for input data based on the data type defined in ```Content-Type``` header.
- Matching encoders for output data based on the requested format in ```Accept``` header.
- Composing Responses

### Parsing Request Parameters

Parameters are parsed automatically once when any of the following methods are called

|Method                             |Description                                                                                                                        |
|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
|void getUncheckedParameters()      |Parses headers and parameters from Request. Parameters are not validated. If called more than once parses only on first call.      |
|void checkParameters()             |Validates parameters. If called more than once validates on every call.                                                            |
|ParametersInterface getParameters()|Parses headers and parameters from Request. Validates parameters. If called more than once parses and validates on first call only.|

### Parameters Validation

Trait ```JsonApiTrait``` adds a few properties which could be used for setting up validation rules (e.g. sparse fields, include, sort, paging and filters). You configure them by adding the following properties child classes

| Property with default value                     | Description                                                                                                                                                                   |
|-------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|```protected $allowedIncludePaths = [];```       | A list of allowed include paths in input parameters. Empty array ```[]``` means clients are not allowed to specify include paths and ```null``` means all paths are allowed.  |
|```protected $allowedFieldSetTypes = null;```    | A list of JSON API types which clients can sent field sets to (samples below).                                                                                                |
|```protected $allowedSortFields = [];```         | A list of allowed sort field names in input parameters. Empty array ```[]``` means clients are not allowed to specify sort fields and ```null``` means all fields are allowed.|
|```protected $allowedFilteringParameters = [];```| A list of allowed filtering input parameters. Empty array ```[]``` means clients are not allowed to specify filtering and ```null``` means all parameters are allowed.        |
|```protected $allowUnrecognizedParams = false;```| If unrecognized parameters should be allowed in input parameters.                                                                                                                                      |

```$allowedFieldSetTypes``` might be configured as

```php
// all types all fields are allowed
protected $allowedFieldSetTypes = null; 

// non of the types and fields are allowed
protected $allowedFieldSetTypes = []; 

protected $allowedFieldSetTypes = [
    // all fields for 'author' are allowed
    'author'   => null, 

    // no fields for 'comments' are allowed (all denied)
    'comments' => [],
     
     // only 'title' and 'body' fields are allowed for 'posts'
    'posts'    => ['title', 'body'], 
];
```

### Decoders Matching

The package comes with a few decoders

- ArrayDecoder (default for JSON API media type) - returns Request body (json) as ```array```
- ObjectDecoder - returns Request body (json) as ```object```
- RawDecoder - returns Request body (json) as ```string```

Method ```mixed getDocument()``` returns encoded Request body.

You might add/override default ones with your own decoders for any HTTP media types with ```CodecMatcherInterface getCodecMatcher()``` method.

### Matching decoders and encoders

Decoders and encoders are matched automatically when headers are parsed.

### Responses

The specification requires responses to have certain headers and data to be formatted. The following helper methods could be used for it

|Method                                                                                                                              |Description                                                                                                               |
|------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
|```getCodeResponse(int $statusCode)```                                                                                              | Get Response with HTTP code and empty body.                                                                              |
|```getContentResponse(mixed $data, int $statusCode = Response::HTTP_OK, DocumentLinksInterface $links = null, mixed $meta = null)```| Get Response with data (object or array of objects) encoded in JSON API format.                                          |
|```getCreatedResponse(object $resource, DocumentLinksInterface $links = null, mixed $meta = null)```                                | Get Response for HTTP code 201 (Created). The specification requires special header to be added and this method does it. |
|```getMetaResponse(mixed $meta, $statusCode = Response::HTTP_OK)```                                                                 | Get Response with HTTP code and meta information in body encoded in JSON API format.                                     |


## Error Handling

This package comes with a ```RenderContainer``` class with pre-configured mapping for most common exceptions (Exception -> HTTP code). This handy class might map exceptions to 'HTTP code only' Responses and responses that contain [JSON API Errors](http://jsonapi.org/format/#error-objects).