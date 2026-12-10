<div align="center">

  <!-- BANNER ANIMADO SUPERIOR -->
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:7c3aed&height=220§ion=header&text=SCARLL%20MEDIA&fontSize=72&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Centro%20Multimedia%20Nativo%20de%20Nueva%20Generaci%C3%B3n%20para%20Windows&descAlignY=60&descSize=18" width="100%" alt="Scarll Media Banner"/>

  <!-- TEXTO ANIMADO (TYPING SVG) -->
  <a href="https://github.com/Salvadiux">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=1000&color=A855F7¢er=true&vCenter=true&multiline=false&width=750&height=45&lines=YouTube+%2B+YouTube+Music+%2B+Biblioteca+Local+en+un+solo+lugar;Construido+100%25+en+Rust+para+Windows+10%2F11+x64;Letras+Sincronizadas+Palabra+por+Palabra+%26+Traducci%C3%B3n;Arquitectura+Modular%2C+R%C3%A1pida+y+Totalmente+Personalizable" alt="Typing SVG" />
  </a>

  <br/>

  <!-- BADGES DE ESTADO Y TECNOLOGÍA -->
  <p>
    <img src="https://img.shields.io/badge/Estado-En_Desarrollo_Activo-8b5cf6?style=for-the-badge&logo=github&logoColor=white" alt="Estado"/>
    <img src="https://img.shields.io/badge/Lenguaje-Rust_2024-DEA584?style=for-the-badge&logo=rust&logoColor=black" alt="Rust"/>
    <img src="https://img.shields.io/badge/Plataforma-Windows_10_%7C_11_x64-0078D6?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows"/>
    <img src="https://img.shields.io/badge/Motor_Video-libmpv_%2B_D3D11-10B981?style=for-the-badge&logo=mpv&logoColor=white" alt="libmpv"/>
    <img src="https://img.shields.io/badge/Base_de_Datos-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  </p>

  <!-- NAVEGACIÓN RÁPIDA -->
  <p>
    <a href="#-visión-del-proyecto">Visión</a> •
    <a href="#-características-principales">Características</a> •
    <a href="#-arquitectura-del-sistema">Arquitectura</a> •
    <a href="#-stack-tecnológico">Stack</a> •
    <a href="#-roadmap-de-desarrollo">Roadmap</a> •
    <a href="#-compilación">Compilación</a>
  </p>

</div>

---

## 🌌 Visión del Proyecto

**Scarll Media** es un centro multimedia de escritorio nativo diseñado para unificar música, video, transmisiones en directo y archivos locales bajo una **experiencia visual propia, fluida y sin dependencias de navegadores embebidos**.

> *"Scarll Media es dueño de su experiencia, no una simple colección de ventanas web."*

En lugar de dividir tu entretenimiento entre pestañas del navegador, clientes pesados de Electron o reproductores aislados, **Scarll Media** combina la potencia de **Rust**, aceleración por hardware en Windows y un sistema de proveedores modulares para ofrecer velocidad instantánea, bajo consumo de memoria y personalización total.

<br/>

<!-- SECCIÓN DE PREVIEW / MOCKUP -->
<div align="center">
  <img src="https://via.placeholder.com/960x500/0f0c29/a855f7?text=SCARLL+MEDIA+%E2%80%94+UI+PREVIEW+(PR%C3%93XIMAMENTE)" alt="Scarll Media Preview" width="90%" style="border-radius: 12px;"/>
  <br/>
  <sub><i>Interfaz nativa con fondos dinámicos, transparencia personalizada, panel de letras sincronizadas y modo Picture-in-Picture.</i></sub>
</div>

---

## ✨ Características Principales

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎵 Ecosistema Musical Avanzado</h3>
      <ul>
        <li><b>Catálogo YouTube Music:</b> Canciones, álbumes, artistas, radios inteligentes y recomendaciones.</li>
        <li><b>Audio de Alta Precisión:</b> Reproducción <i>Gapless</i>, <i>Crossfade</i> configurable, normalización de volumen y ecualizador.</li>
        <li><b>Búsqueda Federada:</b> Consulta simultánea en música, videos y biblioteca local sin duplicados.</li>
        <li><b>Scrobbling & Social:</b> Integración con Discord Rich Presence, Last.fm y ListenBrainz.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎬 Reproducción de Video y Directos</h3>
      <ul>
        <li><b>Motor Nativo Acelerado:</b> Decodificación por hardware (<code>D3D11VA</code> / <code>NVDEC</code>) mediante <code>libmpv</code>.</li>
        <li><b>Streaming Moderno:</b> Soporte para VOD en alta definición, directos con DVR, pistas de audio múltiples y subtítulos.</li>
        <li><b>Funciones Inteligentes:</b> Modo <i>Picture-in-Picture</i> (PiP), mini-reproductor y soporte para SponsorBlock / DeArrow.</li>
        <li><b>Modo Dual:</b> Alterna instantáneamente entre el modo audio puro y el reproductor de video.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎤 Sistema de Letras de Primera Clase</h3>
      <ul>
        <li><b>Sincronización Exacta:</b> Letras sincronizadas palabra por palabra (karaoke) y línea por línea.</li>
        <li><b>Multi-idioma:</b> Traducciones en tiempo real y romanización automática (Romaji, Pinyin, etc.).</li>
        <li><b>Múltiples Fuentes:</b> Resolución inteligente desde Better Lyrics, Unison, LRCLib y Musixmatch.</li>
        <li><b>Interactivo:</b> Salta a cualquier momento de la canción haciendo clic sobre una línea y ajusta el desfase en ms.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🪟 Integración Profunda con Windows</h3>
      <ul>
        <li><b>Controles del Sistema (SMTC):</b> Teclas multimedia físicas y overlay nativo de Windows 10/11.</li>
        <li><b>Barra de Tareas y Bandeja:</b> Controles rápidos en miniatura, progreso en icono y modo segundo plano.</li>
        <li><b>Biblioteca Persistente (SQLite):</b> Tus playlists, historial y favoritos viven localmente, inmunes a cambios externos.</li>
        <li><b>Personalización Total:</b> Temas dinámicos, fondos personalizados con desenfoque, tipografías y layouts modulares.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🏗️ Arquitectura del Sistema

Scarll Media está construido bajo una **Arquitectura Hexagonal (Ports & Adapters)** en Rust. El núcleo (`scarll-core`) es 100% agnóstico a las APIs externas, garantizando estabilidad y facilidad para añadir nuevas fuentes en el futuro.

```mermaid
graph TD
    UI["🎨 SCARLL UI (Interfaz Nativa Windows)"] --> CORE["⚙️ SCARLL CORE (Dominio, Cola, Eventos, SQLite)"]
    
    subgraph Providers ["🔌 Sistema de Proveedores Desacoplados"]
        YTM["🎵 scarll-ytm (YouTube Music + Letras)"]
        YT["📺 scarll-yt (YouTube + SABR/UMP)"]
        LOCAL["💾 scarll-local (Escáner de Archivos)"]
        API["🔑 Official API (google-youtube3)"]
    end

    CORE <--> YTM
    CORE <--> YT
    CORE <--> LOCAL
    CORE <--> API

    subgraph Media ["🔊 Subsistema Multimedia Unificado"]
        CTRL["🎛️ PlaybackController (Estado Único)"]
        AUDIO["🎧 Audio Engine (DSP, Gapless, Crossfade, EQ)"]
        VIDEO["🎞️ Video Engine (libmpv + D3D11 Hardware Accel)"]
    end

    CORE --> CTRL
    CTRL --> AUDIO
    CTRL --> VIDEO
    AUDIO --> WIN["🪟 Windows 10/11 (WASAPI, SMTC, Taskbar, Tray)"]
    VIDEO --> WIN
```

### 📂 Estructura del Workspace

```text
scarll-media/
├── Cargo.toml                 # Workspace principal y gestión centralizada de dependencias
├── crates/
│   ├── scarll-core/           # Modelos de dominio, traits de proveedores, controlador y SQLite
│   ├── scarll-ytm/            # Adaptador de YouTube Music y proveedores de letras sincronizadas
│   ├── scarll-yt/             # Adaptador de YouTube normal, canales, directos y streams
│   ├── scarll-media/          # Motor unificado de audio (DSP) y video (libmpv)
│   └── scarll-ui/             # Interfaz nativa de escritorio y temas personalizables
└── assets/                    # Iconos, shaders, temas base y recursos visuales
```

---

## 🛠️ Stack Tecnológico

<div align="center">
  <img src="https://skillicons.dev/icons?i=rust,windows,sqlite,git,github,vscode&theme=dark" alt="Tech Stack"/>
</div>

<br/>

<details>
<summary><b>🔍 Ver desglose detallado de bibliotecas y motores internos</b></summary>
<br/>

| Capa | Tecnología / Crate | Responsabilidad |
| :--- | :--- | :--- |
| **Core & Async** | `tokio`, `async-trait`, `thiserror` | Concurrencia sin bloqueos, búsqueda federada y manejo de errores tipado. |
| **Red & Protocolos** | `reqwest` (`rustls`), `serde_json` | Comunicación HTTP/2 segura y parsers tolerantes a cambios de esquema. |
| **Motor de Audio** | `symphonia`, `rodio`, `cpal` | Decodificación pura en Rust, DSP, crossfade, gapless y salida WASAPI. |
| **Motor de Video** | `libmpv` (`D3D11VA`) | Reproducción fluida 1080p/4K, directos, subtítulos y Picture-in-Picture. |
| **Persistencia** | `rusqlite` / `sqlx` (SQLite) | Almacenamiento local de biblioteca, historial, caché de letras y ajustes. |
| **Integración OS** | `windows` (WinRT / Win32 API) | Controles multimedia SMTC, barra de tareas, notificaciones y bandeja. |

</details>

---

## 🗺️ Roadmap de Desarrollo

- [x] **Fase 0 — Arquitectura & Auditoría:** Diseño hexagonal, separación de proveedores y definición de contratos.
- [ ] **Fase 1 — `scarll-core`:** Modelos de dominio (`MediaId`), traits de proveedores, bus de eventos y esquema SQLite.
- [ ] **Fase 2 — Subsistema Musical (`scarll-ytm`):** Búsqueda, reproducción de audio, cola inteligente y letras sincronizadas.
- [ ] **Fase 3 — YouTube Normal (`scarll-yt`):** Videos, canales, playlists, subtítulos y transmisiones en directo.
- [ ] **Fase 4 — Motor Multimedia Unificado:** Sincronización Audio/Video con `libmpv`, PiP y controles SMTC de Windows.
- [ ] **Fase 5 — Interfaz Scarll UI:** Motor de temas, fondos dinámicos, efectos de desenfoque y personalización de usuario.
- [ ] **Fase 6 — Pulido & Optimización:** Precarga inteligente, caché en disco, Discord RPC y empaquetado portátil para Windows.

---

## 🚀 Compilación

> **Nota:** El proyecto se encuentra actualmente en fase inicial de construcción.

### Requisitos previos (Windows 10/11 x64)
1. **Rust Toolchain** (`stable-x86_64-pc-windows-msvc`) instalado vía [rustup](https://rustup.rs/).
2. **Visual Studio Build Tools** (C++ Desktop Development).
3. Binario `libmpv-2.dll` en el `PATH` del sistema o junto al ejecutable compilado.

```bash
# Clonar el repositorio
git clone [https://github.com/Salvadiux/scarll-media.git](https://github.com/Salvadiux/scarll-media.git)
cd scarll-media

# Verificar compilación del workspace
cargo check --workspace

# Ejecutar en modo desarrollo
cargo run --release
```

---

## 📄 Licencias y Atribuciones

* El núcleo, la interfaz y la arquitectura propia de **Scarll Media** son desarrollados por **Salvadiux**.
* Este proyecto estudia e integra conceptos y componentes del ecosistema open-source en Rust (`ytm-rs`, `innertube-rs`, `RustTube`, `RustyPipe`, `libmpv`), respetando las licencias individuales de cada dependencia y manteniendo un inventario transparente de componentes.

---

<div align="center">

  **Desarrollado con 💜 y 🦀 por [Salvadiux](https://github.com/Salvadiux)**

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:302b63,100:0f0c29&height=110§ion=footer" width="100%" alt="Footer Wave"/>

</div>
