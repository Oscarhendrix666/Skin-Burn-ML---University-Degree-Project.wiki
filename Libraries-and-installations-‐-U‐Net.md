Inicialmente instalamos desde anaconda las siguientes librerías, pero primero debemos crear el entorno de trabajo mediante el siguiente comando:

`conda create --name labelme python=3.10`

Luego debemos de activar el entorno de trabajo para continuar con las instalaciones, para esto ejecutamos en la consola: 

`conda activate labelme`

A continuacion, instalamos PyQt y Labelme por separado:

`conda install -c conda-forge pyqt=5`

`conda install -c conda-forge labelme`

En caso de tener algún conflicto con la instalación podemos proceder con pip:

`pip install pyqt5`

`pip install labelme`

Necesitamos realizar este procedimiento para poder crear las mascaras de las fotografías, ya clasificadas, para poder entrenar el modelo U-Net y segmentar fotografías de quemaduras

Para abrir la aplicación labelme, solo debemos de dirigirnos a anaconda, y abrir una terminal y escribir labelme. Otra opción es ir al apartado de "Enviroments" y seleccionar labelme, con esto nos cambiamos a la zona de trabajo donde lo instalamos previamente.

![image](https://github.com/user-attachments/assets/a3d2eeaf-bedb-4026-860d-7f3afe17829d)

 Una vez realizado esto podremos ejecutar labelme desde la pestaña principal:

![image](https://github.com/user-attachments/assets/024acb5d-de1a-4ee6-a0c4-e891a76c3751)


Referencia: Wada, K. (2024). Labelme: Image Polygonal Annotation with Python (Versión más reciente) [Repositorio en GitHub]. GitHub. https://github.com/wkentaro/labelme