# Welcome to the gRPC-with-envoy wiki!


## gRPC client -----> Envoy proxy -----> gRPC server

Here gRPC is using JSON encoding, we can use protobuf as well.


## Envoy command:    

_envoy --config-path <PATH to envoy file>/envoy-config.yaml_

Debug Mode:

_envoy --config-path <PATH to envoy file>/envoy-config.yaml -l debug_