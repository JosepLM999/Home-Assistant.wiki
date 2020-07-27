Uso de docker:

* Listar las imagenes docker del sistema: 
```bash
sudo docker images [--help]
```
* extraer una imagenes: 
```bash
sudo docker pull <nombre_de_imagen>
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


