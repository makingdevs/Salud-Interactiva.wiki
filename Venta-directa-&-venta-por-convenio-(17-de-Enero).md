Sistema: Administrador de ventas   

**Venta directa**

Roles:    
Integral (capturar, registrar)    
Administrador   
Supervisor

Entrar a Ventas y después a Cajas.   
Captura en Linea 
Agente (debería limitar):     
- VRIM  
- INBURSA
- - - - - - - - - - - - - - - - - - - - - - -   
No. del operador: arroja lo siguiente:    
-Estatus.   
-Inicio de vigencia    
-Fin de vigencia    
-Tipo de asesor    
-Documentos Faltantes:
si/no
- - - - - - - - - - - - - - - - - - - - - - -
**Se debería ingresar el número del programa de venta para que el cajero pueda registrar tal número(folio y programa de venta)**.    
mostrará los precios
la fecha de vigencia.   

**Ventas**

**Solicitud**   
Información general   
Folio de solicitud   
Fecha de venta
Tipo de póliza
Fecha de vigencia   
Fecha de registro   
Tipo de persona  
Tipo de prioridad   
Fecha de compromiso   
Observaciones


**Requerimientos para módulo Solicitud**.   
Se necesita un pivote por cliente que una todas las membresías.    
Propuesta:
Renovación con un query 

**Requerimientos para módulo Embarque**.   
Sólo el vendedor de caja pues enviar a cualquier sucursal

**Requerimientos para módulo validar**.   
Validar por cada módulo anterior y no tener este módulo

**Estatus**.   
El estatus de las solicitudes sólo los ve el supervisor.    

**Solicitudes a validar**
Ya no es necesario validar (con un check) que el registro de una venta este bien o este mal, una vez validado la solicitud se manda a Salud y no esperar el cierre del día.    
Las membresías se generan hasta el final del día, debería ser una vez que se pague.
El supervisor es quien debe y continuará eliminando las solicitudes equivocadas que el cajero tuviera.

**No hay renovación de ventas(no)**.  
Cancelación automática (sí)

**Catálogos de productos**.  
Precio bono no se utiliza
Un producto tiene un tabulador de precios

Ideal
Dentro de la app se configure el listado de productos

**Venta por programa de venta/convenio**.   
Calcular RFC   
Calcular CURP

https://www.evernote.com/Home.action#n=0a96c58e-2f3d-4e41-97d0-b8a5f18636e0&s=s82&ses=4&sh=2&sds=2&