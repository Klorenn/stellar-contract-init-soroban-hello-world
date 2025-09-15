# Stellar Contract Init Soroban Hello World

Un proyecto completo de contratos inteligentes Soroban que incluye un contrato Hello World básico y un contrato Increment con almacenamiento persistente, junto con un frontend Astro para interactuar con los contratos.

## 🚀 Características

### Contratos Inteligentes
- **Hello World Contract**: Contrato básico que retorna un saludo personalizado
- **Increment Contract**: Contrato con almacenamiento persistente que incluye:
  - `increment()` - Incrementa un contador
  - `get_current_value()` - Obtiene el valor actual
  - `decrement()` - Decrementa el contador (no va debajo de 0)
  - `reset()` - Resetea el contador a 0
  - Gestión de TTL (Time To Live) para datos persistentes
  - Logging para debugging

### Frontend
- **Astro Frontend**: Aplicación web moderna con TypeScript
- **Diseño Responsivo**: UI limpia y moderna
- **Integración Stellar**: Lista para conectar con contratos desplegados

## 📁 Estructura del Proyecto

```
stellar-contract-init-soroban-hello-world/
├── contracts/
│   ├── hello_world/          # Contrato Hello World
│   │   ├── Cargo.toml
│   │   ├── Makefile
│   │   └── src/
│   │       ├── lib.rs        # Código del contrato
│   │       └── test.rs       # Pruebas unitarias
│   └── increment/            # Contrato Increment
│       ├── Cargo.toml
│       ├── Makefile
│       └── src/
│           ├── lib.rs        # Código del contrato
│           └── test.rs       # Pruebas unitarias
├── frontend/                 # Aplicación Astro
│   ├── src/
│   │   ├── layouts/
│   │   ├── pages/
│   │   └── components/
│   ├── packages/             # Para TypeScript bindings
│   └── public/
├── Cargo.toml               # Configuración del workspace
└── README.md
```

## 🛠️ Instalación y Configuración

### Prerrequisitos
- Rust 1.70+ con target `wasm32v1-none`
- Node.js 20+
- Stellar CLI (opcional para despliegue)

### Instalación de Rust
```bash
# Instalar Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Agregar target WebAssembly
rustup target add wasm32v1-none
```

### Instalación de Stellar CLI (Opcional)
```bash
# Windows
winget install --id Stellar.StellarCLI

# macOS/Linux
brew install stellar-cli

# O desde código fuente
cargo install stellar-cli
```

## 🧪 Ejecutar Pruebas

```bash
# Ejecutar todas las pruebas
cargo test

# Ejecutar pruebas con logs
cargo test -- --nocapture
```

## 🔨 Compilar Contratos

```bash
# Compilar todos los contratos
cargo build --target wasm32v1-none --release

# Los archivos .wasm se generan en:
# target/wasm32v1-none/release/hello_world.wasm
# target/wasm32v1-none/release/increment.wasm
```

## 🚀 Desplegar a Testnet

```bash
# Configurar red Testnet
stellar config network add --network testnet --rpc-url https://soroban-testnet.stellar.org:443 --network-passphrase "Test SDF Network ; September 2015"

# Desplegar Hello World
stellar contract deploy --wasm target/wasm32v1-none/release/hello_world.wasm --source-account alice --network testnet --alias hello_world

# Desplegar Increment
stellar contract deploy --wasm target/wasm32v1-none/release/increment.wasm --source-account alice --network testnet --alias increment
```

## 🎯 Interactuar con Contratos

```bash
# Llamar función hello
stellar contract invoke --id <CONTRACT_ID> --source-account alice --network testnet -- hello --to "World"

# Llamar función increment
stellar contract invoke --id <CONTRACT_ID> --source-account alice --network testnet -- increment
```

## 🌐 Frontend

```bash
# Instalar dependencias
cd frontend
npm install

# Generar TypeScript bindings (después del despliegue)
stellar contract bindings typescript --network testnet --contract-id hello_world --output-dir packages/hello_world

# Iniciar servidor de desarrollo
npm run dev
```

## 📊 Resultados de Pruebas

```
running 1 test
test test::test ... ok

running 4 tests
test test::test ... ok
test test::test_reset ... ok
test test::test_get_current_value ... ok
test test::test_decrement ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

## 🔧 Configuración del Workspace

El proyecto está configurado como un workspace de Rust con:
- **Soroban SDK v22**: Para desarrollo de contratos
- **Perfil de Release Optimizado**: Para mantener contratos bajo 64KB
- **Target WebAssembly**: `wasm32v1-none`

## 📝 Funciones de los Contratos

### Hello World Contract
```rust
pub fn hello(env: Env, to: String) -> Vec<String>
```
- **Entrada**: `String` - Nombre a saludar
- **Salida**: `Vec<String>` - `["Hello", input_string]`

### Increment Contract
```rust
pub fn increment(env: Env) -> u32                    // Incrementa y retorna nuevo valor
pub fn get_current_value(env: Env) -> u32            // Obtiene valor actual
pub fn decrement(env: Env) -> u32                    // Decrementa (mínimo 0)
pub fn reset(env: Env) -> u32                        // Resetea a 0
```

## 🎨 Frontend Features

- **Diseño Moderno**: UI limpia con gradientes y sombras
- **Responsive**: Adaptable a diferentes tamaños de pantalla
- **TypeScript**: Tipado estático para mejor desarrollo
- **Stellar SDK**: Integración lista para contratos

## 📚 Recursos Adicionales

- [Documentación de Soroban](https://soroban.stellar.org/docs)
- [Stellar Developer Portal](https://developers.stellar.org/)
- [Astro Documentation](https://docs.astro.build/)

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más detalles.

## 🎉 Estado del Proyecto

✅ **Contratos Compilados y Probados**
✅ **Frontend Configurado**
✅ **Tests Pasando (5/5)**
✅ **Documentación Completa**
⏳ **Listo para Despliegue** (requiere Stellar CLI)

---

**¡Desarrollado con ❤️ usando Soroban y Stellar!**