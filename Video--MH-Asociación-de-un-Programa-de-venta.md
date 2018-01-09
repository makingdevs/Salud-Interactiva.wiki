[Demo del video](https://www.dropbox.com/s/zncufzdrai74sri/si-salud-capturaMH.mp4)  

**Asociación de un programa de venta**

1. **Configuración**   
Se muestran los siguientes campos:   
Id    
Programa de venta    
Canal de venta    
Canal de cobranza    
Producto    
Afiliación   
Edad máxima para venta   
Número máximo de beneficiarios    
Activo

2. **Plan de Finanzas**    
Se muestran los siguientes campos:   
Importe del cargo    
Frecuencia de cobro (mensual, bimestral, trimestral, semestral, anual, quincenal)=conectado a cobros

3. **Vigencia de la membresía**   
Se muestran los siguientes campos:   
Sin vigencia    
Meses   
Periodo   
Días

4. **Opciones cobro a tarjeta de crédito**   
Se muestran los siguientes campos:   
L2B (centro de pagos)- Ya no se utiliza
L2B (terminal punto de venta)
En teoria se debería administrar, para decidir en que motor de pago cobrar, por ejemplo:
OpenPay
Link to business
Banwire

5. **Cancelación**   
Se muestran los siguientes campos:    
Cancelación automática   
Semana de gracias   
Fecha

6. **Validación y auditoría**    
Se muestran los siguientes campos:     
Editar programa de venta (n) nombre del programa de venta    
Validación Son reglas    
Verificación anti duplicado    
Valida cobertura CP.   
Titular mayor de edad (RFC).   
Captura beneficiarios requerida (para que en el área de ventas, tiene la obligación de pedir un RFC).   
Validación supervisor requerida.   
Valida Lada CP.   
Genera número de membresías.   (para todos los canales, si no se activa en una carga masivo se le puede agregar el numero de membresía que se agrego anteriormente).   
Negocios. (ya no funciona).   
Valida cobertura de venta.  (se validan coberturas, en un tabla que debería alimentarse del SAR) 
Valida datos de tarjetas.   (no se utiliza)
Captura dirección alterna. (para efectos de envío).   
Cargo subsecuente (no tiene funcionalidad).   
Envío SMS (no tiene funcionalidad, se pretendía enviar una bienvenida).   
Envío email  (no tiene funcionalidad, se pretendía enviar una bienvenida).   
Referencia (no se utiliza en captura directiva, pero si para ventas corporativas, para separar la agrupación la producción)   
Habilitar colonia  (no se utiliza).   
Registro público de consumidores.   (para ventas masivas, se baja una base de datos de PROFECO, que son clientes que marcaron ahí para indicar que no le vendieran nada, entonces como negocio se tiene que bloquear a call center para que no llamen ahí, es un archivo que se baja al mes para depurar y actualizar, se le compra a PROFECO).   
Titular de la empresa. (no se utiliza).   
Tarjeta emboscada.   (no se utiliza)    
Valido para renovación (para ... proceso de Renovación)    
Habilitar captura cero. (para que puedan capturar solo por la app)
Triple A (ajustados, activos(no le puedo vender) y abanderados: a las que no se deben marcar, Telmex nos avisa)    
Valida cobertura de red.   
Valida correo o celular. (no tiene funcionalidad en masivos, se compro una herramienta que se conecta a captura y lo valida)   
Captura cuestionario médico. (teóricamente toda captura de forma masiva deben de ser contestadas) 

7. **Logística** (solo se activa cuando tienen insumos configurados)    
Genera orden de trabajo   
Se muestran los siguientes campos:    
Tipo de entrega (domicilio empresa, domicilio particular( de cada titular) o en medical home)    
Tipo de Impresión (individual o familiar:por usuario)     
Enviar dirección validata (proceso validata, normalización).   
RAT (proceso renovación automática de tarjetas).   

8. **Tipos de Auditoría Medical Home**.   
Se muestran los siguientes campos:    
Auditoría Requerida (todo por audio, callcenter)
Auditoría no obligatoria (estadística) (no se utiliza)    
Auditoria no requerida (si se utiliza)    
Auditoria Corporativa (no se utiliza).   
Se debería agregar Auditoria de venta directa

9. **Asignación de Procedencia** (se asocia la nota técnica con el origen, quién puede venderla)    

Para asignar una procedencia se asocia a un producto SAM ya que se utiliza una base de datos vieja llamada SAM, donde se genera la cobranza, sin embargo debe corregir y tener una sola base de datos.    

Se muestran los siguientes campos: 
Procedencia. (es igual a nuestro centro de costos).   
Agencia. (la agencia es igual a sucursal).   
Producto SAM.   

10. **Insumos** (A la nota técnica, se le asocian los insumos).   
Búsqueda.   
Se muestran los siguientes campos:    
ID, Insumo, Cantidad, NML, RAT, Activo.
Acción:    
Agregar   

11. **Beneficios** (decir que beneficios asociar) 
Búsqueda.  
ID, Beneficio, Agregar.   
Acción:    
Agregar   

12. **Forma de Pago** (no se utilizó)   
Se iba a proponer una forma de Pago