<h1 align="center">Replicated TupleSpaces</h1>

<p align="center">
  <strong>A replicated Linda-style coordination service in Java 17 and gRPC.</strong>
</p>

<p align="center">
  Blocking pattern-based tuple operations across replicated servers using Maekawa-style voter-set quorums, Protocol Buffers, and Java/Python CLI clients.
</p>

<p align="center">
  <a href="https://github.com/jorgeflmendes/replicated-tuplespaces/actions/workflows/ci.yml"><img src="https://github.com/jorgeflmendes/replicated-tuplespaces/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <img src="https://img.shields.io/badge/Java-17-20201D" alt="Java 17">
  <img src="https://img.shields.io/badge/RPC-gRPC%20%2B%20Protobuf-0F766E" alt="gRPC and Protobuf">
  <img src="https://img.shields.io/badge/Clients-Java%20%2B%20Python-20201D" alt="Java and Python clients">
</p>

<p align="center">
  <a href="#overview">Overview</a> Â·
  <a href="#architecture">Architecture</a> Â·
  <a href="#getting-started">Getting started</a> Â·
  <a href="#running-tests">Tests</a> Â·
  <a href="#limitations">Limitations</a>
</p>

## Overview

Clients talk to a front-end coordinator that orchestrates multiple TupleSpaces backend replicas over gRPC. `put` distributes tuples, `read` blocks until a regex-matching tuple is available, and `take` coordinates mutual-exclusion selection and removal across replicas using intersecting voter sets inspired by Maekawa's algorithm.

## Key features

- `put`, `read`, `take`, and `getTupleSpacesState` operations
- Protocol Buffer API contracts and generated gRPC bindings
- Java backend replicas and coordinating front-end
- Blocking Java regex pattern matching for `read` and `take`
- Maekawa-style voter sets with replica-side operation locks for distributed `take`
- Java and Python command-line clients in a multi-module Maven build

## Architecture

```mermaid
flowchart LR
    CLIENTS["Java / Python clients"] --> FRONT["Front-end service"]
    FRONT --> CONTRACT["gRPC contract"]
    CONTRACT --> R1["Backend replica"]
    CONTRACT --> R2["Backend replica"]
    CONTRACT --> R3["Backend replica"]

    FRONT --> VOTERS["Maekawa-style voter sets"]
    VOTERS --> R1
    VOTERS --> R2
    VOTERS --> R3
```

For `take`, the front-end queries a voter set for matching candidates, intersects the returned sets, picks a common tuple, and instructs all replicas to remove it while replica-side operation IDs and pattern locks prevent conflicting concurrent selections.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the request flow.

## Repository structure

```text
.
|-- contract/              # Protobuf contracts and generated bindings
|-- common/                # Shared coordination primitives
|-- single-server/         # TupleSpaces backend replica
|-- front-end/             # Client-facing coordination service
|-- client-java/           # Java CLI
|-- client-python/         # Python CLI
|-- docs/                  # Architecture documentation
`-- pom.xml                # Multi-module build
```

## Getting started

Prerequisites: Java 17, Maven 3.8+, and Python 3.10+ for the Python client.

```bash
git clone https://github.com/jorgeflmendes/replicated-tuplespaces.git
cd replicated-tuplespaces
mvn clean install
```

Start three backend replicas on ports `3001`, `3002`, and `3003`:

```bash
cd single-server
mvn exec:java -Dexec.args="3001"
```

Start the front-end:

```bash
cd front-end
mvn exec:java -Dexec.args="2001 localhost:3001 localhost:3002 localhost:3003"
```

Run either the Java or Python client:

```bash
# Java client
cd client-java
mvn exec:java -Dexec.args="localhost:2001 1"

# Python client
python -m pip install -r client-python/requirements.txt
python client-python/client_main.py localhost:2001 1
```

Example commands:

```text
put <user,42,active>
read <user,.*>
take <user,.*,active>
getTupleSpacesState
```

## Running tests

```bash
mvn test
```

GitHub Actions compiles and tests the Maven reactor on pushes and pull requests. Command-script samples under `tests/` support manual multi-process validation.

## Limitations

- Academic prototype rather than a production coordination service.
- Durable replica storage and crash recovery are outside the current scope.
- Pattern matching follows Java `String.matches(...)` semantics.
- Multi-replica scenarios require manual multi-process startup.

## Project origins

Developed for the **Distributed Systems** course at Instituto Superior TÃ©cnico, University of Lisbon ([course specification](https://github.com/tecnico-distsys/Tuplespaces-2025)).

## Usage note

No standalone repository license is currently included. Review applicable course terms before redistribution or reuse.
