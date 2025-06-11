.# Proyecto CGI con Python, Docker y Patrón MVC

Este proyecto muestra cómo construir una pequeña aplicación web usando Python y CGI, ejecutada en un contenedor Docker. Se implementa el patrón **MVC (Modelo-Vista-Controlador)**.

### ¿Qué hace la aplicación?

- Muestra una página web con un formulario que solicita el nombre del usuario.
- Al enviar el formulario:
  - Flask recibe la solicitud.
  - El controlador toma el valor del campo.
  - Llama a una función del modelo para generar un saludo personalizado.
  - Devuelve una página HTML como respuesta.
- La aplicación sigue el patrón MVC:
  - **Modelo:** genera el saludo.
  - **Vista:** se define como plantilla HTML.
  - **Controlador:** rutas de Flask.
---

##  Estructura del Proyecto

![image](https://github.com/user-attachments/assets/733e425d-22d5-4401-bc42-68f29e14af8c)


---

## Explicación detallada del código


![image](https://github.com/user-attachments/assets/70533bd1-f86f-41f5-85cf-a3eadde7611a)


![image](https://github.com/user-attachments/assets/9f05b712-79ac-43b6-992b-2895e064c92f)

### Dockerfile

Este archivo configura una imagen de Docker con Apache y Python instalados, copia los archivos necesarios y otorga permisos de ejecución.

```dockerfile
FROM python:3.10

WORKDIR /app

# Copiar todos los archivos de src/ al contenedor
COPY src/ /app/

# Instalar Flask
RUN pip install flask

EXPOSE 5000

CMD ["python", "app.py"]


