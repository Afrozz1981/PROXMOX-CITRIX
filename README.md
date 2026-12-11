# Despliegue Proxmox VE + Citrix VDI — Visualización Interactiva (9:16)

Animación vectorial interactiva en formato vertical **9:16 (`540×960`)** sobre fondo negro puro (`#050505`), diseñada para grabación limpia y demostraciones técnicas de arquitectura de virtualización empresarial (**Proxmox VE + Citrix Virtual Apps and Desktops**).

## Características Principales

- **Modo limpio 9:16 para grabación:** Sin barras, botones ni menús superpuestos; renderizado 100% en SVG con precisión geométrica y marca de agua central `PROXMOX + CITRIX`.
- **8 Fases Técnicas Reales en Secuencia:**
  1. **01 · PROXMOX VE:** Instalación Bare-Metal Debian/PVE, Configuración Kernel & IOMMU, Repositorios Enterprise & Certs.
  2. **02 · CLÚSTER PVE:** Anillo Corosync & Quórum HA, Fencing Watchdog & Alta Disp., Sincronización NTP & SSH Keys.
  3. **03 · REDES Y VLANS:** LACP Bonding 10GbE (`bond0`), Open vSwitch & Trunk VLANs, Segmentación Gestión / VDI / SAN.
  4. **04 · DATASTORES:** Pool ZFS / Ceph RBD distribuido, Montaje NFS/iSCSI ISO & Backups, Validación IOPS y replicación.
  5. **05 · PLANTILLAS VM:** Golden Image Windows Server / W11, VirtIO Drivers & QEMU Guest Agent, Sysprep & Conversión a Template.
  6. **06 · VMs CORE:** Despliegue Active Directory & DNS, Servidor SQL & Licencias Citrix, Políticas GPO & Certificados PKI.
  7. **07 · CITRIX INFRA:** Delivery Controllers (DDC) & Studio, StoreFront & Citrix Gateway ADC, Conexión Hosting Proxmox / MCS.
  8. **08 · ENTREGA VDI:** Instalación VDA en Master Image, Creación Machine Catalogs (MCS), Delivery Groups & Acceso Workspace.
- **HUD Central tipo Diagrama de Flujo:** Muestra el progreso de los 3 sub-procesos de cada fase cada `0.85s` (`[ -- ]` → `[ >> ]` naranja → `[ OK ]` verde brillante `#4ade80`).
- **Control de Dependencias con Aviso `💬`:** Si se selecciona una fase futura sin haber completado las previas, el personaje se desplaza al nodo, lo marca en `[BLOQUEADA]`, muestra el globo `💬 Requiere Fase XX` y regresa automáticamente a la fase pendiente correspondiente.
- **Cierre de Ciclo (`TODO DESPLEGADO`):** Al finalizar las 8 fases y cerrar el anillo energético cian, el personaje vuelve al núcleo central mostrando `💬 TODO DESPLEGADO` antes de reiniciar el ciclo automáticamente.

## Estructura del Repositorio

```text
proxmox-citrix-deploy-flow/
├── index.html          # Aplicación completa autocontenida (HTML5 + CSS3 + SVG + JS)
├── README.md           # Documentación del proyecto
├── LICENSE             # Licencia MIT
└── .gitignore          # Exclusiones estándar
```

## Uso y Controles

1. **GitHub Pages / Navegador:** Abre `index.html` directamente en cualquier navegador moderno o actívalo mediante **Settings → Pages** en tu repositorio de GitHub.
2. **Inicio Automático:** La simulación arranca automáticamente en bucle infinito al cargar la página.
3. **Tecla `Espacio` (Fase y avanzar):** Completa al instante la fase actual y avanza a la siguiente.
4. **Clic / Toque en cúmulos:** Permite probar la navegación directa o verificar el bloqueo por dependencias entre fases.
