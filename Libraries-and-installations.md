# Inicialmente instalamos desde anaconda las siguientes librerías, pero primero debemos crear el entorno de trabajo mediante el siguiente comando:

### --> $conda create --name labelme python=3.10

![image](https://github.com/user-attachments/assets/0bf5e2bf-1a25-40c0-9d4f-73f5ca89e9d7)

## luego debemos de activar el entorno de trabajo para continuar con las instalaciones, para esto ejecutamos en la consola: 

### --> $conda activate labelme

## A continuacion, instalamos PyQt y Labelme por separado:

### --> $conda install -c conda-forge pyqt=5

![image](https://github.com/user-attachments/assets/806ec41c-c7f8-48a1-9dc5-45e6f3823028)

### --> $conda install -c conda-forge labelme

![image](https://github.com/user-attachments/assets/aacf21cf-955e-4b42-be19-375cb00fb0b0)

## En caso de tener algun conflicto con la instalacion podemos proceder con pip:

### --> pip install pyqt5
### --> pip install labelme
