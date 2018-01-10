[Demo Captura VRIM](https://www.dropbox.com/s/hlu9wq35w11enby/demo-captura.mp4)   
   
### Dar de alta una oficina (desde VRIM)   
* Acceder a la sección de catálogos y al módulo de oficinas   
* En la pestaña de agregar, ingresar nombre de la oficina, clave VRIM, clave INBURSA, días de vigencia, fondo de caja, canal de venta, condición y comisión.   
   
### Dar de alta un producto (desde Intelisis)   
Desde esta parte se configura el tipo de tarjeta que el personal de logística recibe para poder imprimir los plásticos (tajetas)    
* Ingresar a cuentas y al módulo de artículos   
* En el catálogo de articulos ingresar:    
  * Clave   
  * Tipo**   
  * Rama (clásica, plus, etc)   
  * Estatus y Estatus precio   
  * Descripción   
  * Presentación (indica si la tarjeta lleva un logo personalizado de alguna compañía, etc)   
  * Unidad de venta   
  * Categoría   
  * Grupo
  * Familia   
  * Línea   
* Indicar precio de cliente y precio agente   
* Asignar un insumo indicando el artículo (tarjeta) y asignarlo como insumo principal indicando que es una tarjeta con un nombre.   
   
**Para migrar estos datos al sistema de VRIM:** 
* Ingresar en el menú a reportes en el módulo "otros", seleccionar "interfaz" y "ejecutar interfaz de artículos"    
* Y seleccionar el botón "Migrar Artículos"  
* Ingresar en el menú a reportes en el módulo "otros", seleccionar "interfaz" y "ejecutar interfaz de juegos de artículos"    
* Y seleccionar el botón "Migrar Juegos de Artículos"    
   
Dar de alta una agencia (desde el sistema de Salud Interactiva)   
* Ingresar al apartado de control de agencias   
* Seleccionar una procedencia   
* Replicar los datos de la oficina creada desde VRIM   
   
### Dar de alta un programa de ventas (desde el sistema de Catálogos de Salud Interactiva)  
* Ingresar a Captura y programa de venta para vincular con agencias y oficinas    
* Asignar nombre   
* Asignar canal de venta   
* Asignar canal de cobro   
* Asignar producto  
* Asignar afiliación    
* Indicar si hay edad máxima para la venta   
* Indicar num máx de beneficiarios (en VRIM 0)   
* Indicar importe de cargo   
* indicar frecuencia de pago   
* Indicar vigencia en número de meses   
* Indicar si existe cancelación automática al término de la vigencia   
* Indicar si aplican validaciones   
* En la sección de "Asignación de procedencia" indicar procedencia, agencia, tipo de producto    
* En la sección de beneficios, seleccionar los beneficios que apliquen   
   
### Mapeo del ticket a soporte técnico para migrar a los sistemas de salud (desde Excel)   
* Indicar id del tipo de producto   
* Indicar id y nombre del programa de venta    
*Indicar id de procedencia y agencia   
* Indicar num de oficina de VRIM   
   
### Asignar usuarios y permisos   
* En el módulo de usuarios asignar:    
  * Área   
  * Departamento   
  * User, password   
  * Nombre completo   
  * Puesto   
  * E-mal   
  * Condición      
* Asignar oficina sobre las que puede operar   
   
### Registrar solicitud de venta   
* Entrar al módulo de venta de caja   
* Indicar si el agente es VRIM o INBURSA   
* Indicar num de vendedor   
* Indicar el folio de la solicitud presentada   
* Indicar qué tipo de solicitud (normal, especial, cuenta chica-reposición, cortesía, cuenta alterna, renovación)   
* Indicar num telefónico   
* Indicar id del producto   
* Indica cantidad   
* Seleccionar entidad federativa   
* Enviar el producto a caja  
* Ir a la sección de "Caja"    
* Agregar forma de pago  
* Agregar banco, importe, referencia 
   
En el la sección de captura:   
Se registran los datos de la venta:   
 * Persona física o moral   
 * Asignar titular   
 * Indicar domicilio y contacto   
 * Si se desea, agregar tarjetahabiente   
 * Indicar domicilio de entrega   
 * Aplicar validación del proceso   
   
### Corte   
Permite generar el número de las membresías. Está a cargo de un usuario tipo supervisor   
* Seleccionar oficina   
* Confirmar realización del corte de todas las solicitudes    
A partir de ese momento se genera el número de membresía que aparece en la aplicación de atención a clientes.   
   
### Validar solicitudes   
Las validaciones están a carga de un supervisor, que entra al sistema de VRIM en el módulo "Validación" de la sección "Oficinas"   
* Indicar oficina    
* Marcar check de validación   
   
Configurar beneficios (desde el sistema de Salud Interactiva)   
* Seleccionar la sección de "Aseguradoras"   
* Entrar al módulo de configuración de beneficio   
* Se indica aseguradora, frecuencia de cobro, edad de inicio y fin de cobertura, nombre de la póliza, día de proceso   
* Se apunta al servidor de producción  
* Indicar ruta del FTP   
* Se puede indicar envío automático sin conciliar con las bases de datos   
   
### Captura masiva de venta     
Funciona para que el personal de logística pueda saber toda la información necesaria para el envío de las tarjetas de las membresías
Se tiene un layout en excel con un conjunto de campos que se tiene que registrar:   
* Folio   
* Tipo de Póliza   
* Fecha de venta- registro    
* Fecha de vigencia   
* Entidad   
* Nombre completo   
* Num de tarjeta   
* Etiquetas: indican la forma distribución y ordenamiento de las tarjetas, por ejemplo, por departamentos, número de empleado, etc. La etiqueta 1 es la de mayor prioridad en el ordenamiento.    
    
Los datos de layout se pueden validar desde la aplicación de VRIM en la sección de Oficinas en el módulo de  Importaciones:   
* Cargar el layout
* Importarlo al sistema   
* Se visualizarán los errores en el archivo de existir
* De no existir errores se genera un recibo informativo por la carga del layout   
   
### Producción    
* Acceder a la sección de Reportes en el módulo de Programación de Reportes    
* Seleccionar oficina y fecha de corte   
* Acceder al módulo de Monitor de Reportes   
* Indicar canal de venta y fecha de corte   
* Del listado de todos los cortes por oficina, el de interés seleccionar la opción de generar o de descargar   
* Guardar el archivo descargado de extensión .csv a .xls   
* Ejecutar la macro de Excel   
   
   
  

   
    
    
   

 

    
   

    
