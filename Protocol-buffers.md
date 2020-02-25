Protocol buffer definitions are located inside utils > protobuf_messages

Install Protocol Buffers: https://github.com/protocolbuffers/protobuf 

To generate python module:

```
cd path/to/utils/protobuf_messages

protoc -I=. --python_out=. ./otto_communication.proto
```


For the embedded part we use nanopb

Installation: https://github.com/nanopb/nanopb

To generate .c and .h files:

```
cd path/to/utils/protobuf_messages

protoc -o otto_communication.pb otto_communication.proto

python ~/nanopb/generator/nanopb_generator.py otto_communication.pb
```

