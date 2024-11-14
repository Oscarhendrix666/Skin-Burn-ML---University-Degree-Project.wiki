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