# syntax=docker/dockerfile:1

# Imagen del intérprete amfrustlox.
# Se construye desde esta carpeta (la que contiene Cargo.toml):
#   docker build -t amfrustlox .

# ---- Etapa 1: compilación (la imagen oficial de Rust incluye gcc, que necesita mimalloc) ----
FROM rust:1-bookworm AS build
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --release --locked

# ---- Etapa opcional: pruebas ----
# Solo se ejecuta al pedirla:  docker build --target test .
FROM build AS test
COPY tests ./tests
COPY examples ./examples
RUN cargo test --release --locked

# ---- Etapa final: imagen pequeña solo con el binario (es la que se construye por defecto) ----
FROM debian:bookworm-slim AS runtime
RUN useradd --system --create-home lox
COPY --from=build /app/target/release/amfrustlox /usr/local/bin/amfrustlox
COPY examples /ejemplos
USER lox
# Los programas propios se montan en /programas (ver README)
WORKDIR /programas
ENTRYPOINT ["amfrustlox"]
