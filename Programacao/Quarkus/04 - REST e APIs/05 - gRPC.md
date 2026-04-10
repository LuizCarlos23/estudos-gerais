# gRPC

> [[01 - RESTEasy Reactive]] | [[00 - REST e APIs MOC]]

## 📖 O que é gRPC?

RPC de **alta performance** com HTTP/2 e Protocol Buffers.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-grpc</artifactId>
</dependency>
```

```properties
quarkus.grpc.server.port=9000
quarkus.grpc.server.use-separate-server=true
```

## 📝 Protobuf Definition

```protobuf
// src/main/proto/usuario.proto
syntax = "proto3";

option java_multiple_files = true;
option java_package = "com.example.grpc";
option java_outer_classname = "UsuarioProto";

service UsuarioService {
  rpc Buscar (BuscarRequest) returns (Usuario);
  rpc Listar (Empty) returns (stream Usuario);
  rpc Criar (UsuarioInput) returns (Usuario);
  rpc Streaming (stream UsuarioInput) returns (stream Usuario);
}

message Usuario {
  int64 id = 1;
  string nome = 2;
  string email = 3;
  int32 idade = 4;
}

message BuscarRequest {
  int64 id = 1;
}

message UsuarioInput {
  string nome = 1;
  string email = 2;
  int32 idade = 3;
}

message Empty {}
```

## 🔧 Server Implementation

```java
@ApplicationScoped
public class UsuarioGrpcService extends UsuarioServiceGrpc.UsuarioServiceImplBase {
    
    @Inject
    UsuarioService service;
    
    // Unary
    @Override
    public void buscar(BuscarRequest request, StreamObserver<Usuario> responseObserver) {
        Usuario usuario = service.buscar(request.getId());
        if (usuario != null) {
            responseObserver.onNext(usuario);
            responseObserver.onCompleted();
        } else {
            responseObserver.onError(Status.NOT_FOUND.asException());
        }
    }
    
    // Server Streaming
    @Override
    public void listar(Empty request, StreamObserver<Usuario> responseObserver) {
        List<Usuario> usuarios = service.listarTodos();
        usuarios.forEach(responseObserver::onNext);
        responseObserver.onCompleted();
    }
    
    // Client Streaming
    @Override
    public StreamObserver<UsuarioInput> criar(
            StreamObserver<Usuario> responseObserver) {
        
        return new StreamObserver<>() {
            @Override
            public void onNext(UsuarioInput input) {
                Usuario user = service.salvar(input);
                responseObserver.onNext(user);
            }
            
            @Override
            public void onError(Throwable t) { }
            
            @Override
            public void onCompleted() {
                responseObserver.onCompleted();
            }
        };
    }
}
```

## 🔄 Mutiny Style (Reactive)

```java
@ApplicationScoped
public class UsuarioGrpcMutiny extends UsuarioServiceGrpc.UsuarioServiceImplBase {
    
    @Inject
    UsuarioReactiveService service;
    
    @Override
    public Uni<Usuario> buscar(BuscarRequest request) {
        return service.buscar(request.getId());
    }
    
    @Override
    public Multi<Usuario> listar(Empty request) {
        return service.listarTodos();
    }
    
    @Override
    public Multi<Usuario> streaming(Multi<UsuarioInput> requests) {
        return requests
            .onItem().transformToUniAndMerge(input -> service.salvar(input));
    }
}
```

## 🔌 Client

```java
@ApplicationScoped
public class MeuService {
    
    @Inject
    MutinyUsuarioServiceGrpc.MutinyUsuarioServiceStub stub;
    
    public Uni<Usuario> buscarRemoto(Long id) {
        return stub.buscar(BuscarRequest.newBuilder().setId(id).build());
    }
    
    public Multi<Usuario> listarRemoto() {
        return stub.listar(Empty.newBuilder().build());
    }
}
```

### Client Externo

```properties
quarkus.grpc.clients.usuario.host=grpc.externo.com
quarkus.grpc.clients.usuario.port=9000
quarkus.grpc.clients.usuario.plain-text=true
```

```java
@RegisterGrpcClient(configKey = "usuario")
MutinyUsuarioServiceGrpc.MutinyUsuarioServiceStub client;
```

## ⚡ Interceptors

```java
// Server interceptor
@GrpcGlobalServerInterceptor
public class LoggingServerInterceptor implements ServerInterceptor {
    
    @Override
    public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(
            ServerCall<ReqT, RespT> call,
            Metadata headers,
            ServerCallHandler<ReqT, RespT> next) {
        
        System.out.println("gRPC call: " + call.getMethodDescriptor().getFullMethodName());
        return next.startCall(call, headers);
    }
}

// Client interceptor
@GrpcGlobalClientInterceptor
public class AuthClientInterceptor implements ClientInterceptor {
    
    @Override
    public <ReqT, RespT> ClientCall<ReqT, RespT> interceptCall(
            MethodDescriptor<ReqT, RespT> method,
            CallOptions callOptions,
            Channel next) {
        
        return new ForwardingClientCall.SimpleForwardingClientCall<>(
                next.newCall(method, callOptions)) {
            @Override
            public void start(Listener<RespT> responseListener, Metadata headers) {
                headers.put(Metadata.Key.of("Authorization", ASCII_STRING_MARSHALLER),
                    "Bearer token");
                super.start(responseListener, headers);
            }
        };
    }
}
```

## 📊 gRPC vs REST

| Aspecto | gRPC | REST |
|---------|------|------|
| Protocolo | HTTP/2 | HTTP/1.1 ou 2 |
| Formato | Protobuf (binário) | JSON (texto) |
| Performance | Alta | Média |
| Browser | ❌ (precisa grpc-web) | ✅ |
| Streaming | ✅ Nativo | ❌ (SSE/WebSocket) |
| Type-safe | ✅ (proto) | ❌ (schema separado) |
| Debug | Difícil | Fácil |

## 🎯 Boas Práticas

- Use gRPC para service-to-service interno
- REST para APIs públicas/browser
- Protobuf define contrato primeiro
- Use Mutiny style para código reativo
- Interceptores para auth/logging
- Versione proto files
- Teste com in-process server

## 🔗 Relacionado

- [[01 - RESTEasy Reactive]]
- [[00 - REST e APIs MOC]]
