[Demo del video](https://www.dropbox.com/s/zncufzdrai74sri/si-salud-capturaMH.mp4)

**Sistema de Captura de Ventas**

Iniciar sesión:    
Usuario   
Clave ( a los 30 días la clave cambia y notifica)   

Ingresar a "Captura"  

1. **Procedencia de Venta**  
Se muestran los siguientes campos:  
Procedencia (se habilita)   
Agencia (se habilita)   
Vendedor (se habilita)   

2. **Datos personales** (datos obligatorios del cliente)   
Se muestran los siguientes campos:    
Nombre   
Apellido Paterno    
Apellido Materno   
Género      
Fecha de nacimiento

3. **Contacto versión 1.1** (venta 1 a 1)   
Se muestra el siguiente campo:  
Correo electrónico    
Acciones:    
Guardar (se hace una validación del correo electrónico con otra herramienta)

Se genera el folio de la venta  

4. **Teléfonos**   
Se muestran los siguientes campos:    
Uso (particular, ... no se ven más)   
Tipo (fijo,  ... no se ven más)  
Extensión   
Agregar   
Texto ("no cuenta con teléfono)   
Acciones:
Guardar/Siguiente    

(Etiquetar audio:    
43 + aaaammdd + 10digitostelefono + n si es nuevo   
22 + aaaammdd + 10digitostelefono + n si es nuevo)

5. **Dirección del cliente**   
Se muestran los siguientes campos: 
Calle   
No. exterior  
No. interior   
Entre calle   
y Calle   
Referencia   
Estado   
Municipio/Delegación    
Colonia   
Código postal (anexo Catálogos)   
Requiere factura (proceso factura, abre el campo de Datos Fiscales)   

(5.5 **Datos fiscales**   
Se muestran los siguiente campos:
Copiar Dir, Cliente.   
RFC   
Calle   
No exterior   
No interior   
Estado   
Municipio/Delegación    
Colonia   
Código postal   
Correo electrónico)

Acción:
Guardar

6. **Producto Tarjeta habientes 1**   
Se muestran los siguientes campos:    
Nombre   
Apellido paterno   
Apellido materno  
Genero   
Fecha de nacimiento  
Nombre en Tarjeta   
Programa de venta (seleccionar una campaña)  
Titular Req. tarjeta (al seleccionar "Titular requiere tarjeta" se llenan todos los campos anteriores)   
Correo electrónico     
Directorio

7. **Datos de Beneficiario del Seguro**  
Se muestran los siguientes campos:  
Nombre  
Apellido paterno   
Apellido materno  
Genero   
Parentesco   
Fecha de nacimiento

8. **Productos-Tarjeta habiente2 Sin Seguro**   
Se muestran los siguientes campos:  
Nombre  
Apellido paterno   
Apellido materno  
Genero      
Fecha de nacimiento   
Nombre en tarjeta   

Querían simplificar este proceso

Acción:    
Agregar (al seleccionarlo aparecen los tarjeta habientes)

9. **Tarjeta habientes**
Muestra una tabla con los siguientes campos:   
Membresía, tarjeta habiente, campañas, editar, borrar 
Acciones:   
Anterior / Siguiente

10. **Dirección de Entrega**
Se muestran los siguientes campos:    
Entrega en (cliente o alterno cliente) (Si se selecciona cliente, los campos se llenan automáticamente, de escoger alterno cliente, se deberán llenar los siguientes campos)    
Calle
No. exterior  
No. interior   
Entre calle   
y Calle   
Referencia   
Estado   
Municipio/Delegación    
Colonia   
Código postal (anexo Catálogos)   

Acciones:   
Anterior / Guardar.   
De seleccionar Guardar, te pide validar la venta.    
Acción:    
Validar venta

En este momento los chicos llaman a su validado correspondiente y él es quien continúa con la siguiente pantalla:

11. **Validación de Venta**    
Se muestran los siguientes campos habilitados:    
Procedencia
Agencia   
Vendedor  

12. **Datos Cliente**   
Se muestran los siguientes campos:
Nombre del Cliente (Indica el nombre del cliente)     
Dirección de entrega (Indica si es a cliente o alterno cliente)   
Requiere factura (Indica si el cliente requiere factura).   

13. **Tarjeta habientes**
Se muestra la tabla de los tarjeta habientes, con la información siguiente:    
Membresía, Tarjeta habiente, Campañas, Precio   
Total de venta (Indica el total de la venta)

Acciones:    
Anterior/ Forma de pago

De seleccionar Forma de Pago, continua la siguiente interfaz:    

14. **Forma de Pago**
El sistema ya sabe cuando cobrar, el vendedor ya no debe ingresar el total de la venta.    
Visa/MC o American Express   
Tipo tarjeta (Crédito o Débito)   
Banco (Lista de bancos)   
Titular   
Número de tarjeta   
Fecha expiración (mes, año)   
Dígitos de seguridad.   

Acciones:   
Aplicar pago / cancelar   
De "Aplicar pago" aparece una confirmación:    
¿Deseas confirmar pago?    
Acciones:     
Confirmar pago / cancelar

De "confirmar pago", nos regresa los resultados:    
Cobro aprobado/cancelado.   

15. **Resultado**:  
Núm. Autorización:    
Tipo de tarjeta: (débito/crédito)   
Nombre del titular:    
Núm. de tarjeta:   
Vencimiento:    
Monto: (MXN)   
Fecha de Operación: (aaaammdd HR)   
Membresía:   
Membresía sin Seguro:

No se guardan datos de las tarjetas en base de datos, ya que se utilizan aplicaciones las cuales sólo devuelven los resultados.