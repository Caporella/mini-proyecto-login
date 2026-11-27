# Proyecto Login

Un sistema de login y registro hecho con HTML, CSS y JavaScript puro, sin frameworks ni backend. Lo armé como práctica de formularios, validaciones y manejo del navegador, y de paso quedó con una estética de videojuego retro que, la verdad, me gustó bastante.

## Qué hace

Funciona en tres pantallas. En `index.html` está el inicio de sesión: pones tu correo y tu contraseña y, si coinciden con alguien ya registrado, te lleva adentro. Si no tienes cuenta, el enlace de abajo te manda a `registro.html`, donde se crea el usuario con su nombre, correo y contraseña.

Ahí las validaciones salen mientras escribes. El nombre necesita mínimo 3 caracteres, el correo tiene que verse como un correo, y la contraseña pide 8 caracteres o más con mayúscula, minúscula, número y un símbolo. Tampoco deja registrar dos veces el mismo correo.

Ya con la sesión iniciada llegas a `inicio.html`, que te saluda por tu nombre y trae un formulario de registro de aprendices (datos personales, contacto, formación y contacto de emergencia). Todos los campos son obligatorios; si falta alguno, te avisa cuáles. Lo que guardas aparece justo debajo, en la lista de registros. Y para salir hay un botón de cerrar sesión.

## Cómo usarlo

No hay nada que instalar. Descarga o clona la carpeta y abre `index.html` en el navegador, y ya está. Si prefieres, también sirve con la extensión Live Server de VS Code.

Eso sí, primero tienes que registrarte, porque al principio no existe ningún usuario.

## Estructura

```
proyecto-login/
├── index.html      → inicio de sesión
├── registro.html   → crear cuenta
├── inicio.html     → página principal + registro de aprendices
├── css/
│   └── estilos.css
└── js/
    ├── login.js
    ├── registro.js
    └── inicio.js
```

## Cosas para tener en cuenta

Todo se guarda en el `localStorage` del navegador, así que los datos viven solo en tu equipo y se pierden si borras los datos del sitio. Además las contraseñas se almacenan tal cual, sin cifrar. Para aprender está bien, pero no sirve para un proyecto real: ahí haría falta un backend y guardar las contraseñas con hash.

La tipografía (Pixelify Sans y VT323) se carga desde Google Fonts, por lo que sin internet se ve con la fuente de respaldo y no tan retro.

## Tecnologías

HTML5, CSS3 y JavaScript vanilla.
