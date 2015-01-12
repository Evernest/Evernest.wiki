Evernest API
============

Routes
------

    /Right/{sourceId}/{streamId}

Get the right of the stream.

    /Right/{sourceId}/{streamId}/Set/{right}

Set the right of the stream.

    /Source/{id}
    /Source/New

[Source]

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

    right := None | ReadOnly | WriteOnly | ReadWrite | Admin | Root

