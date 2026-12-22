# Red de campus UPSL 🌐

**Diseño y simulación de la red de una universidad de 3 pabellones, 10 pisos y 1309 usuarios:** del cable en la pared a los permisos de cada carpeta, con una falla provocada y resuelta en el camino.

La Universidad Privada Señor de Luren es **ficticia**. La red se simuló en Cisco Packet Tracer, y sus servicios se montaron en Windows Server con máquinas virtuales.

![Vista lógica de la red en Packet Tracer, con los equipos por pabellón y piso y un color por perfil](imagenes/topologia-packet-tracer.webp)

| 10 VLAN | 24 puntos de acceso | 301 tomas de red | 29 pruebas |
|---|---|---|---|
| una por perfil o servicio | con un SSID por perfil | con 20 % de reserva | todas con el resultado esperado |

## 🎯 El problema

La red de partida es una sola para todos: el celular de un estudiante puede llegar a las PC de Tesorería, el Wi-Fi sale de routers domésticos y las direcciones IP se configuran a mano.

La nueva red separa a cada perfil, reparte las direcciones de forma automática y decide quién puede leer, modificar o imprimir.

## 👀 Qué vas a encontrar

El proyecto tiene tres partes: **dónde va cada cable**, **cómo viaja la información** y **quién puede usar cada recurso**.

1. [📐 Planos para AutoCAD](#-1-planos-para-autocad)
2. [🌐 Red en Cisco Packet Tracer](#-2-red-en-cisco-packet-tracer)
3. [🖥️ Servicios en Windows Server](#%EF%B8%8F-3-servicios-en-windows-server)

---

### 📐 1. Planos para AutoCAD

Nueve láminas del cableado estructurado, según las normas ANSI/TIA-568, 569, 606 y 607. Están en [PDF](planos/planos.pdf) para verlas y en [DXF](planos/planos.dxf) para abrirlas en AutoCAD.

#### 1.1 Plano general del campus

Los tres pabellones, el patio central y el recorrido de la fibra óptica, con la longitud de cada tramo y sus cajas de paso.

![Plano general del campus con los tres pabellones y el recorrido de la fibra](imagenes/plano-campus.webp)

#### 1.2 Plantas por piso

La ubicación de tomas de red, puntos de acceso, bandejas y gabinetes en aulas, laboratorios, biblioteca y oficinas.

![Plano del piso 1 del pabellón B, con los laboratorios 1 y 2](imagenes/plano-laboratorios.webp)

#### 1.3 Cuarto de equipos y detalles

La distribución del cuarto de equipos, los racks y la forma de instalar cada toma.

![Lámina de detalles: cuarto de equipos, racks y salida de telecomunicaciones](imagenes/plano-cuarto-equipos.webp)

#### 1.4 Cableado vertical y metrados

Cómo se conectan los pisos y los pabellones, con la lista de materiales y el etiquetado.

![Diagrama vertical del cableado estructurado y cuadros de metrados](imagenes/plano-cableado-vertical.webp)

---

### 🌐 2. Red en Cisco Packet Tracer

La red completa simulada: 13 switches, routers, 24 puntos de acceso y una salida a Internet también simulada. Es la imagen que abre esta página.

#### 2.1 Una red por perfil

Diez VLAN separan a estudiantes, docentes, administrativos, soporte, servidores, impresoras, Wi-Fi y gestión. Un switch multicapa enruta entre ellas, OSPF entrega la salida a Internet y NAT traduce las direcciones.

![Diagrama lógico: proveedor, router de borde, núcleo, distribución y acceso](imagenes/diagrama-logico.webp)

<details>
<summary><b>Ver el plan de direccionamiento (VLSM sobre 10.10.0.0/20)</b></summary>

| VLAN | Nombre | Red | Puerta de enlace |
|---|---|---|---|
| 10 | ESTUDIANTES | 10.10.4.0/24 | 10.10.4.1 |
| 20 | DOCENTES | 10.10.6.128/26 | 10.10.6.129 |
| 30 | ADMINISTRATIVOS | 10.10.6.192/26 | 10.10.6.193 |
| 40 | SOPORTE-TI | 10.10.7.64/29 | 10.10.7.65 |
| 50 | SERVIDORES | 10.10.7.72/29 | 10.10.7.73 |
| 60 | IMPRESORAS | 10.10.7.80/29 | 10.10.7.81 |
| 70 | WIFI-ESTUDIANTES | 10.10.0.0/22 | 10.10.0.1 |
| 80 | WIFI-PERSONAL | 10.10.5.0/24 | 10.10.5.1 |
| 90 | WIFI-INVITADOS | 10.10.6.0/25 | 10.10.6.1 |
| 99 | GESTION | 10.10.7.0/26 | 10.10.7.1 |

La VLAN 999 queda como nativa en los troncales, sin equipos.

</details>

#### 2.2 Un anillo de fibra que resiste un corte

Si se rompe un enlace entre pabellones, queda otro camino. Rapid PVST+ bloquea el enlace de respaldo para que no se forme un bucle.

![Diagrama físico: pabellones, cuartos de telecomunicaciones y fibra](imagenes/diagrama-fisico.webp)

#### 2.3 Wi-Fi para invitados, sin acceso a la red interna 📶

Una ACL en el núcleo bloquea a los visitantes. La prueba lo muestra: el invitado llega a Internet y no al servidor.

![Pruebas de Wi-Fi: señal, ping de un estudiante y bloqueo de un invitado](imagenes/wifi-invitados.webp)

#### 2.4 Un paquete, salto a salto

Qué cambia y qué se mantiene cuando un paquete cruza la red: las MAC en cada enlace, la IP de origen con NAT y el TTL en cada router.

![Comparación de MAC, IP y TTL antes y después del router](imagenes/recorrido-paquete.webp)

---

### 🖥️ 3. Servicios en Windows Server

Un servidor con Windows Server 2022 y un cliente con Windows 11, en máquinas virtuales de VirtualBox. Los usuarios que aparecen son de prueba.

#### 3.1 Dominio y cuentas

Active Directory con el dominio `upsl.local`: cada persona entra con su cuenta y recibe los permisos de su grupo.

![Unión de la PC al dominio e inicio de sesión de un usuario de prueba](imagenes/dominio.webp)

#### 3.2 Carpetas compartidas y cuotas

Permisos por grupo y un límite de espacio: 500 MB para estudiantes y 2 GB para docentes y administrativos.

![Permisos por carpeta y pruebas de acceso rechazado y de cuota](imagenes/carpetas-cuotas.webp)

#### 3.3 Impresión compartida

Dos colas de impresión con permisos distintos. Solo soporte puede cancelar los trabajos de otros.

![Permisos de las dos colas de impresión y sus pruebas](imagenes/impresion.webp)

#### 3.4 Contraseñas y directivas de grupo 🔐

La cuenta se bloquea tras tres intentos fallidos. En las sesiones de estudiantes, una directiva bloquea el Panel de control y conecta sus carpetas.

![Directiva de cuentas, bloqueo por intentos y GPO de laboratorio](imagenes/directivas.webp)

#### 3.5 Permisos probados en los dos sentidos

No solo se probó lo que cada perfil puede hacer, también lo que **no**.

![Lista de accesos permitidos y rechazados por usuario de prueba](imagenes/accesos.webp)

#### 3.6 Una falla y cómo se encontró 🔎

El cliente se quedó sin IP. Se revisó por capas, desde el cliente hasta el servidor, y la causa era un ámbito DHCP desactivado.

![Diagnóstico del DHCP en cuatro pasos y su corrección](imagenes/diagnostico-dhcp.webp)

---

## 📁 Archivos

| Archivo | Contenido |
|---|---|
| [Informe final](docs/informe-final.pdf) | 92 páginas con el diseño, la configuración, las pruebas y el diagnóstico |
| [Presentación](docs/presentacion.pdf) | El proyecto en 30 diapositivas |
| [Planos en PDF](planos/planos.pdf) · [en DXF](planos/planos.dxf) | Las nueve láminas, para ver o editar en CAD |

## 🧪 Alcance

Es una simulación académica: no se instalaron equipos ni cables reales. En Packet Tracer, dos o tres equipos representan cada ambiente, y las subredes se calcularon para los 219 PC del diseño. En las máquinas virtuales, el servidor y el cliente comparten una sola red.

**Herramientas:** Cisco Packet Tracer 9.0.1 · VirtualBox 7.2 · Windows Server 2022 · Windows 11 Enterprise

## 💛 Créditos

Proyecto final del curso Redes y Comunicación de Datos, Facultad de Ingeniería de Sistemas, Universidad Nacional San Luis Gonzaga (Ica, Perú), 2026.

**Trabajo grupal:** [Fabiana Pineda Kú](https://github.com/imnotfab15), Mateo Carrasco Zapata y Yadhira Pecho Sotomayor.
