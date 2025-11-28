# 🛒 Gestión de Artículos - Frontend CRUD para cursada TalentoTech 

| | Detalles del Proyecto |
| :--- | :--- |
| **Autor** | Matías Lucero |
| **Propósito** | Interfaz web para operaciones CRUD (Crear, Leer, Actualizar, Eliminar) de artículos. |
| **Tecnología Principal** | JavaScript, HTML5, CSS3. |
| **Estilización** | Bootstrap 5. |
| **Backend Requerido** | API RESTful de Spring Boot (Ver **Requisitos Previos**). |

---

## 🎯 Descripción General

Este proyecto corresponde al frontend de una aplicación de gestión de inventario.
La interfaz se comunica con una API RESTful usando fetch() y permite administrar artículos de forma simple y rápida.

Incluye:

✔ Tabla dinámica con todos los artículos

✔ Formulario para crear nuevos

✔ Opción de editar cualquiera

✔ Eliminación con confirmación

✔ UI moderna gracias a Bootstrap 5

---

## ⚙️ Tecnologías Utilizadas

Este proyecto utiliza solo tecnologías de cliente (navegador):

* **HTML5:** Estructura semántica.
* **CSS3:** Estilos base.
* **Bootstrap 5.0.2:** Framework para componentes de UI y diseño responsivo.
* **JavaScript (ES6+):** Lógica del CRUD, manejo del DOM y comunicación asíncrona (usando `fetch()`) con el backend.

---

## 🚀 Requisitos Previos

Dado que este es solo el frontend, es **imprescindible** que el servicio de backend esté operativo.

1.  **Backend Operativo:** Debes tener un servidor **Spring Boot** (u otra tecnología) corriendo y exponiendo una API REST compatible en la URL base:
    * `http://localhost:8080/api/articulos`
2.  **Endpoints Esperados:**
    * `GET /api/articulos`
    * `GET /api/articulos/{id}`
    * `POST /api/articulos`
    * `PUT /api/articulos/{id}`
    * `DELETE /api/articulos/{id}`

---

## 💻 Puesta en Marcha (Instrucciones de Ejecución)

Ejecutar esta aplicación frontend es extremadamente sencillo, ya que no requiere un servidor web adicional (como Node.js o Python).

1.  **Clonar el Repositorio** (Si aplica):
    ```bash
    git clone [https://github.com/Matt8421/FrontTalentoTechFinal2025]
    cd [FrontTalentoTechFinal2025]
    ```

2.  **Iniciar el Backend:**
    * Asegúrate de que tu aplicación de Spring Boot (o el backend) esté corriendo en el puerto `8080`.

3.  **Abrir la Interfaz:**
    * Simplemente haz doble clic en el archivo **`index.html`** dentro de tu navegador web.

    *(El archivo `index.html` cargará automáticamente el CSS y el `app.js`, y al ejecutarse, intentará listar los artículos del backend.)*

---

## 📂 Estructura del Proyecto

La estructura de archivos es mínima y limpia:

FrontTalentoTechFinal2025/
│
├── index.html        # Página principal
├── css/
│   └── estilos.css   # Estilos personalizados
├── js/
│   └── app.js        # Lógica del CRUD
└── README.md         # Documentación del proyecto