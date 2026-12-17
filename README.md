# Kurova_API_places

Búsqueda geográfica e importación de lugares con PostGIS.

El dominio declara reglas y puertos. Aplicación coordina casos de uso. Infraestructura concentra adaptadores. Sólo cmd/api elige implementaciones concretas.

## Estado inicial

Sólo se incluye la estructura de paquetes Rust. Las entradas están vacías y todavía no se ejecutan funciones de producto.

## Verificación

Con rustup y el compilador nativo de la plataforma instalados, ejecutar desde la raíz.

~~~sh
cargo fmt --all --check
cargo check --workspace --all-targets --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
~~~

## Ramas

La rama main conserva la base estable. Integrar cada rama feature/* en develop mediante revisión antes de preparar una entrega a main.
