# Actividad-3.2-Seguridad-en-Nginx---Autenticaci-n-Control-de-Acceso-y-HTTPS

## Proceso de Instalación: instrucciones detalladas para instalar y configurar el entorno, incluyendo:

- Definición de red en VirtualBox y Ubuntu
  ![ip_a](./img/ip%20a.png)

- Comprobación o instalación de dependencias (Nginx, htpasswd, mkcert)
  ![](./img/Comprobación_(Nginx,%20htpasswd,%20mkcert).png)

- Creación de directorios y permisos
  ![](./img/permisos%20directorios.png)
  
- Generación de archivos de contraseñas
  ![](./img/generarcontraseña.png)
  
- Generación de certificados SSL
  ![](./img/cert.png)
  
- Configuración de Nginx (copiar archivos, definir zonas de rate limiting)
  ![](./img/rate_limiting.png)
  
- Habilitación de sitios y recarga de Nginx
  ![](./img/Habilitación%20de%20sitios%20y%20recarga%20de%20Nginx.png)
  
- Configuración del archivo hosts
  ![](./img/hosts.png)
  

## Pruebas manuales: capturas de pantalla y comandos curl para probar cada sitio y demostrar que cumplen los requisitos. Incluir capturas que demuestren:

1. Portal público: Navegador mostrando página de inicio
   
2. Portal admin: Diálogo de autenticación
   
3. Portal admin: Página admin con candado HTTPS verde
   
4. Dev: Navegador accediendo sin credenciales (desde IP permitida)
   
5. API: Respuesta JSON en navegador/Postman

6. Rate limiting: Terminal mostrando respuestas 429
   
7. Admin: Página accesible solo desde localhost
   
8. Logs de Nginx: Accesos registrados mostrando IP real (192.168.56.1 desde Windows)
   
9.  Configuración Nginx: Archivo .conf de uno de los sitios
    ![](./img/conf_sitio.png)
10. Configuración de red: Captura de VirtualBox mostrando los dos adaptadores (NAT + Host-Only)
    ![adaptador1](./img/adaptador1.png)
    ![adaptador2](./img/adaptador2.png)

## Validación
1. Portal (portal.seguro.local):
   ![](./img/portal.seguro.local-Validación.png)
2. Dev (dev.seguro.local:8080):
   ![](./img/dev.seguro.local-Validación.png)
3. API (api.seguro.local):
   ![](./img/api.seguro.local-Validación.png)
4. Admin (admin.seguro.local):
   ![](./img/%20admin.seguro.local-Validación.png)

## Pruebas automáticas: ejecución del script test.sh y captura de pantalla de la salida completa.

## Problemas encontrados y soluciones: documenta cualquier dificultad que hayas tenido y cómo la resolviste.
Problema: Sintaxis de los archivos de configuracion. Solucion: Mirar las lineas que marcan que estan mal y corregirlas.