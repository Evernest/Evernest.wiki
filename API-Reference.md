Evernest API
============

- Overview
- Authentication
- Data structures
  - Overview
  - [Event][Event]
  - [Right][Right]
  - [Stream][Stream]
  - [Source][Source]
  - [User][User]
- API Routes
  - Overview
  - [`/Right`][Route_Right]
  - [`/Stream`][Route_Stream]
  - [`/Source`][Route_Source]
  - [`/User`][Route_User]


Overview
--------

Not case sensitive


Authentication <a name="Authentication"></a>
--------------

Authentication system is working with keys. When a program asks something to the API, it must provide a key (usually in the http request's body) that will allow him to explain what it is and what it is allowed to do.

There are two kind of keys: *user* keys and *source* keys.

User keys allow the program that use it to act as if it was you. Such a key can do a lot of things, like create [stream][Stream], [sources][Source], change [rights][Right]… For obvious security reason, and because this case shouldn't happen really often, API doesn't allow a user key to delete anything, or to get or modify informations on your user. These actions can only be done on the website. You can easely create a new or delete a user key with the website.

Source keys (or just keys) are really limited keys. They allow a program to authenticate itself as a [source][Source]. Sources only have access to some streams, and can have a really limited access (see [rights][Right]). You can create, modify, delete them with a user key, or directly *via* the website.
You may want to read [this](https://github.com/Evernest/Evernest/wiki/Concepts:-Events,-Streams-and-Rights#sources) part of the wiki to understand better the concept of source.

To use a key, you simply need to write it in your request. You can write it in the JSon request's body, or as a get parameter. For a source key, the parameter name is simply `Key`. For a user key, the parameter name is `UserKey`. Some API endpoints need a `Key` parameter while some others need a `UserKey` parameter. You can't use a user key as a key, or a key as a user key.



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

### `GET /Right/{StreamId}` <a name="Route_Right"></a>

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


### `GET /Source` <a name="Route_Source"></a>

Get some informations on the source corresponding to the given [key][Key]. You need to provide a [key][Key] in field `Key`. You will get your [source key][Key], [source][Source] name, your [source][Source] id, some informations about the user, and a list of related [streams][Stream], with their id and their [right][Right]. Your Return value looks like:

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
                  "Id": 1337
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


### `GET /Stream/{StreamId}` <a name="Route_Stream"></a>

Returns some data concerning the given stream. Need a [key][key] that has [read access][right] on this stream. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "Stream":
            {
              "Id": 123,
              "Name": "Example",
              "Count": 4,
              "LastEventId": 5678
           }
        }
    }


### `GET /Stream/{StreamId}/Pull/{EventId}`

Get the [event][Event]. You must provide a [key][Key] that has [read access][Right] to the [stream][Stream]. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "Event":
            {
              ?
            }
        }
    }


### `GET /Stream/{StreamId}/Pull/{FromEventId}/{ToEventId}`

Get all events between `FromEventId` and `ToEventId` (inclusive ?). You need to provide a [key][Key] that has [read access][Right] to the [stream][Stream]. Return value looks like:

    {
      "Succes": true,
      "Response":
        {
          "Events":
            [
              {
                ?
              }
            ]
        }
    }


### `GET /Stream/{StreamId}/Pull/Random`

Same as `/Stream/{StreamId}/Pull/{EventId}`, except that you don't choose `EventId`.


### `POST /Stream/{StreamId}/Push`

Push a new [event][Event]. You need to provide a [key][Key] that has [write access][Right] to the [stream][Stream]. You must provide a `Message` field in your body containing the new event's message. Return value looks like:

    ?


### `* GET /User` <a name="Route_User"></a>

Get informations on the user represented by the [user key][UserKey] that you must provide. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "User":
            {
              "Id": ,
              "Name": "",
              "Sources":
                [
                  {
                    "Id": 
                  },
                  {
                    "Id": 
                  }
                ],
              "Streams":
                [
                  {
                    "Id": 
                  },
                  {
                    "Id":
                  }
                ]
            }
        }
    }


### `GET /User/{UserId}`

Get informations on the user represented by its id. Return value looks like:

    {
      "Success": true,
      "Response":
        {
          "User":
            {
              "Id": ,
              "Name": ""
            }
        }
    }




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
[Event]: #Event "Get some details"
[User]: #User "Get some details"

[Route_Stream]: #Route_Stream "Get some details"
[Route_Source]: #Route_Source "Get some details"
[Route_Right]: #Route_Right "Get some details"
[Route_User]: #Route_User "Get some details"

