(Highly WIP)

MiniPB focuses on serialization/deserialization of primitive Protobuf types. As a result, most of the high-level Protobuf features are intentionally not implemented in MiniPB. Below documents how to simulate some of these features in user code.

## Enums

In Protobuf, `enum`s are treated as 32-bit signed vints at low level. This means it is possible to use Python's `enum.IntEnum` along with field type `t` to simulate a Protobuf `enum`.

For example, give the following example copied from Protobuf documentation:

`enum.IntEnum` 
```proto
message SearchRequest {
  string query = 1;
  int32 page_number = 2;
  int32 result_per_page = 3;
  enum Corpus {
    UNIVERSAL = 0;
    WEB = 1;
    IMAGES = 2;
    LOCAL = 3;
    NEWS = 4;
    PRODUCTS = 5;
    VIDEO = 6;
  }
  Corpus corpus = 4;
}
```

First you write the schema like this:

```python
import minipb

search_req_schema = minipb.Wire((
    ('query', 'U'),
    ('page_number', 't'),
    ('result_per_page', 't'),
    ('corpus', 't'), # Note that we are using the regular t type
))

Then you construct the `IntEnum` by

```python
import enum

class Corpus(enum.IntEnum):
    UNIVERSAL = 0
    WEB = 1
    IMAGES = 2
    LOCAL = 3
    NEWS = 4
    PRODUCTS = 5
    VIDEO = 6
```

Then, on a deserialized message `request` (via `request = search_req_schema.decode(<some_msg>)`), you can use

```python
corpus = Corpus(request['corpus'])
```

to turn the integer field `corpus` into an enum item. Similarly, during encoding, you can use

```python
request = {
    ...
    'corpus': Corpus.WEB
    ...
}
msg = search_req_schema.encode(request)
```

to encode the message using an enum item. Note that this only works with IntEnum/IntFlag because they will be implicitly converted to a regular `int` during message encoding.

TODO: MicroPython