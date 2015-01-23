Evernest API
============

Errors
------

Errors always have these fields:

    {
      "Success": false,
      "Error":
        {
          "Message": "ExampleError",
          "HelpMessage": "This is an example error."
        }
    }

Some errors do add other fields. There is a list of errors you can get:

- BadArgument  
  Add a `Arguments` field to `Error`, which is a list of bad arguments.

- BadRequest  
  This error mean that your request's body couldn't be parsed correctly.

- MissingArgument  
  Add a `Arguments` field to `Error`, which is a list of missing arguments.

- NotImplemented  
  This means that the function you're trying to use isn't fully implemented. You should try later, or post an issue in this repository.

Routes
------

### `GET /Right/{streamId}`

Get the [rights][Right] that your [key][Key] has on the given stream. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "Right": "ReadOnly"
        }
    }


### `* GET /Right/{SourceId}/{StreamId}`

Get the [rights][Right] the the [source][Source] has on the [stream][Stream]. You must provide a [user key][UserKey]. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "Right": "ReadWrite"
        }
    }


### `* POST /Right/{SourceId}/{StreamId}/Set/{Right}`

Set the [right][Right] of the given [source][Source] on the given [stream][Stream]. You must provide a [user key][UserKey]. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "Guid": 
        }
    }

### `GET /Source`

Get some informations on the source corresponding to the given [key][Key]. You need to provide a [key][Key] in field `Key`. You will get your [source key][Key], [source][Source] name, your [source][Source] id, some informations about the user, and a list of related [streams][Strea], with their id and their [right][Right]. Your Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "Source":
            {
              "Key": "SourceKey",
              "Name": "MyPerfectSource",
              "Id": 42,
              "User":
                {
                  "Id": 1337,
                  "Name": "Bob"
                },
              "Streams":
                [
                  {
                    "Id": 27,
                    "Right": "NoRight"
                  },
                  {
                    "Id": 78,
                    "Right": "Admin"
                  }
                ]
            }
        }
    }


### `* GET /Source/{SourceId}`

Same as `GET /Source`, but you must provide a [user key][UserKey], and your [source][Source] id.


### `* POST /Source/New`

Creates a new source. You need to give your [user key][UserKey] and a [source][Source] name in field `SourceName`. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "Guid": ...,
          "Source":
            {
              "Key": "",
              "Name": ""
            }
        }
    }

### `* GET /Stream/{StreamId}`

Returns some data concerning the given stream. Need a [key][key] that has [read access][right] on this stream. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "Id": 123,
          "Name": "Example",
          "Count": 4,
          "LastEventId": 5678
        }
    }

### `GET /Stream/{StreamId}/Pull/{EventId}`

### `GET /Stream/{StreamId}/Pull/{FromEventId}/{ToEventId}`

### `GET /Stream/{StreamId}/Pull/Random`

### `POST /Stream/{StreamId}/Push`

### `GET /User/{UserId}`

### `GET /UserRight/{UserId}/{StreamId}`


Data
----

<a name="Key"></a>
`Key` description here.

<a name="UserKey"></a>
`UserKey` description here.

<a name="Right"></a>

    right := None | ReadOnly | WriteOnly | ReadWrite | Admin | Root

<a name="Stream"></a>
`Stream` description here.

<a name="Source"></a>
`Source` description here.


[Key]: #Key "Get some details"
[UserKey]: #UserKey "Get some details"
[Right]: #Right "Get some details"
[Stream]: #Stream "Get some details"
[Source]: #Source "Get some details"
