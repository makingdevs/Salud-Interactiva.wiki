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

**Proceso** .

1. Asignar nombre.

2. Seleccionar oficinas.
   2.1 Administrar catálogo de oficinas

3. Determinar canal de venta:

* Mercados Masivos
* Brokers
* Venta corporativa
* Venta directa
* Ventas digitales
* Ventas inbound

   3.1 Administrar canal de venta

4. Determinar esquema de cobranza
* Canal de cobranza
* Frecuencia de cobro

  4.1 Administrar esquemas de cobro

5. Indicar tipo de auditoría

* No requiere
* Audio
* Texto
* TDC
* Audio sin auditoría

6. Determinar tipo de entrega

* Domicilio
* Oficina

7. Indicar validaciones correspondientes

   7.1 Administrar catálogo de validaciones

8. Indicar si el programa de venta genera membresía

   8.1 Asignar número de membresía

9. Asignar estatus del programa

* Activo
* Inactivo


### Catálogo de Productos

Configura los elementos básicos de un producto, mismos a los que se les añaden los componentes necesarios para introducirlos en un programa de venta. Indica la red médica a la que pertenece el producto, y si dicho producto genera una orden de trabajo para configurarle los insumos correspondientes, así como los beneficios asignados y las validaciones requeridas para su venta.

**Proceso**

1. Indicar nombre del producto

   1.1 Establecer código de producto.

2. Indicar Red Médica

* VRIM
* Medical Home

3. Indicar si genera orden de trabajo

   3.1 Establecer número de insumos

   3.2 Agregar insumos

   3.3 Administrar catálogo de insumos

4. Asignar beneficios

5. Asignar validaciones

### Productos

Cada programa de venta tiene asignado uno o más productos, donde se determina el precio de cada uno, si aplica algún esquema de descuento, los esquemas de comisiones correspondientes a los asesores directos que pueden vender los productos y qué vendedores pueden ofrecer el producto, información sobre los beneficiarios del producto como número y su edad mínima y máxima así como tipo de impresión y presentación de las tarjetas de membresía estableciendo su vigencia.

**Proceso**

1. Seleccionar producto

   1.1 Elegir producto del catálogo de productos

   1.2 Ver código de producto

2. Establecer precio

   2.1 Indicar si aplica esquema de descuento

   2.2 Aplicar esquema de comisión

     2.2.1 Administrar esquema de comisiones

3. Habilitar vendedores

   3.1 Seleccionar vendedores autorizados para el programa de venta

     3.1.1 Administrar catálogo de vendedores

4. Indicar tipo de impresión:

* Individual
* Familiar

5.Determinar número de beneficiarios

   5.1 Indicar edad mínima de beneficiarios

   5.2 Indicar edad máxima de beneficiarios



6. Determinar presentación del producto

   6.1 Subir archivo para el logo de la tarjeta

   6.2 Capturar teléfono de contacto

   6.3 Administra catálogo de presentaciones

7. Indicar tipo de vigencia

* Mensual
* Anual
* Por periodo

   7.1 Establecer fecha de inicio

   7.2 Establecer fecha de fin

8. Habilitar renovación automática

   8.1 Habilitar renovación automática de vigencia

   8.2 Habilitar cancelación automática

     8.2.1 Habilitar semanas de gracia.

## Captura de ventas

### Venta en caja (directa)

Es el esquema de venta utilizado por asesores VRIM e Inbursa, que llevan sus solicitudes de membresías logradas a las oficinas de cualquiera de las dos empresas, donde un capturista ingresa los datos al módulo de captura en línea para procesar el cobro y generar la comisión al asesor correspondiente y si es necesario, se le entregan al asesor los kits con los insumos necesarios.

**Proceso**

1. Seleccionar agente

   * VRIM
   * Inbursa

   1.1 Ingresar número de agente

   1.2 Ver estado del agente:

       * Estatus
       * Inicio de vigencia
       * Fin de vigencia
       * Tipo de Asesor
       * Documentos faltantes

2. Registrar folio

   2.1 Indicar si existe folio original

3. Indicar tipo de póliza

  * Normal
  * Especial
  * Cuenta chica
  * Cortesía
  * Cuenta alterna
  * Renovación

4. Indicar tipo de prioridad

5. Ingresar número de teléfono

  * Uso
  * Tipo
  * Lada
  * Teléfono
  * Extensión

6. Mostrar total de la venta

   6.1 Mostrar subtotal

   6.2 Indicar si existen gastos de venta

   6.3 Indicar si requiere factura

7. Agregar productos

   7.1 Ingresar código

   7.2 Ver precio

   7.3 Ver bono

   7.4 Agregar descuento**

   7.5 Ver precio por unidad

   7.6 Agregar cantidad

   7.7 Ver importe

8. Agregar Estado

9. Agregar observaciones

10. Ir al módulo de caja

    10.1 Seleccionar solicitud

         10.1.1 Ver folio
         10.1.2 Ver total

    10.2 Seleccionar tipo de pago

         - Crédito
         - Contado

    10.3 Seleccionar forma de pago

          - Efectivo
          - Tarjeta de crédito o débito
          - Cheque
          - Transferencia electrónica

        10.3.1 Agregar importe

        10.3.2 Seleccionar banco

           10.3.2.1 Agregar referencia

        10.3.3 Agregar fecha de pago

        10.3.4 Ver importe a pagar

        10.3.5 Ver subtotal de pago

        10.3.6 Ver monto faltante

        10.3.7 Ver puntos VRIM

        10.3.8 Ver ticket de venta

11. Emitir Póliza

        11.1 Seleccionar póliza de captura

        11.2 Ver información general

           11.2.1 Ver folio de solicitud

           11.2.2 *Fecha de venta

           11.2.3 Ver tipo de póliza

           11.2.4 *Fecha de vigencia

           11.2.5 Ver fecha de registro

           11.2.6 Seleccionar tipo de persona

           11.2.7 Ver tipo de prioridad

           11.2.8 Establecer fecha compromiso

           11.2.9 agregar observaciones

        11.3 Ingresar datos del titular

           11.3.1 Ingresar información personal

             11.3.1.1 Nombre, Apellido Paterno, Apellido Materno, fecha de nacimiento, sexo.

           11.3.2 Ingresar domicilio

             11.3.2.1 Calle, número exterior, número interior, entre calles, referencias, estado

             11.3.2.2 Ingresar código postal

             11.3.2.3 Generar estado, colonia, ciudad y municipio/delegación

        11.4 Ingresar correo electrónico

        11.5 Agregar teléfonos

        11.6 Agregar información fiscal

        11.7 Ver resumen de la venta

        * Vendedor, autorizador

        * Productos agregados

        11.8 Ingresar dirección para la entrega de pedido

        11.9 Ver resumen del pago

        11.10 Revisar validaciones


### Venta Uno a Uno (Call Center)

Es el esquema de venta utilizado en los diversos Call Centers de Medical Home. La captura permite a los vendedores de call center registrar los datos generales del titular de la membresía, su dirección, datos de los beneficiarios del titular, dirección de entrega de las membresías y si se requiere, se realiza un cuestionario médico para obtener información de utilidad sobre la salud del titular para ofrecerle servicios futuros.    
    
   
### Ventas Masivas    
    
**Reenvíos Masivos**  
    
**Proceso**   
    
1. Buscar membresías que requieren reenvío     
   1.1 Seleccionar procedencia     
   1.2. Seleccionar agencia   
   1.3. Seleccionar programa de venta    
   1.4. Ver resultados de membresías activas    
        * Folio    
        * idMembresía    
        * idSuscripción    
        * Membresía    
        * idSocio    
        * Nombre    
        * Apellido Paterno    
        * Apellido Materno    
        * Género    
        * Fecha Nacimiento    
        * Email    
        * Nombre en membresía    
        * Tipo de socio    
        * Parentesco    
        * Teléfono    
        * Movimientos (alta, editar, nuevo)    
        * Reenvío (aplica o no aplica)    
        * Requiere tarjeta     
        * Núm. de tarjetas requeridas     
        * Tipo de impresión (individual, familiar, ninguna)    
   1.5 Modificar datos de membresías activas     
    
2. Agregar motivo de reenvío   
   * Directorio    
   * Normal    
   * Reimpresión a solicitud del corporativo    
   * Reimpresión por error MH    
   * Tarjetas    
   * Welcome kit   
    
3. Agregar detalles de reenvío    
   * Agregó y/o eliminó beneficiarios    
   * Cambio a plan familiar    
   * Corrección gramatical
   * Envío total de kit    
      * id    
      * Insumos    
      * Cantidad    
      * Incluir      
   * Reenvío sólo tarjeta    
   * Reimpresión de kit    
   * Reposición de plásticos    
    
4. Ver información del reenvío    
   * Número de registros   
   * Registros válidos   
   * Registros inválidos   
   * Estatus   
   
5. Programar reenvío.   
    
**Cargas Masivas**.   
   
**Proceso**.    
   
1. Ingresar datos de procedencia.  
   * Procedencia.  
   * Agencia.  
   * Programa de Venta.  
   * Vendedor.  
   * Póliza.  
   * Validad Duplicados.  
   * Vigencia por PV.    
    
2. Ingresar datos de membresías.    
   * ID.   
   * QR.   
   * No. Membresía.   
   * Vigencia.   
    
3. Ver información de la carga    
   * Estado   
   * Registros válidos   
   * Registros inválidos   
   * Ver errores.   
     * Corregir datos de membresía.    
    
**Cancelaciones Masivas**.  
   
**Proceso**.   
   
1. Elegir tipo de cancelación.   
   * Petición socio.   
   * Bajas empresa saludable.    
   * Auditoría mercados masivos.  
   * Baja a petición de corporativos.  
   * Fin vigencia cancelación masiva.   
    
2. Elegir motivo de cancelación.  
   * Contra cargo.   
   * Cancelación a petición PROFECO.    
   * Cargo incorrecto.  
   * No reconoce cargo.  
   * Devolución.  
   * Proceso cobranza.  
   * Mala venta.  
   * Insuficiencia en la red.  
   * Cancelación voluntaria.  
   * Motivos económicos.  
   * Mal servicio red médica.  
   * Mal servicio SAC.  
   * Aumento de precio.  
   * Mal servicio médico telefónico.     
    
3. Ingresar datos de membresías.   
   * Folio.   
   * idSuscripción.  
   * idMembresía.  
   * cveSocioSAM.  
   * Procedencia.  
   * Agencia.   
   
2. Ver información de la cancelación    
   * Estado.  
   * Total   
   * Registros válidos   
   * Registros inválidos.  
   * Programar   
   * Ver errores.   
     * Corregir datos de membresía.
     
    
**Reactivaciones Masivas**.    
    
**Proceso**  
   
1. Ingresar datos de membresías.    
   * Folio.   
   * idSuscripción.   
   * idMembresía.   
   * cvSocioSAM.   
   * Procedencia.  
   * Agencia.      
    
2. Ver información de la carga    
   * Estado.   
   * Total   
   * Registros válidos   
   * Registros inválidos.   
   * Procesar   
   * Ver errores.   
     * Corregir datos de membresía.     
    
**Activación Masiva de Vigencias**.   
   
**Proceso**.  
   
1. Seleccionar vigencia por programa de venta.   
    
2. Seleccionar vigencia por producto del programa de venta.   
   
3. Ingresar datos de membresía.   
   * idSuscripción.  
   * cveSocioSAM.  
   * fcFecVigenciaInicial.   
   * fcFecVigenciaFinal.   
   
4. Ver información de las vigencias.   
   * Estado.   
   * Total   
   * Registros válidos   
   * Registros inválidos.    
   * Ver errores.   
     * Corregir datos de membresía.    
    
**Cambio de programa masivo**.   
   
**Proceso**.   
    
1. Indicar procedencia actual.  
   
2. Indicar agencia actual.  
   
3. Indicar programa de venta destino.   
   
4. Indicar motivo de cambio.   
   
5. Buscar programa de venta candidato     
   5.1 Indicar procedencia.  
   5.2 Indicar agencia.   
   5.3 Seleccionar programa de venta.  
   
6. Ingresar datos de membresías.  
   * idMembresía.   
   * idSuscripción.    
   * Membresía.  
   * idTipoSocio.  
   * idProcedencia. 
   * nomProcedencia. 
   * idAgencia.  
   * nomAgencia.  
   * idProgramaVenta.  
   * nomProgramaVenta.    
     
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -     
**Operaciones Masivas en VRIM**.   
    
**Carga masiva de beneficiarios***  
    
**Proceso**     
    
1. Buscar beneficiario.    
   * Ver membresía.  
   * Ver programa de venta.  
   * Ver productos. 
   * Ver vigencias  
       
3. Ingresar datos de beneficiarios.  
   * Num. Tarjeta.  
   * Nombre 
   * Ap. Paterno  
   * Ap. Materno  
   * Género.   
   * Fecha Nacimiento.  
   * Parentesco.  
   * Porcentaje de seguro.   
   
4. Importar datos a membresía del titular     
    
           
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## Sistema de Administración de Redes (SAR)

### 1. Módulo Identificación

**Proceso**

    1. Fecha de Ingreso

       2. Módulo para creación y edición de comunicación general

       3. Módulo de Generación de Convenio

    4. Datos generales

       * Nombre

       * Edad

       * Sexo

       * Fecha de nacimiento

       * Lugar de nacimiento

       * Domicilio

       * Correo

       * Teléfonos

    5. Datos Académicos

       * Licenciatura

          * ¿Dónde?

          * ¿Cuándo?

          * Título obtenido

       * Especialidad

          * ¿Dónde?

          * ¿Cuándo?

          * Título obtenido

       * Certificación

          * Periodo

    6. Datos de Consulta

       * Dirección de Atención

       * Horarios

       * Teléfonos para citas

       * Localización

         * Características especiales:

             * idioma

             * rampa

             * estacionamiento

             7. Módulo Sucursales / Consultorios

    8. Tipo de Servicios

       * Consulta externa

         * Precio

         * ¿con qué aseguradoras trabaja?

           * Catálogo de aseguradoras

       * Consulta gratuita para el paciente:

         * Pagada SI

         * ¿Cuando se requiere?

           * Número de referencia

           * Número de autorización

       * Consulta a domicilio

         * AMBUBER

         * Políticas de servicio

       * Video-consulta

         * Precio público

         * Precio membresía

         * Precio estipulada por SI

         * APP

       * Pláticas

         * Precio público

         * Precio membresía

         * Precio estipulada por SI

       9. Módulo de carta de autorización

         * Fecha de respuesta

         * Fecha de servicio

         * Validación de servicio

       10. Módulo de facturación**

         * Solicitud de Recibo de honorarios

           * Generar un PDF, XML

         * Recepción de Recibo de honorarios

         * Validación del Recibo de honorarios

           * Si

             * Firma digital para proceso de pago (Autorización)

           * No

             * Envío de comunicación para cambio

             * Recibimos información correcta

    11. Promociones

       * Especificaciones, template (Diseño)

         * Cumplimiento de COFEPRIS

       12. Módulo diseño de promociones

       13. Módulo para comunicación medico-redes-diseño

    14. Publicidad

       * Directorio general

         * Resalte

           * Costos

             * Limitados a existencias por edición

         * Fracciones de páginas o unidades

           * Costos

         * Ubicación dentro de directorio

           * Costos

       * Web

         * Banner

           * Principal

             * ¿A quién va dirigido?

           * Búsqueda por:

             * Especialidad

             * Ubicación

             * Resultado de búsqueda

       * App

         * Banner

           * Especificaciones

             * Costos

         * Mensajes Push (pop up)

           * Especificaciones

             * Costos

             * Localización

        * De incorporación

          * Por zona de influencia

            * datos demográficos

        * Promocional

          * Por zona de influencia

            * datos demográficos

        15. Módulo diseño de publicidad

        16. Módulo para comunicación médico-redes-diseño

        17. Módulo de reporteo por visualizaciones:

            * Datos demográficos

             * Género

             * Edad

             * Lugar

     18. Identificación fiscal

         * RFC

         * FIEL

           * Firma electrónica/validación sello digital SHCP

        * Módulo de validación de servicios para pago

        * Módulo de comunicación con comercial

        * candado para pago vs ingreso

     19. Identificación bancaria

        * Institución Bancaria

        * Cuenta

        * CLABE

     20. Expediente clínico electrónico a disposición del médico

        * Formatos con logos:

          * SI

          * VRIM

          * Empresa Saludable
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 2. Módulo Convenios

### Proceso

     1. El objetivo es llenar de manera automática los convenios de las distintas líneas de negocio de la empresa, enviándola a cada uno de los proveedores para su firma y posterior carga en Sistema.

     2. Se necesitan templetes de Salud Interactiva, VRIM, Medica Club, TDC, etc.

     3. Tipo de convenios:

        * Persona Física

        * Persona Física con Actividad Empresarial

        * Persona Moral

     4. Información por tipo de persona:

        * Persona Física:

          * Nombre Completo

          * Datos académicos

          * Domicilio para recibir notificaciones

          * RFC

          * Domicilio de consulta

          * Precio de consulta

          * Porcentaje de descuento para procedimientos

          * Promociones (costo público, costo promoción)

        * Persona Física con Actividad Empresarial:

          * Nombre Completo

          * Datos académicos

          * Domicilio para recibir notificaciones

          * Productos o servicios que ofrece

          * RFC

          * Porcentaje de descuento para productos y servicios

          * Lista de sucursales que incluya dirección, teléfono, correo electrónico y responsable

          * Promociones (costo público, costo promoción)

          * Lista de productos y/o servicios con precio público y precio para SI

        * Persona Moral

          * Representante legal

          * Nombre Comercial

          * Datos de Constitución

          * Domicilio para recibir notificaciones

          * Información del Representante Legal

          * RFC

          * Porcentaje de descuento para productos y servicios

          * Lista de sucursales que incluya dirección, teléfono, correo electrónico y responsable

          * Promociones (costo público, costo promoción)

          * Lista de productos y/o servicios con precio público y precio para SI

       5. Fecha de Convenio

       6. Fecha de Renovación

       7. Renovación de convenio

       8. Debe tener la capacidad de configurar el convenio dependiendo de la especialidad o actividad profesional, así como, si es área médica o beneficio comercial

       9. De acuerdo con el giro de la empresa, debe solicitar Licencia Sanitaria, Aviso de Funcionamiento, Responsable Sanitario
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 3. Módulo Documentos

### Proceso

    1. El objetivo es contar con la documentación necesaria por cada proveedor, con capacidad de visualización y descarga, además de ofrecer control sobre la documentación enviada por cada proveedor.

    2. Espacio para cargar información en el sistema, determinando de acuerdo al tipo de proveedor los documentos necesarios

    3. Capacidad para cargar documentos en versiones pdf, jpg, png

    4. Almacenamiento en la nube para poder descargar los documentos desde cualquier ubicación

    5. Establecer la casilla de verificación y autorización del documento enviado para el administrador y super administrador

    6. Documentos médico:

       * Curriculum

       * Título profesional

       * Cédula profesional

       * Título de especialidad (opcional)

       * Cédula de especialidad  (opcional)

       * Certificación del consejo de especialidad (opcional)

       * RFC

       * CURP

       * Identificación oficial

       * Comprobante de domicilio (agua, luz o teléfono)

       * Carátula de estado de cuenta para depósito (nombre, banco, número de cuenta y CLABE)

    7. Documentos persona física actividad empresarial

       * Título profesional

       * Cédula profesional

       * Título de especialidad (opcional)

       * Cédula de especialidad  (opcional)

       * Certificación del consejo de especialidad (opcional)

       * Identificación oficial

       * RFC

       * CURP

       * Comprobante de domicilio (agua, luz o teléfono)

       * Carátula de estado de cuenta para depósito (nombre, banco, número de cuenta y CLABE)

       * Licencia sanitaria (opcional)

       * Aviso de funcionamiento (opcional)

       * Aviso de responsable sanitario (opcional)

       * Titulo profesional al responsable sanitario (opcional)

       * Cédula profesional al responsable sanitario (opcional)

       * Curriculum empresarial

    8. Documentos persona física actividad empresarial

       * RFC

       * CURP

       * Comprobante de domicilio (agua, luz o teléfono)

       * Carátula de estado de cuenta para depósito (nombre, banco, número de cuenta y CLABE)

       * Licencia sanitaria (opcional)

       * Aviso de funcionamiento (opcional)

       * Aviso de responsable sanitario (opcional)

       * Titulo profesional al responsable sanitario (opcional)

       * Cédula profesional al responsable sanitario (opcional)

       * Identificación Oficial del representante legal

       * Acta constitutiva

       * Poder notarial del representante legal

       * Registro público de la propiedad

       * Curriculum empresarial

    * Look&FillDocs

       * Solicitar los documentos
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 4. Módulo Sucursales

### Proceso

    1. Requerir la siguiente información:

       * Nombre de la Sucursal

       * Dirección Completa:

       * Calle y número

       * Colonia

       * CP

       * Municipio

       * Estado

       * Responsable de la Sucursal

       * Teléfono de atención

       * Correo electrónico

       * Horarios de atención

       * Servicios que presta

       * Accesibilidad***

       * Idioma***

    2. Módulo de Geolocalización, con capacidad para mover el mapa y fijar localización.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 5. Aplicación "Ambuber" relacionada al SAR
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 6. Aplicación KPI relacionada al SAR

### Proceso

    1. Apertura de Aplicación

    2. Acceso a membresía digital

    3. ¿Qué busca?

       * Localización de promociones
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# Sistema de Atención a Clientes (SAC)

## 1. Detalle de la membresía

## Búsqueda de Membresías

### Proceso

    1. Ingresar cualquier dato del cliente, como:

      * Nombre o Apellido

      * Teléfono

      * No de membresía

      * CURP

      * RFC

      Debe mostrar el resultado de la búsqueda, que deberá contener:

      * Membresía

      * Teléfono

      * Programa de venta

      * Afiliación

      * Nombre del Titular

      * Forma de pago

      * Estatus:

         * Activo

         * Inactivo

         * Suspensión temporal

    2. Actualizar el programa de venta

        * Indicara a qué programas de ventas se puede cambiar

        * Seleccionar el programa

    3. Solicitar autorización

       * Ingresar el nombre del supervisor

       * Ingresar la clave del supervisor

## Información de membresía

## Datos generales

### Proceso

    1. Mostrar los datos generales de la membresía:

      * Número de la membresía.

      * Socio desde

      * Canal de cobranza.

      * Afiliación

      * Estatus

      * Inicio de vigencia

      * Importe de cobro

      * Programa de venta

      * ID

      * Fin de vigencia

## Beneficiarios

### Proceso

    1. Mostrar los beneficiarios registrados en la membresía:

       * Nombre

       * Tipo

       * Parentesco

       * Fecha de Nacimiento

       * Estatus

       * Correo

    2. Agregar beneficiario

       * Id socio

       * Tipo socio

       * Nombre

       * Apellido paterno

       * Apellido materno

       * Nombre en tarjeta

       * Fecha de nacimiento

       * Edad

       * Sexo

       * e-mail

       * Estatus

       * Estado de nacimiento

       * Calcular CURP

       * Calcular RFC

       * Parentesco

       * Ocupación

       * Estado civil

       * Escolaridad

    3. Editar cualquier dato de los beneficiarios

    4. Carta Autorización:

        * Editar el molde de la carta autorización:

           * Guardar carta en PDF

           * Imprimir

           * Enviar a correo electrónico

## Direcciones

### Proceso

    1. Mostrar las direcciones registradas en la membresía:

        * Tipo

        * Dirección

        * Código Postal

        * Delegación/ Municipio

        * Estado

        * Envio

        * Estatus

        * Red de su localidad (medicalhome.com)

        * Promociones según su localización

    2. Agregar dirección

## Teléfonos

### Proceso

    1. Mostrar los teléfonos registrados en la membresías:

        * Tipo

        * Clave

        * Teléfono

        * Extensión

        * Estatus

    2. Agregar teléfono

## Imprime tarjetas

### Proceso

    1. Aplicar en los casos donde se tenga tipo de impresión familiar

## Kits

### Proceso

    1. Mostrar los kits registrados en la membresía:

        * Orden de trabajo

        * Fecha de generación

        * Estatus

        * Tipo de entrega

        * Programa de venta

        * Motivo de envio

        * Tipo de Impresión

        * Fecha última de modificación

        * Ver detalle del insumo:

            * Insumo

            * Cantidad

     2. Visualizar un mecanismo del rastreo de Kit indicado por logística

     3. A través del correo electrónico se mande una encuesta de satisfacción del envío del kit

## Histórico Retención

### Proceso

    * La retención se refiere cuando el cliente no quiere el servicio:

        * Hacer el registro de esta petición

    1. Mostrar las retenciones registradas en la membresía

        * Fecha de movimiento

        * Motivo

        * Tiempo al día de hoy en meses

        * Agente

## Historial médico

### Proceso

    1. Mostrar los datos generales médicos de la membresía

## Ambulancias

### Proceso

    * Conectar con los servicios de CAM para saber si se dieron los servicios

    1. Mostrar el histórico de las ambulancias:

        * Fecha de envío

        * Proveedor

        * Teléfonos

        * Traslado de

        * Traslado a

        * Costo

        * Tipo

        * Responsiva

        * Gratis

        * Estatus

## Beneficios

### Proceso

    1. Mostrar los beneficios registrados en la membresía:

       * Beneficio

       * Descripción

    2. Implementar un mecanismo de regulación:

        * Homologación

        * Alineación de las membresías

## CAMT

### Proceso

    1. Mostrar los registros de CAMT de la membresía:

       * Fecha de movimiento

       * Paciente

       * Motivo de la llamada

       * Médico que realiza el movimiento

## Abanderamiento

### Proceso

    1. Ingresar los datos para el abanderamiento:

       * Tipificación:

          * Folios

          * Promociones

          * Requerimiento

        * Acciones

     Es un módulo de comunicación entre personas que permite dar seguimiento o acompañamiento del cliente y   la membresía.

## Reenvío

### Proceso

    1. Ingresar los siguientes registros:

       * Motivo de reenvío:

          * Directorio

          * Normal

          * Reimpresión a solicitud del corporativo

          * Reimpresión por error MH

          * Tarjetas

          * Welcome Kit

       * Detalle de reenvío:

          * Actualización de directorio

          * Kit incorrecto de directorio

       * Número de suscripción

       * Insumo adicional

          * Catálogo de productos

       * Tipo de entrega

          * Catálogo de tipo de entregas

## Cambio de Programa de venta

### Proceso

    1. Ingresar los siguientes rubros:

       * Beneficiario

       * Programa de venta

       * Procedencia

       * Agencia

       * Supervisor

       * Clave

Implica cambio en la estructura de la membresía, pero lo importante son beneficios, beneficiarios, costo y canal de cobranza.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 2. Histórico de llamada

### Proceso

    1. Búsqueda por periodo

       * Desde

       * Hasta

    2. Mostar el histórico de las llamadas

       * Socio

       * Motivo

       * Autorizo

       * Fecha

       * Comentarios

       * Usuario
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 3. Registro motivo de llamada

### Proceso

    1. Indicar los siguientes rubros:

       * Beneficiario

       * Motivo

         * Confirmación de cancelación

         * Envio carta autorización

         * Información Medicall Home

         * No definida

         * No procede reactivación

         * Reactivación de membresía in

         * Reactivación de membresía out

         * Solicitud bonificación:

           * Se genere un folio de solicitud de bonificación

         * Solicitud carta de autorización

         * Solicitud de factura

         * Solicitud de Kit

         * Transferencia área médica

       * Sub-motivo

       * Comentarios
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 4. Cancelación de membresías

### Proceso

    1. Indicar los siguientes rubros:

       * Socio

       * Motivo de cancelación

         * Aumento de precio

         * Cancelación redes sociales

         * Cancelación voluntaria

         * Insuficiencia en la red

         * Mal servicio médico telefónico

         * Mal servicio red médica

         * Mal servicio SAC

         * Motivos económicos

         * No usa el servicio

         * Por farmacia

         * Retraso de mensajería

      * Comentarios

      * ¿Procede cancelación?

         * Sí

            * Socio

            * Motivo de retención:

               * Beneficios

               * Mot. Ret. Prod. Urgencias Médicas

               * Reactivación

            * Comentarios

          * No

       * Supervisor

       * Clave

    2. Mostrar el folio con el ha sido cancelada la membresía:

       * Fecha

       * Número de folio

       * Motivo de cancelación

Se deberían de enviar el folio de cancelación al cliente, y con ello tener la seguridad de que el cliente recibió su cancelación, considerar el desfase del último cobro.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 5. Reactivación de membresías

### Proceso

    1. Mostrar el folio con el que ha sido cancelada la membresía

    2. Mostrar el motivo de cancelación

    3. Dar opción a reactivar la membresía

    4. Ingresar los siguientes rubros:

       * Beneficiario

       * Motivo

       * Comentario

       * Supervisor

       * Clave

    5. Activar membresía
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 6. Queja

### Proceso

    1. Mecanismo para levantar una queja en SAC

       * Implementar el molde de queja
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 7. Histórico de Aclaraciones

### Proceso

    1. Mostrar la siguiente información:

       * Fecha en que se levanta la aclaración

       * Número de radicación

       * Resolución
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 1. Motivos de llamada

### Proceso

    1. Buscar el motivo de llamada:

       * Actualización beneficiarios

       * Actualización domicilio

       * Actualización titular

       * Cargos indebidos

       * Confirmación de cancelación

       * Confirmación de carta autorización

       * Estatus envio de Kit

       * Información incorrecta

       * Información Medicall Home

       * Kit no llego

       * Mala venta

       * No definida

       * No procede reactivación

       * Reactivación de membresía in

       * Reactivación de membresía out

       * Reenvío de Kit

       * Solicitud de bonificación

       * Solicitud carta de autorización

       * Solicitud de factura

       * Solicitud de Kit

       * Transferencia a alianzas

       * Transferencias área médica

       * Transferencias bonificaciones

    2. Agregar motivo de llamada:

       * Estatus

       * Nombre

       * Tipo motivo:

         * Principal

         * Sub motivo

         * Motivo

       * Canal de cobranza

       * Vincular

       * Mostrar cobro
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 2. Motivos de retención

### Proceso

    1.  Seleccionar motivo:

        * Beneficios

        * MH PLUS $49.90

        * Mot. Ret. Prod. Urgencias Médicas

        * Reactivación

        * Red Médica (especialidad/proveedor)

        * Ret. Seguro INBURSA

        * Urgencias Médicas

        * VRIM Beneficios

        * VRIM Promociones

        * VRIM Servicios funerarios

     2. Agregar nuevo motivo de retención
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## 3. Búsqueda de Motivos por Canal de Cobranza

### Proceso

    1. Ingresar los siguientes rubros:

       * Canal de cobranza:

         * Catálogo de canales de cobranza:

            * Cargo a recibo cable más

            * Gas natural

            * Inter-ventas

            * Medica club

            * MV Cortesías

            * MV Descuento a nómina

            * etc

        * Tipo de motivo

           * Motivo de cancelación

           * Motivo de llamada

          * Motivo de retención
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

## 1. Mantenimiento de Usuarios

### Proceso

    1. Muestra la siguiente información:

       * Id Usuario

       * Nombre

    2. Búsqueda de un usuario:

       * Nombre

       * Arroja la siguiente información :

           * Aplicación

           * Activado

           * Roles

           * Iniciales

           * Editar tal información

       * Opciones para:

          * Habilitar

          * Desbloquear

          * Reset

          * Agregar rol
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# Computer Telephony Integration Membresías (CTI Membresías)

## Búsqueda de datos membresías

### Proceso

    1. Buscar por teléfono

       * Definir métodos de búsqueda

    2. Muestra la siguiente información:

       * Membresía

       * Teléfono

       * Socio titular

       * Cobranza

       * Afiliación

       * Programa de venta

       * Estatus

       * Opción a ver detalles:

          * Procedencia

          * Agencia

          * Información de membresía:

             * Datos generales

             * Beneficiarios

             * Direcciones

             * Teléfonos

             * Envios kit

             * Histórico Retención

             * Históricos médico

             * Ambulancias

             * Promociones

             * Beneficios

CTI y SAC potencialmente pueden unirse en una sola aplicación.
<<<<<<< HEAD
<<<<<<< HEAD
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# Auditoría

## Módulo Administración

   1. Personal Callcenter

      * Búsqueda:

       * Procedencia

       * Cargo

       * Agencia

      * Resultados:

       * Apellido paterno

       * Apellido materno

       * Nombre(s)

       * Cargo

       * Activo

    2. Usuario del Sistema

    3. Registro asistencia

    4. Tipo evento

    5. Bitácora eventos
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -  - - - - - -
## Módulo Operación

   1. Validación audios

      * Auditoría de Grabación, ventas por Call Center:

       1. Datos:

         * Identificación Auditoría:

           * Fecha

           * usuario

           * Filtros de búsqueda para evaluación:

             * Procedencia

             * Agencia

             * Teléfono

             * Realizar auditoría:


              * Continuación

              * Recuperación


           * Reporte de operación:

             * Del día de hoy

             * Por rango de fecha

             * Desde

             * Hasta

             * Actualizar

           * Reporte

             * Fecha revisión

             * Codificación

             * Estatus auditoría

             * Subtotal

   2. Búsqueda teléfonos

   3. Revisión réplica CC
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## Módulo Reportes

   1. Monitoreo Operación

   2. Condensado de Auditoria

   3. Aceptados / Rechazados

   4. Aceptados / Rechazados ventas

   5. Control de calidad

   6. Control de calidad ventas

   7. Por auditoria

   8. Audios enviados por CC

   9. Registro de audios

   10. Reporte de ventas

   11. Ventas por producto

   12. Audios enviados por Call Center
- - - - - - - - - - - - - - - -  - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -  - - - - -
## Auditoría de grabación y Ventas realizadas por Call-Center

   1. Datos "Codificación del contacto y resultado"

      * Control interno:

        * Auditor

        * Fecha de auditoria

      * Datos de la venta

        * Folio de Captura

        * Teléfono

        * Procedencia

        * Vendedor

        * Fecha de venta

        * Estatus SAM

      * Estatus del contacto

1. Seleccionar tipo de usuario (registrado o no registrado).
2. Buscar usuario con cualquiera de sus datos.
   2.1 Mostrar sólo registros activados en la base de datos.
   2.2 Mostrar número de membresía, programa de venta y estado de membresía.
3. Seleccionar usuario
   3.1 Registrar teléfono de contacto.
   3.2 Ingresar fecha y hora de contacto.
   3.3 Mostrar género
   3.4 Mostrar rango de edad.
   3.5 Registrar correo electrónico.
4. Seleccionar canal de levantamiento de aclaración.
   4.1 Agregar descripción de la aclaración.
   4.2 Verificar que se hayan confirmado los datos.
5. Ver detalles de la aclaración.
   5.1 Ver canal de levantamiento.
   5.2 Ver descripción de la aclaración.
   5.3 Indicar si procede la aclaración.
   5.4 Ver estado de la aclaración.
6. Agregar codificaciones.
   6.1 Seleccionar tipo
       * Quejas
       * Bonificación
       * Reenvío de kit
       * Comentario
   6.2 Seleccionar motivo
   6.3 Seleccionar detalle
   6.4 Ver área de origen y área de solución.
   6.5 Describir solución sugerida.
7. Ver codificaciones
   * Editar
   * Borrar
   * Tipo
   * Motivo
   * Detalle
   * Área Origen
   * Área Destino
   * Solución sugerida
   * Fecha de alta
   * Fecha de modificación
8. Ver datos de radicación
   * Número de radicación.
   * Fecha de solución.
   * Radicado por
   * Encargado actual
   * Registro de actividades.
9. Buscar casos.
   * Por número de caso (número de radicación)
   * Por estado
   * Por número de membresía.
   * Por fecha de inicio
   * Por fecha de fin
   * Por teléfono
   9.1 Seleccionar caso
       9.1.1 Ver tipo de usuario
       9.1.2 Ver membresía
       9.1.3 Ver detalle de aclaración
       9.1.4 Ver codificaciones
   9.2 Agregar respuesta a aclaración
       9.2.1 Ver solución sugerida
       9.2.2 Indicar si procede aclaración
       9.2.3 Agregar descripción de la solución.
       9.2.4 Agregar proveedor.
       9.2.5 Indicar si genera orden de trabajo
             9.2.5.1 Seleccionar orden de trabajo
    9.3 Ver Consulta general de aclaraciones.

        * Venta valida

        * Error de captura

        * Welcome

        * Por audio

        * Por técnica de venta

        * Por captura

        * Por welcome

      * Tipificación

        * CP indicado no cuenta con cobertura

        * Dirección incompleta calle

        * Dirección incompleta No.

        * Dirección incompleta CP

      * Sub-tipificación

      * Observaciones

      * Venta modelo

      * Resultado auditoría:

      * Fecha de revisión

      * Agencia

      * Validador

      * Registro de grabaciones

        * Tipo de archivo:

          * Nuevo

            * Archivo de audio

            * Nombre de audio

            * Estatus de grabación

            * Fecha de registro

            * Script de venta:

              * ¿ Se ofrece información real del producto? (Operador y Validador)

              * El kit de bienvenida no es informativo (Operador y Validador)

              * No es una prueba, el cliente ya está inscrito (permanencia mínima de 6 meses si el cliente pregunta 2 veces)(Operador y Validador)

              * $69.90 más IVA en el siguiente recibe teléfono (Operador y Validador)

              * Se escucha "Si" del cliente (Operador y Validador)

            * Control de calidad

              * Saludo, identificación del operador y de la empresa (Operador)

              * Detector al decisor

              * Menciona el motivo de la llamada

              * Personalizada con el cliente

              * Manejo de sondeo

              * Maneja objeciones del cliente (mínimo 3)

              * Actitud para respetar la estructura del script

              * Brinda la información real y completa al cliente

            * Validación

              * Presentación

              * Nombre del titular

              * Dirección completa entre calles y referencia fichada

              * Fecha de nacimiento

              * Número Telefónico

              * Número de beneficiarios

              * Confirmación que el vendedor aplicó cuestionario médico

              * Información de Beneficios

   2. Beneficiario

      * Operación

        * Id. socio

        * Tipo socio

        * Nombre

        * Apellido paterno

        * Apellido materno

        * Fecha de nacimiento

        * Sexo

        * e-mail

        * Estatus

          * Activo

          * Inactivo

       * Estado de nacimiento

       * CURP

       * RFC

       * Parentesco

       * Ocupación

       * Estado civil

       * Escolaridad

       * Tipo
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
## Sistema de Información y Gestión de Aclaraciones (SIGA)

Es el sistema encargado del levantamiento de aclaraciones y quejas de los usuarios de las membresías, brindando soluciones y bonificaciones para los clientes.

**Proceso**

1. Seleccionar tipo de usuario (registrado o no registrado).

2. Buscar usuario con cualquiera de sus datos.
   2.1 Mostrar sólo registros activados en la base de datos.
   2.2 Mostrar número de membresía, programa de venta y estado de membresía.

3. Seleccionar usuario
   3.1 Registrar teléfono de contacto.
   3.2 Ingresar fecha y hora de contacto.
   3.3 Mostrar género
   3.4 Mostrar rango de edad.
   3.5 Registrar correo electrónico.

4. Seleccionar canal de levantamiento de aclaración.
   4.1 Agregar descripción de la aclaración.
   4.2 Verificar que se hayan confirmado los datos.

5. Ver detalles de la aclaración.
   5.1 Ver canal de levantamiento.
   5.2 Ver descripción de la aclaración.
   5.3 Indicar si procede la aclaración.
   5.4 Ver estado de la aclaración.

6. Agregar codificaciones.
   6.1 Seleccionar tipo
       * Quejas
       * Bonificación
       * Reenvío de kit
       * Comentario
   6.2 Seleccionar motivo
   6.3 Seleccionar detalle
   6.4 Ver área de origen y área de solución.
   6.5 Describir solución sugerida.

7. Ver codificaciones
   * Editar
   * Borrar
   * Tipo
   * Motivo
   * Detalle
   * Área Origen
   * Área Destino
   * Solución sugerida
   * Fecha de alta
   * Fecha de modificación

8. Ver datos de radicación
   * Número de radicación.
   * Fecha de solución.
   * Radicado por
   * Encargado actual
   * Registro de actividades.

9. Buscar casos.
   * Por número de caso (número de radicación)
   * Por estado
   * Por número de membresía.
   * Por fecha de inicio
   * Por fecha de fin
   * Por teléfono    
   9.1 Seleccionar caso    
       9.1.1 Ver tipo de usuario    
       9.1.2 Ver membresía    
       9.1.3 Ver detalle de aclaración    
       9.1.4 Ver codificaciones    
   9.2 Agregar respuesta a aclaración     
       9.2.1 Ver solución sugerida    
       9.2.2 Indicar si procede aclaración    
       9.2.3 Agregar descripción de la solución.    
       9.2.4 Agregar proveedor.    
       9.2.5 Indicar si genera orden de trabajo    
             9.2.5.1 Seleccionar orden de trabajo    
   9.3 Ver Consulta general de aclaraciones.    
        * Tipo de usuario
	* Canal de levantamiento
	* Estado de la Aclaración
	* Descripción ACL
	* Descripción cancelación
	* Comentario cliente
	* Negociación
	* Procede
	* No. aclaración
	* Fecha de solución
	* Usuario cierre
	* Atendió
	* Teléfono de contacto
	* Género
	* Rango de edad
	* Fecha de contacto
	* Correo de contacto    
     
### Acceso como supervisor    

	1. Agregar usuarios     
           1.1 Ingresar usuario     
           1.2 Ingresar contraseña     
           1.3 Confirmar contraseña     
           1.4 Ingresar correo electrónico    
           1.5 Seleccionar rol     
           1.6 Seleccionar área     
           1.7 Ingresar supervisor     
           1.8 Ingresar email de notificación     

	2. Reasignación de usuarios     
           2.1 Buscar caso     
           2.2 Ver caso    
                * Número de caso     
               * Ver número de membresía     
               * Ver fecha de alta     
               * Ver fecha de vencimiento     
               * Ver actividad     
               * Ver Des. Estado*     
               * Ver responsable     
               * Ver estado del caso     
            2.3 Agregar usuario     
            2.4 Agregar nombre     
            2.5 Seleccionar área      
         3. Reporte de aclaraciones     
            3.1 Ingresar fecha inicio     
            3.2 Ingresar fecha fin     
            3.3 Ver reporte    
                 * No. de aclaración    
                 * Tipo de usuario     
                * Membresía     
                * Teléfono    
                 * Programa de venta     
                * Agencia     
                * Producto     
                * Fecha de alta     
                * Fuente de levantamiento     
                * Tipo    
                 * Envío de kit     
                * Área de origen    
                 * Usuario alta    
                 * Fecha de asignación    
                 * Área de solución     
                * Estado     
                * Tipo de aclaración     
                * Motivo aclaración     
                * Detalle aclaración 

### Videoconferencia
Es un servicio ofrecido para brindar atención médica, urgencias y recomendaciones a usuarios registrados.

**Proceso del médico.**    

	1. Atender una llamada entrante    
            1.1 Ver datos del paciente    
                * Paciente    
                * Membresía     
               * Hora     
               * Edad     
               * Género     
               * Tipo de usuario     
           1.2 Iniciar videollamada    
                1.2.1 Ver datos personales del usuario     
                     * Nombre completo     
                     * Género    
                      * Edad * Teléfono      
                     * Tipo de llamada    
                      * Membresía     
                     * Programa de venta     
           1.3 Iniciar protocolo médico    
                1.3.1 Ver alertas médicas     
               1.3.2 Iniciar interrogatorio inicial     
               1.3.3 Descartar emergencia médica     
               1.3.4 Brindar recomendaciones médica     
                     1.3.4.1 Enviar receta al paciente    
                      1.3.4.2 Solicitar medicamentos a Farmaleal    
                      1.3.4.3 Confirmar pedido    
                      1.3.4.4 Enviar a dirección del cliente     
           1.4 Mostrar encuesta de satisfacción de servicio    

**Proceso del paciente**    

	1. Iniciar sesión     
           1.1 Iniciar como usuario VRIM/MH     
           1.2 Comprar el servicio de videoconferencia
	2. Ver indicadores de salud general
	3. Ver datos del usuario
	   * Nombre
	   * Género
	   * Edad
	4. Iniciar videoconferencia     
           4.1 Seleccionar especialidad    
            4.2 Indicar número en caso de emergencias

   
           
    
 
 


       


    




 



 











   
   
   
     
   


    
        
   