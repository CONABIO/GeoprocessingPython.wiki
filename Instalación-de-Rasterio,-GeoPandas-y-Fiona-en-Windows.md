Antes de empezar supondremos que se instaló
(Anaconda)[https://www.continuum.io/anaconda-overview].

## Crear un entorno

Primero se creará un entorno de anacoda que es donde instalaremos los
paquetes necesarios. Esto lo haremos desde la consola de Anaconda
(Anaconda Prompt)

```
conda create -n gp
```

Esto hace que tengamos un nuevo entorno de programación llamado `gp` para
activarlo basta que hagamos

```
activate gp
```

desde la consola de Anaconda.

## Descargar paquetes precompilados

Tenemos que descargar los siguientes paquetes desde la página
http://www.lfd.uci.edu/~gohlke/pythonlibs/

* Rtree
* basemap
* GDAL
* Shapely
* Fiona
* pyproj

debemos elegir los que sean correctos para nuestra arquitectura, 32 vs 64 bits.

## Instalación de nuestros paquetes

Primero instalaremos unos paquetes base

```
conda install anaconda-client pywin32 psutil numexpr cython pytables \
  sqlalchemy statsmodels bottleneck xlrd xlwt pillow matplotlib panda \
  scikit-learn jupyter requests networkx
```

y ahora instalamos los paquetes que descargamos

```
 pip install Rtree-whatever.whl basemap-whatever.whl GDAL-whatever.whl \
  Shapely-whatever.whl Fiona-whatever.whl pyproj-whatever.whl geopy descartes \
  geopandas osmnx
```  
