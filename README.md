==================================
Archivos (súbelos TODOS juntos, en la misma carpeta):
  index.html, data.json, manifest.webmanifest, sw.js, icon-192.png, icon-512.png

SUBIR A NETLIFY (gratis)
1. Entra en app.netlify.com y crea cuenta.
2. "Add new site" > "Deploy manually" y arrastra la carpeta entera.
3. Te da una dirección tipo https://nombre.netlify.app (puedes cambiar el nombre).
4. Para usar facilrentacar.es: Domain settings > Add a domain y sigue los pasos
   (hay que comprar el dominio y apuntar sus DNS a Netlify).

INSTALAR EN EL MÓVIL
Abre la dirección en Chrome (Android) o Safari (iPhone) > menú > "Añadir a pantalla
de inicio" / "Instalar aplicación".

CAMBIAR PRECIOS, COCHES, FOTOS
1. Abre la web, toca la llave 🔧, pon el PIN y haz los cambios. "Guardar cambios".
2. Pestaña "Copia y datos" > "Copiar datos" (Exportar).
3. En tu ordenador abre data.json con el Bloc de notas, borra todo, pega el texto
   y guarda.
4. En Netlify: Deploys > arrastra de nuevo la carpeta (con el data.json nuevo).
5. Los clientes ven el cambio al abrir la app (si no, cerrar y abrir otra vez).

OJO
- Tus cambios se ven al momento en tu dispositivo; los clientes no los ven hasta el paso 4.
- No pierdas el data.json: es tu copia de seguridad del catálogo.
- El PIN viaja cifrado dentro de data.json: elige uno que no sea 1234.
