# Práctica F4 - Despliegue multisite con Nginx, DNS y HTTPS

En esta practica he desplegado un servidor web Nginx en Docker para alojar dos sitios distintos (`www.nexa.test` e `intranet.nexa.test`) en el mismo contenedor, generando un certificado autofirmado para la intranet

---

## 1. Esquema de la arquitectura

Cliente (Navegador / curl)
  ├── http://www.nexa.test:8080 -> Puerto 8080:80 (Nginx) -> /srv/sites/www
  ├── http://intranet.nexa.test:8080 -> Puerto 8080:80 (Nginx) -> Redirección 301 a HTTPS
  └── https://intranet.nexa.test:8443 -> Puerto 8443:443 (Nginx SSL) -> /srv/sites/intranet