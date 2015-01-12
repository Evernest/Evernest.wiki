Evernest API
============

Routes
------

    /Right/{sourceId}/{streamId}

Get the [right][right] of the stream. Requires the [key][key] field.

    /Right/{sourceId}/{streamId}/Set/{right}

Set the [right][right] of the stream. You must be connected.

    /Source/{sourceId}

Get the source corresponding to the given source id ({[sourceId][sourceId]}).

    /Source/New

Creates a new source. You need to give your key, the stream id ([streamId][streamId]), the source name ([sourceName][sourceName]) and the source access right ([accessRight][accessRight]).

    /Stream/{id}
    /Stream/{id}/Pull/{arg0}
    /Stream/{id}/Pull/{arg0}/{arg1}
    /Stream/{id}/Pull/Random
    /Stream/{id}/Push

[Stream]

    /User/{id}
    Add user ?

[User]

    /UserRight/{id}/{streamId}


Data
----

<a name="right"></a>

    right := None | ReadOnly | WriteOnly | ReadWrite | Admin | Root



[right]: #right "Get some details"
[streamId]: #streamId "Get some details"
[sourceName]: #sourceName "Get some details"
[accessRight]: #accessRight "Get some details"