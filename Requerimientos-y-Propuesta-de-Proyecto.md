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
   
![Diagrama General](https://drive.google.com/drive/u/0/folders/1TKadt0N1pC_0mAJZfUf9wQ5m0z2AupW-)   
   
## Descripción   
   
### SI Catálogos   
   
Es el núcleo de la aplicación. Permite configurar y administrar los programas de venta, productos e insumos con sus respectivos beneficios y validaciones, y control de procedencias y afiliaciones (abanico de productos genéricos). A través de interfaces, SI Catálogos se comunica con aplicaciones externas para la facturación a través del ERP Intelisis, y la administración de cobranzas masivas y la generación de estadísticas. Dentro de SI Catálogos también se administran las auditorías de ventas (de texto, audio, TDC o audio sin auditoría).    
   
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
   


    
        
   
