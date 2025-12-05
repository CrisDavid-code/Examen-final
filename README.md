# Aplicación Móvil Híbrida – Login + Autenticación (Ionic + Angular Standalone)
  
La aplicación implementa un flujo completo de autenticación, navegación protegida mediante guardianes de ruta y formularios reactivos utilizando Ionic + Angular con Standalone Components.

## Tecnologías Utilizadas
- Ionic 7+
- Angular 16+ Standalone Components
- Reactive Forms
- AuthGuard (CanActivate)
- LocalStorage para manejo de sesión
- HttpClient (solo 1 llamada HTTP en todo el proyecto)

## Características Principales
### 1. Pantalla de Login (Reactivo + HTTP)
- Formulario construido con Reactive Forms
- Validaciones de correo y contraseña
- Manejo de errores
- ÚNICA llamada HTTP del proyecto (POST /auth/login)
- Guarda token en localStorage

### 2. Autenticación y Manejo de Sesión
- Servicio AuthService administra login, token y logout.

### 3. Guardián de Rutas (AuthGuard)
- Protege la ruta /home
- Solo permite acceso si existe token
- Redirige a /login si no está autenticado

### 4. Ruteo + Navegación
Rutas:
- /login
- /home (protegida)
- /home/profile (ruta hija)

### 5. Sección Interna Protegida
Incluye:
- HomePage
- ProfilePage con formulario reactivo

### 6. Organización del Proyecto
src/app/
  guards/
  pages/
    login/
    home/
    profile/
  services/
  app.routes.ts

### 7. Instalación y Ejecución
npm install  
ionic serve

### 8. Backend Requerido
POST /auth/login  
Debe devolver:
{
  "token": "123456789"
}

### 9. Cumplimiento de Rúbrica
✔ Standalone Components  
✔ Login Reactivo + HTTP  
✔ Navegación + Rutas Hijas  
✔ AuthGuard  
✔ Perfil con Reactive Forms  
✔ Servicio de Autenticación  
✔ Componentes Ionic  
✔ Sin errores  

## Autor
Cristian David Aguilar 
Carné: 202301199
