# Práctica No. 5

## Práctica de CORS

1) Creé un Bucket S3 con su nombre y fecha de nacimiento (Ejemplo: chamo-1971)

2) Creé otro Bucket S3  igual al anterior pero con el sufijo "-cors" (Ejemplo: chamo-1971-cors)

3) Creé un su equipo local una página index.html con el siguiente contenido:

```html
<html>
  <head>
    <title>My COOL S3 Website</title>
  </head>
  <body>
    <h1>My COOL S3 Website</h1>
    <img src="<url-someimage-in-another-public-cors-s3-bucket>">
    <div id="cors">
      <script>
        var cors = document.getElementById("cors")

        fetch("<url-somehtmlfile-in-another-public-cors-s3-bucket>")
        .then((response) => {
            return response.text();
         })
         .then((html) => {
            cors.innerHTML = html
         })
      </script>
    </div>
  </body>
</html>
```

4) Creé un su equipo local una página error.html con el siguiente contenido:

```html
<html>
  <head>
    <title>My COOL S3 Website</title>
  </head>
  <body>
    <h1>Error 404.</h1>
    <h2>Page not found :'(</h2>
  </body>
</html>
```

5) Creé un su equipo local una página cors.html con el siguiente contenido:

```html
<html>
  <head>
    <title>My cat</title>
  </head>
  <body>
    <h1>This is from another domain</h1>
    <h2>Page is added using CORS :)</h2>
  </body>
</html>
```

6) Configuré en el primer bucket creado (El de su nombre y fecha de nacimiento SIN el sufijo "-cors") un Website Estático.

7) En el bucket con el sufijo "-cors" suba una imagen de su preferencia y suba el fichero cors.html

8) Haga el anterior bucket público y con acceso a ambos ficheros desde todo el mundo

9) Modifiqué el fichero index.html y agregué el URL de los ficheros de imagen y cors.html dónde se ha indicado en la plantilla

10) Suba  los ficheros index.html y error.html en el bucket con su nombre y fecha de nacimiento sin el sufijo "-cors"

11) Abra la URL del Website Estático y abrá la consola de Desarrollador del navegador web y revisé el error CORS

12) Ahora en el bucket que tiene el sufijo de "-cors" agregué la siguiente política CORS:

```json
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "GET"
        ],
        "AllowedOrigins": [
            "<url-from-bucket-name-with-birth-year-only>"
        ],
        "ExposeHeaders": [],
        "MaxAgeSeconds": 3000
    }
]
```
NOTA IMPORTANTE: Eliminar el último back slash de la URL de AlloweOrigins (SI: https://www.holachamo.com | NO: https://www.holachamo.com/)

13) Volver a hacer pruebas en la consola de Desarrollador del navegador web

14) Eliminar todo