# NOTA-4--Entrega-de-proyecto-Final
Aqui se entrega el esquematico completo de PCIe PI7C9X3G808GP y el PCB de highspeed y potencia. Se subio cada una de las hojas de como quedo en el esquematico. Tambien el archivo del pcb que seria el "PCB2" que ahi se mostrara. Para mientras tambien esta presente la carpeta de todo el proyecto por si desea consultar alguna cuestion. 

El archivo en donde contiene todo lo del proyecto se encuentra en el archivo comprimido en ZIP llamado: Proyecto Final - Diego Cuellar

(.venv) PS C:\Users\diego\OneDrive\Documentos\Proyecto> Get-Content README.md
\# EvaluaciÃ³n de Honeytokens para la detecciÃ³n de enumeraciÃ³n automatizada de cÃ³digos promocionales
                                         


\## DescripciÃ³n del proyecto



Este proyecto implementa una aplicaciÃ³n web simulada para evaluar el uso de Honeytokens como mecanismo complementario para detectar intentos de enumeraciÃ³n automatizada de cÃ³digos promocionales.



La evaluaciÃ³n compara dos configuraciones:



\- \*\*Sistema A:\*\* utiliza mecanismos convencionales de detecciÃ³n basados en el comportamiento de las solicitudes.

\- \*\*Sistema B:\*\* utiliza los mismos mecanismos convencionales que el Sistema A e incorpora cÃ³digos seÃ±uelo (Honeytokens) para generar eventos de seguridad cuando son utilizados.



El proyecto se desarrollÃ³ con Python, Flask y SQLite.



\## Objetivo



Evaluar en quÃ© medida la incorporaciÃ³n de Honeytokens a un mecanismo convencional de detecciÃ³n basado en el comportamiento mejora la identificaciÃ³n de intentos de enumeraciÃ³n automatizada de cÃ³digos promocionales, considerando tambiÃ©n el impacto sobre los falsos positivos.



\## TecnologÃas utilizadas



\- Python

\- Flask

\- SQLite

\- HTML y CSS

\- Git y GitHub



\## Mecanismos de detecciÃ³n



La detecciÃ³n convencional utiliza dos condiciones dentro de una ventana temporal de 60 segundos:



\- MÃ¡s de 10 solicitudes por sesiÃ³n.

\- MÃ¡s de 8 cÃ³digos diferentes por sesiÃ³n.



Cuando se cumple alguna de estas condiciones, se genera una alerta convencional.



En el Sistema B, la utilizaciÃ³n de un cÃ³digo Honeytoken genera adicionalmente un evento de seguridad independiente.



\## Estructura del proyecto



\- `app.py`: aplicaciÃ³n web principal.

\- `database.py`: gestiÃ³n de la base de datos.

\- `experimentos.py`: ejecuciÃ³n de los escenarios experimentales.

\- `analisis.py`: procesamiento de resultados y cÃ¡lculo de mÃ©tricas.

\- `verificar.py`: verificaciÃ³n y exportaciÃ³n de los registros.

\- `templates/`: plantillas HTML.

\- `static/`: recursos y estilos de la interfaz.

\- `resultados\_experimentos.csv`: resultados exportados de las sesiones experimentales.



\## InstalaciÃ³n y ejecuciÃ³n



\### 1. Clonar el repositorio



```bash

git clone URL\_DEL\_REPOSITORIO

cd honeytoken-promotional-codes

```



Sustituir `URL\_DEL\_REPOSITORIO` por la direcciÃ³n HTTPS del repositorio de GitHub.



\### 2. Crear un entorno virtual



```bash

python -m venv .venv

```



\### 3. Activar el entorno virtual



En Windows PowerShell:



```powershell

.venv\\Scripts\\Activate.ps1

```



\### 4. Instalar dependencias



```bash

pip install -r requirements.txt

```



\### 5. Ejecutar la aplicaciÃ³n



```bash

python app.py

```



Abrir en el navegador:



`http://127.0.0.1:5000`



\## EjecuciÃ³n de los experimentos



Con la aplicaciÃ³n detenida, ejecutar:



```bash

python experimentos.py

```



Para calcular las mÃ©tricas:



```bash

python analisis.py

```



Para verificar y exportar los registros:



```bash

python verificar.py

```



\## Resultados experimentales



Se analizaron 80 sesiones experimentales: 40 correspondientes al Sistema A y 40 al Sistema B.



La evaluaciÃ³n de la detecciÃ³n convencional obtuvo los mismos resultados para ambos sistemas:



\- Recall: 50 %

\- Falsos positivos (FPR): 0 %

\- PrecisiÃ³n: 100 %

\- Exactitud: 75 %



Adicionalmente, se evaluÃ³ durante el procesamiento posterior una polÃtica combinada para el Sistema B, que considera tanto las alertas convencionales como los eventos Honeytoken:



\- Recall: 50 %

\- Falsos positivos (FPR): 25 %

\- PrecisiÃ³n: 66.67 %

\- Exactitud: 62.5 %



Estos resultados corresponden a los escenarios controlados definidos para este experimento y no representan una evaluaciÃ³n de producciÃ³n.



\## Alcance y limitaciones



El proyecto se limita a una aplicaciÃ³n web simulada y a escenarios controlados de enumeraciÃ³n automatizada de cÃ³digos promocionales.



Los resultados permiten observar el comportamiento de las dos configuraciones bajo las condiciones establecidas, pero no deben generalizarse a sistemas comerciales o entornos de producciÃ³n.



\## AutorÃa



Proyecto acadÃ©mico desarrollado como parte de la investigaciÃ³n en IngenierÃa ElectrÃ³nica y Telecomunicaciones.
