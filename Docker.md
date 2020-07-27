## Introducción a Docker
Docker trabaja con imágenes y contenedores. Una imagen es un paquete que incluye "todo lo que necesita" una determinada tecnología para funcionar.

Las imágenes se inicializan en una o varias instancias que se denominan contenedores. De esta forma solo tienes que crear el contenedor y a funcionar. Por supuesto, podemos incluso tener varios contenedores de una misma imagen ejecutándose simultáneamente.

Muchos desarrolladores ofrecen sus aplicaciones como un contenedor. Algunas de ellas están en https://hub.docker.com/, el repositorio de Docker. En otras ocasiones los desarrolladores alojan sus docker en su propia página web, o en github, entre otros.




Uso de docker:

* Listar las imagenes docker del sistema: 
```bash
sudo docker images [--help]
```
* extraer una imagenes: 
```bash
sudo docker pull <nombre_de_imagen>
```
* Borrar una imagenes: 
```bash
sudo docker rmi nombreImagen
```
* ejecutar una imagenes :
al ejecutar una imagen se crea un contenedor a partir de ella 
```bash
docker run <nombre_de_imagen>
```
pero el contenedor se crea y no se inicia, para ejecutrarlo e iniciarlo hay que entrar:
```bash
docker run --<nombre_que_queremos_darle_al_contendor_en_memoriaontainer> -<nombre_real_del_contenedor>
```
iniciar el contenedor:
```bash
sudo docker start <MyContainer>
```
* ejecutar una imagen en un contendor:
```bash
docker run -d --name nombreContenedor -p puertoHost:puertoGuest nombreImagen
```
para parar el contenedor:
```bash
sudo docker stop MyContainer
```
para eliminar el contenedor:
```bash
sudo docker kill MyContainer
```
estadisticas del contendor:
```bash
docker stats
```
Lista de contenedores :
```bash
sudo docker ps -a (corriendo o No)
sudo docker ps (en ejecución)
```



