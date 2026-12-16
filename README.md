# MiAn Baby & Kids – sitio de la tienda

Contenido de la carpeta
- index.html → la página (no hace falta tocarla para cargar productos)
- fotos/ → fotos de las prendas (con fondo blanco, frente y dorso)
- marcas/ → logos de marca (carters.png, hm.png, levis.png, zara.png, oshkosh.png)
- img/ → logo e ilustraciones
- CNAME → dominio mianbabykids.com.ar

## 1. Planilla de Google Sheets (el catálogo)
1. Subir plantilla_catalogo.xlsx a Google Drive y abrirla con Hojas de cálculo de Google.
2. Archivo > Compartir > Publicar en la Web > elegir la hoja "Catalogo" y el formato "Valores separados por comas (.csv)" > Publicar. Copiar el link.
3. En index.html buscar SHEET_CSV="" y pegar el link entre las comillas. Guardar (commit).
4. Desde ahí, para agregar, quitar o cambiar precio/stock se edita solo la planilla. Los cambios tardan unos minutos en verse.

## 2. Publicar en GitHub Pages
1. Crear un repositorio nuevo (público) y subir todo el contenido de esta carpeta.
2. Settings > Pages > Source: rama main, carpeta / (root).
3. En "Custom domain" escribir mianbabykids.com.ar, guardar y activar "Enforce HTTPS" cuando esté disponible.

## 3. Dominio (nic.ar + Cloudflare)
1. Registrar mianbabykids.com.ar en nic.ar.
2. Crear cuenta gratuita en Cloudflare, agregar el dominio y anotar los 2 servidores de nombres que indica.
3. En nic.ar, en Delegaciones del dominio, cargar esos servidores de nombres.
4. En Cloudflare, crear 4 registros A (nombre @) a: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, y un CNAME "www" a <usuario>.github.io. Dejarlos en "Solo DNS" (nube gris).
5. Esperar hasta 24 horas.

## Agregar una prenda
1. Subir las fotos (frente y dorso) a la carpeta fotos/ del repositorio.
2. Agregar una fila en la planilla con el nombre exacto de las fotos.
3. Si es una marca nueva, subir su logo a marcas/ con el nombre en minúsculas y sin símbolos (ej. nike.png).

## Quitar una prenda o marcarla agotada
- Cambiar "activo" a NO (se oculta) o poner stock 0 (aparece como agotada).

## Datos de la tienda en index.html (si cambian)
WhatsApp (CFG.whatsapp), alias de transferencia, link de Mercado Pago (CFG.mercadopago) y link de ubicación (CFG.mapa).

## Envíos por zona (mapa de entrega)
- Las zonas salen de tu mapa de Google (CABA, Provincia Zona 1, Provincia Zona 2) y están dentro de index.html, en la constante ZONAS.
- El cliente escribe calle, número y localidad y toca "Calcular envío". La página ubica la dirección (servicio oficial Georef del Estado y, si no la encuentra, OpenStreetMap), la compara con el mapa y suma 1 envío al total.
- Precios: en ZONAS, campo "costo" de cada zona (CABA 3000, Zona 1 6000, Zona 2 9000).
- Hora de corte: ENVIO.horaCorte = 20. Antes de las 20 hs se entrega al día siguiente; después, el día posterior (hora de Argentina).
- Fuera del mapa: se avisa que va por Correo Argentino y el costo se confirma por WhatsApp (no suma envío al total).
- Si no se puede ubicar la dirección: el pedido se puede enviar igual y el envío queda "a confirmar".
- Para probar sin buscar direcciones, en el campo de dirección se puede escribir "latitud,longitud" (ej. -34.6037,-58.3816).
- Si cambian el mapa, exportarlo de Google My Maps como KML/KMZ y pasármelo para actualizar ZONAS.
