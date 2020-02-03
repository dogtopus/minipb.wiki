## Creating schema

MiniPB takes either a format string or a key-value format list as the schema.

The main difference between these two methods is the format of the input/output data. A format-string-loaded `Wire` object serializes/deserializes given objects like `struct`. That is, `decode()` takes multiple arguments as the input and outputs a bytes object. `encode()` takes a bytes object and outputs a tuple. A key-value-format-list-loaded `Wire` object, on the other hand, behaves more like a conventional object serializer/deserializer (like `json`). That is, `encode()` takes a single dictionary with keys corresponding to the schema and outputs a bytes object. `decode()` takes a bytes object and outputs a dictionary.

As for the pros and cons, format string offers more compact code while key-value format list makes the serialization/deserialization code more readable and allows easier e.g. ORM support via Marshmallow.

To create the schema using format string, use:

```python
import minipb

schema = minipb.Wire('UV')
```

Alternatively, to create the schema using key-value format list, use:

```python
import minipb

schema = minipb.Wire((
    ('some_string', 'U'),
    ('some_int', 'V'),
))
```

See [Schema Representations](./Schema-Representations) for list of available format characters and their corresponding Protobuf primitive type.

## Serialize/Deserialize

To serialize some objects, use:

```python
encoded = schema.encode('hello', 1) # if using format string
encoded = schema.encode({'some_string': 'hello', 'some_int': 1}) # if using key-value format list

# Alternatively, use this to do one-off serialization without explicitly create a `Wire` object.
encoded = minipb.encode('UV', 'hello', 1)
# Same style also works for key-value format list, but looks less pretty.
```

Similarly, to deserialize some objects, use:

```python
decoded = schema.decode(encoded)
# Returns ('hello', 1) if using format string, or {'some_string': 'hello', 'some_int': 1} if using key-value format list

# Alternatively, use this to do one-off deserialization without explicitly create a `Wire` object.
decoded = minipb.decode('UV', encoded)
```

## Schema-less encoding/decoding

MiniPB offers the `RawWire` class that encodes and decodes data without a schema. For decoding it simply splits all the fields in the serialized bytes into a list of dictionaries that contains all the information included in the original serialized data. Similarly the encoding assembles the output from the decoder back to bytes.

TODO: add examples