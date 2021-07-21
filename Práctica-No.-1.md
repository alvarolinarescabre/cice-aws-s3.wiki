# Práctica No. 1

- Creé un bucket con un nombre único
- Creé una carpeta y agregué un fichero de cualquier imagen
- Ahora hágalo accesible por 5 minutos solamente por medio de presign S3

Referencias:

`aws s3 presign s3://mybucket/myobject --expires-in 300 --region my-region`

Colocar la versión de firma en caso de presentar problemas con el encriptado del URL, se hace con el siguiente comando:

`aws configure set default.s3.signature_version s3v4`