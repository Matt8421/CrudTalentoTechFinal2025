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

Este repositorio contiene la **interfaz de usuario (frontend)** de una aplicación de gestión de inventario/artículos. Su principal función es interactuar con una **API RESTful** (que debe estar corriendo en `http://localhost:8080/api/articulos`) para manipular los datos de los artículos mediante una experiencia de usuario sencilla e intuitiva.

El proyecto fue desarrollado como parte de la formación de **Talentotech Java**.

### Características Clave

* **Listado (Read):** Muestra todos los artículos existentes en una tabla dinámica.
* **Creación (Create):** Formulario para añadir nuevos artículos (Nombre y Precio).
* **Edición (Update):** Carga los datos de un artículo seleccionado en el formulario para su modificación.
* **Eliminación (Delete):** Borra permanentemente un artículo de la base de datos previa confirmación.
* **UX:** Interfaz de usuario responsiva y moderna gracias a **Bootstrap 5**.

---

## ⚙️ Tecnologías Utilizadas

Este proyecto utiliza solo tecnologías de cliente (navegador):

* **HTML5:** Estructura semántica del contenido.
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
    git clone [URL_DE_TU_REPOSITORIO]
    cd [nombre-del-repositorio]
    ```

2.  **Iniciar el Backend:**
    * Asegúrate de que tu aplicación de Spring Boot (o el backend) esté corriendo en el puerto `8080`.

3.  **Abrir la Interfaz:**
    * Simplemente haz doble clic en el archivo **`index.html`** dentro de tu navegador web.

    *(El archivo `index.html` cargará automáticamente el CSS y el `app.js`, y al ejecutarse, intentará listar los artículos del backend.)*

---

## 📂 Estructura del Proyecto

La estructura de archivos es mínima y limpia: