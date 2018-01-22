# RESUMEN EJECUTIVO 

## Introducción 

Salud Interactiva es una empresa 100% mexicana, fundada en 1998, dedicada al desarrollo, integración y administración de servicios de salud y bienestar que busca aprovechar los avances tecnológicos y de la ciencia para desarrollar programas de vanguardia especializados, personalizados, oportunos, de calidad, educativos y colaborativos que contribuyan a crear conciencia de la responsabilidad de la salud, generando una cultura de prevención y hábitos de autocuidado saludables.  
   
## Objetivo del sistema   
   
El sistema a desarrollar ayudará a VRIM y Medical Home a brindar y administrar sus servicios de salud, permitiendo llevar un control de los insumos y productos disponibles, programas de venta, logística, cobranzas, ventas, facturación, servicio al cliente, auditoría de ventas y administración de la red médica y contabilidad tanto para VRIM como para Medical Home.    
   
## Alcance del proyecto   
   
En esta primera fase, el equipo realizará un análisis de requerimientos del sistema de aplicaciones con que actualmente operan VRIM y Medical Home, considerando las mejoras y áreas de oportunidad detectadas durante las reuniones. El equipo entregará los lineamientos de arquitectura tecnológica de la aplicación y la estructura de datos necesaria.   
   
# ROADMAP   
   
* Reunión de descripción general del negocio                          -  5 de enero del 2018   
* Reunión de análisis de roles y funcionamiento de los convenios      -  8 de enero del 2018   
* Reunión de análisis de programas de venta y productos               - 10 de enero del 2018   
* Reunión de análisis de canales de venta                             - 12 de enero del 2018   
* Reunión de análisis de captura de venta en Call Center              - 15 de enero del 2018   
* Reunión de análisis de captura de venta directa y por convenio      - 17 de enero del 2018   
* Reunión de análisis del SAR y CAMT                                  - 19 de enero del 2018   
    
# DIAGRAMA DE CONTEXTO DEL SISTEMA   
   
A continuación se muestran todas las aplicaciones con las que cuentan VRIM y Medical Home y cómo se comunican entre ellas.   
   
![Diagrama General](https://drive.google.com/drive/u/0/folders/1TKadt0N1pC_0mAJZfUf9wQ5m0z2AupW-)   
   
## Descripción   
   
### SI Catálogos   
   
Es la aplicación encargada de administrar y configurar los programas de venta que se ofrecen a particulares y corporativos. Implica la configuración de productos disponibles con sus insumos y beneficios asignados de una determinada afiliación y procedencia, así como el manejo de la cobranza de dichos programas de venta a través de sus diferentes medios de cobro y el manejo de los periodos de pagos por programa de venta. Además, implica el manejo de la logística por las ventas generadas, mismas que son validadas y auditadas para garantizar ventas correctas.   
   
### Servicios   
   
Engloba al sistema de Centro de Atención Médica Telefónica, donde todos los Call Centers de Medical Home brindan atención médica a sus usuarios a través de una evaluación médica basada en protocolos de salud, apoyan en urgencias médicas con atención médica inmediata con el envío de ambulancias y brindan referencias médicas y de proveedores, y se da seguimiento a las llamadas realizadas.   
   
### Auditoría   
   
La aplicación permite auditar las ventas realizadas a través del Call Center, mediante el envío de los audios de las llamadas, en las que se analiza el contenido para verificar que la venta se haya realizado correctamente y que los usuarios hayan aceptado dicha venta.   
   
### Captura de ventas   
   
Permite registrar la captura de las ventas realizadas a través de sus distintos canales de venta, como venta uno a uno a través de Call Center, venta directa a través de asesores, venta corporativa a través de brokers y directamente a empresa, micrositios (para revendedores de productos, a los que se les brindan web services para que usen en sus aplicaciones) y apps móviles.   
   
### Sistema de Administración de Redes   
   
Permite administrar la red médica disponible, dando de alta nuevos médicos, revisar los documentos correspondientes, generar comunicación con los médicos, administrar la publicidad en las aplicaciones y sitios web, manejar la agenda de los médicos, y facturación y pago a proveedores.   
   
### Cobranza masiva   
   
Engloba el manejo de los medios de cobro utilizados en ventas masivas y ventas uno a uno. Telmex y Telnor cuentan con su propio calendario de cobros, y mensualmente se realiza el cobro correspondiente. En Sears, los cobros se hacen en el momento de la venta. El cobro con tarjeta de crédito se hace a través del sistema OpenPay con planes mensuales con recurrencia o anuales.   
   
### Seguridad   
   
Permite administrar los permisos y privilegios que tendrán los roles de los usuarios dentro de las distintas aplicaciones, determinado las tareas y acciones que pueden realizar, así como altas y bajas de cada uno de los roles disponibles.   
   
### CRM   
   
Destinado a administrar las campañas publicitarias personalizadas para cada usuario o empresa afiliada a Medical Home y a VRIM, de acuerdo a sus necesidades, proporcionando recomendaciones e información de utilidad.   
   
### Estadística   
   
Destinado a medir y generar reportes médicos sobre los usuarios y predicciones de salud y mejora de servicios, análisis de la red médica y de las ventas.   
    
### Intelisis   
   
ERP utilizado por la empresa para administrar su facturación, compras, control de inventarios y productos   
   
### Empresa saludable   
   
Programa que se ofrece a las empresas corporativas para una evaluación de salud a sus empleados y se sacan planes de salud que se pueden implementar para los empleados. Es una herramienta se configuran a las empresas con todos los indicadores de salud.     
   
# DIAGRAMA DE CONCEPTO DEL SISTEMA .   
   
A continuación se describe la unidad principal del sistema y la relación de sus componentes.   
   
![Diagrama SI Catálogos](https://drive.google.com/drive/u/0/folders/1TKadt0N1pC_0mAJZfUf9wQ5m0z2AupW-)     
       
## Descripción   
   
### Productos   
   
Contiene el catálogo de los servicios que se ofrecen, clasificados en productos VRIM, Medical Home, Videoconferencia, TDC*, CAMT (Centro de Atención Médica Telefónica), Empresa Saludable y PAMI*   
   
### Insumos   
   
Son los distintos productos que pueden contener los servicios ofrecidos dentro del catálogo de productos, como directorios, tarjetas de membresías, cuponeras, etc.     
      
### Beneficios   
   
Son los bienes que se pueden añadir a los productos ofrecidos, como beneficios en stock limitados a cierta cantidad que incluyen consultas gratuitas, ambulancias y seguros ofrecidos por Inbursa y otras aseguradoras.   
   
### Facturación   
   
Permite administrar la forma en la que se lleva el control de la facturación, estableciendo distintos periodos de cobro como anuales, mensuales, fijos o por periodo.   
   
### Procedencia   
   
Indica la entidad de donde proviene la venta, por ejemplo, si es de VRIM, Medical Home, ventas digitales, etc.   
   
### Afiliación   
   
Contiene el catálogo de todos los productos genéricos disponibles.   
   
### Canal de cobranza   
   
Son los distintos medios de cobro disponibles para las ventas uno a uno, como Telmex y Telnor, Sears y OpenPay o L2B para el caso de tarjetas de crédito y débito.   
   
### Auditoría   
   
Ayuda a verificar que las ventas se hayan realizado debidamente en los términos correctos, y que hayan sido aceptadas por los usuarios. En en Call Center, la auditoría se realiza a través de la revisión del texto y audio de las llamadas realizadas, si es que se requiere dicha revisión.   
   
### Logística   
   
Es el área encargada de coordinar la entrega de los pedidos de membresías y productos solicitados por particulares y corporativos, generando las órdenes de trabajo pertinentes y determinado el tipo de impresión y si es necesarios, el armado de los kits con los insumos pertinentes.   
   
### Validación   
   
Permite verificar que el proceso de la venta sea posible, desde si existe cobertura para el usuario, si el tipo de venta genera una membresía, número máximo de beneficiarios que puede tener la membresía y verificar que los vendedores no se encuentren en una lista negra por ventas fraudulentas.   
   
# ARQUITECTURA   
   
****   
      
# ESQUEMA DE BASE DE DATOS   
   
*****   
   
# FUNCIONALIDAD DEL SISTEMA   
   
## SI Catálogos   
   
### Programa de Venta   
    
Permite configurar los elementos necesarios para la venta de servicios a particulares y corporativos. En él, se establece para cada tipo de programa las oficinas donde puede ofrecerse, el canal de venta pertinente, esquema de cobranza, el tipo de auditoría a usarse si es que requiere, el tipo de entrega de los productos e insumos, las validaciones que deben aplicarse para que sea posible la venta, la indicación de si el programa generará un número de membresía por los *productos generados(????) y el estatus del programa.    
Estos programas de venta funcionan como convenios, brindando un precio preferente a corporativos con productos y esquemas de cobro personalizados.  
   
![Diagrama de Actividades](https://drive.google.com/drive/u/0/folders/1TKadt0N1pC_0mAJZfUf9wQ5m0z2AupW-)   
   
   
### Catálogo de Productos   
   
Configura los elementos básicos de un producto, mismos a los que se les añaden los componentes necesarios para introducirlos en un programa de venta. Indica la red médica a la que pertenece el producto, y si dicho producto genera una orden de trabajo para configurarle los insumos correspondientes, así como los beneficios asignados y las validaciones requeridas para su venta.   
   
![Catálogo de productos](https://drive.google.com/drive/u/0/folders/1TKadt0N1pC_0mAJZfUf9wQ5m0z2AupW-)  
   
### Productos   
   
Cada programa de venta tiene asignado uno o más productos, donde se determina el precio de cada uno, si aplica algún esquema de descuento, los esquemas de comisiones correspondientes a los asesores directos que pueden vender los productos y qué vendedores pueden ofrecer el producto, información sobre los beneficiarios del producto como número y su edad mínima y máxima así como tipo de impresión y presentación de las tarjetas de membresía estableciendo su vigencia.   
   
![Diagrama de actividades](https://drive.google.com/drive/u/0/folders/1TKadt0N1pC_0mAJZfUf9wQ5m0z2AupW-)   
   
## Captura de ventas   
   
Venta Uno a Uno   
   
Es el esquema de venta utilizado en los diversos Call Centers de Medical Home. La captura permite a los vendedores de call center registrar los datos generales del titular de la membresía, su dirección, datos de los beneficiarios del titular, dirección de entrega de las membresías y si se requiere, se realiza un cuestionario médico para obtener información de utilidad sobre la salud del titular para ofrecerle servicios futuros.     
   
   
   
   
     
   


    
        
   
