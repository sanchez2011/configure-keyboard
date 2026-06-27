# Introduccion teclados

Los teclados divididos con ZMK son teclados ergonómicos partidos en dos mitades independientes que se comunican de forma inalámbrica. Permiten personalizar completamente el layout de teclas, layers, combos y behaviors mediante un archivo de configuración `.keymap`.

---

## Índice

- [Introduccion teclados](#introduccion-teclados)
- [Configuracion propia](#configuracion-propia)
  - [Paso 1](#paso-1)
  - [Paso 2](#paso-2)
  - [Paso 3](#paso-3)
  - [Paso 4](#paso-4)
  - [Paso 5](#paso-5)
  - [Paso 6](#paso-6)
  - [Paso 7](#paso-7)
  - [Paso 8](#paso-8)
  - [Paso 9](#paso-9)
  - [Paso 10](#paso-10)
  - [Paso 11](#paso-11)
- [Configuraciones disponibles](#configuraciones-disponibles)
  - [Opcion Flecha](#opcion-flecha)
  - [Opcion Simple](#opcion-simple)

---

## Configuracion propia

### Paso 1

Ir al siguiente enlace:

👉 https://github.com/sanchez2011/zmk-for-keyboards

---

### Paso 2

Generar un fork del repositorio

![Fork del repositorio](images/paso2_fork.png)

---

### Paso 3

Dirigirte al siguiente enlace que te permitirá modificar el teclado:

👉 https://nickcoutsos.github.io/keymap-editor/

Añadimos el repositorio e instalamos en nuestro fork de repositorio.

---

### Paso 4

Luego de finalizar tu configuración propia debemos clickear en **"Save"**

![Guardar configuracion](images/paso4_save.png)

---

### Paso 5

Luego asignarle un commit a nuestra configuración

![Commit](images/paso5_commit.png)

---

### Paso 6

Al clickear en el botón azul nos permitirá dirigirnos a la versión del teclado realizada para permitir descargarla

![Boton azul action](images/paso6_action.png)

---

### Paso 7

Descargar para poder instalar la nueva configuración del teclado

![Descargar firmware](images/paso7_download.png)

---

### Paso 8

Para permitir instalar es necesario resetear apretando consecutivamente dos veces el botón blanco incorporado en el teclado, primero se realiza para el lado izquierdo

![Reset del teclado](images/paso8_reset.png)

---

### Paso 9

Dentro del archivo descargado hay tres archivos `.uf2` que corresponden a cada uno de los lados (`corne_left` para el lado izquierdo y `corne_right` para el lado derecho), los cuales se le asignan al lado de cada teclado.

![Archivos uf2](images/paso9_archivos.png)

---

### Paso 10

Arrastrar un solo archivo hasta **"NICENANO"**

![NICENANO](images/paso10_nicenano.png)

---

### Paso 11

Repetir desde el **Paso 8** para el lado derecho

---

## Configuraciones disponibles

Dejo dos tipos de configuraciones para teclados para poder descargar:

---

### Opcion Flecha

Layout con teclas de dirección (↑ ↓ ← →) accesibles directamente en la capa base.

![Opcion Flecha - INITIAL](images/flecha_initial.png)

![Opcion Flecha - lower_layer](images/flecha_lower.png)

![Opcion Flecha - raise_layer](images/flecha_raise.png)

![Opcion Flecha - layer_3](images/flecha_layer3.png)

![Opcion Flecha - RGB](images/flecha_rgb.png)

![Opcion Flecha - layer_5](images/flecha_layer5.png)

---

### Opcion Simple

Layout más limpio sin flechas en la capa base, ideal para tipeo y programación.

![Opcion Simple - INITIAL](images/simple_initial.png)

![Opcion Simple - lower_layer](images/simple_lower.png)

![Opcion Simple - raise_layer](images/simple_raise.png)

![Opcion Simple - layer_3](images/simple_layer3.png)

![Opcion Simple - RGB](images/simple_rgb.png)

![Opcion Simple - layer_5](images/simple_layer5.png)
