(Highly WIP)

MiniPB focuses on serialization/deserialization of primitive Protobuf types. As a result, most of the high-level Protobuf features are intentionally not implemented in MiniPB. Below documents how to simulate some of these features in user code.

## Enums

In Protobuf, `enum`s are treated as integers at low level. In MiniPB they are also being treated as integers. This means it is possible to use Python's `enum.IntEnum` to simulate a Protobuf `enum`.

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

First construct the `IntEnum` by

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

Then, on a deserialized message `request`, one can use

```python
corpus = Corpus(request['corpus'])
```

to turn the integer field `corpus` into an enum item. Similarly, during encoding, one can specify

```python
msg = {
    ...
    'corpus': Corpus.WEB
    ...
}
```

in the message that is going to be encoded.

TODO: MicroPython