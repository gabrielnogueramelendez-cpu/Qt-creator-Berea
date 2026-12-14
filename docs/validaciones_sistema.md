# Validaciones del sistema

Lista maestra de validaciones de la aplicación Qt. Cada código (por ejemplo `CAJ-01`) aparece como comentario en el código fuente de `app/`.

```text
================================================================================
           LISTA MAESTRA DE VALIDACIONES DEL SISTEMA - EL BUFFET DE ALEJANDRO
           Proyecto Informático I - Sistema de Gestión de Buffet Escolar (Qt C++)
================================================================================

1. VALIDACIONES DE SEGURIDAD, AUTENTICACIÓN Y ROLES (RBAC)
--------------------------------------------------------------------------------
1.1. Login y Credenciales Dinámicas según Perfil:
     [SEG-01] Obligatoriedad de credenciales: Ni usuario ni contraseña pueden estar vacíos ni contener solo espacios.
     [SEG-02] Restricción estricta de longitud de contraseña: Mínimo 6 y máximo 12 caracteres/dígitos.
     [SEG-03] Sanitización de entrada: Limpieza automática de espacios (.trimmed()) en usuarios y contraseñas.
     [SEG-04] Prevención de inyección (SQL Injection / Caracteres de control): Exclusivamente caracteres seguros: regex ^[a-zA-Z0-9._%+-@]+$.
     [SEG-05] Control de intentos fallidos consecutivos: Límite estricto de 3 intentos fallidos; bloqueo y advertencia de seguridad.
     [SEG-06] Control de Registro Previo (Autenticación real): Ningún alumno puede ingresar si su usuario/DNI no fue registrado previamente en el sistema.
     [SEG-07] Coherencia estricta de Rol: Si las credenciales corresponden a un alumno, el sistema impide iniciar sesión seleccionando el rol "Personal", "Admin" o "Desarrollador", y viceversa.
     [SEG-08] Visibilidad de Contraseña (Ojito 👁️/🙈): Acción de alternancia segura para revelar y ocultar la contraseña mediante QAction dinámico.
     [SEG-09] Cierre de sesión seguro (Logout): Al salir, se destruye la sesión en memoria y se registra en la auditoría el evento de desconexión.

1.2. Autenticación Especializada de Personal del Buffet:
     [EMP-01] Identificación Institucional: Requiere Legajo oficial (ej. EMP-101, EMP-102) o nombre de usuario asignado por la escuela.
     [EMP-02] Bloqueo de Autoregistro: El personal no puede registrarse desde el formulario público de estudiantes; debe figurar en la nómina de empleados (Modelo Codd).
     [EMP-03] PIN de Seguridad de Turno: Requiere obligatoriamente un PIN numérico de 4 dígitos para habilitar la caja y mostrador.
     [EMP-04] Firma de Operaciones: Cada entrega o cancelación de pedido queda firmada con el Legajo y nombre del cajero en turno.

1.3. Autenticación Especializada de Desarrollador / Soporte Técnico:
     [DEV-01] Usuario de Ingeniería de Software: Requiere usuario del equipo técnico (ej. dev_berea, dev_root).
     [DEV-02] Token de Autorización Técnica (Dev Secret Key): Validación obligatoria de Token de Acceso (ej. DEV-BEREA-2026). Si el token no coincide, se deniega el acceso y se audita el intento.
     [DEV-03] Consola de Diagnóstico BDD: Acceso exclusivo a pruebas de Stored Procedures, verificación de conexión con MySQL (localhost:3306) y explorador del modelo de 20 tablas de Codd.

1.4. Registro de Alumnos:
     [REG-01] Validación de DNI: Exclusivamente numérico, longitud exacta de 7 a 8 dígitos (sin puntos ni letras).
     [REG-02] Validación de Nombre y Apellido: Letras, espacios y tildes, con un mínimo obligatorio de 2 caracteres cada uno.
     [REG-03] Correo Institucional Obligatorio: Terminación oficial obligatoria @bue.edu.ar (bloqueo total de dominios comerciales como gmail o hotmail).
     [REG-04] Curso y División válidos: Mínimo 2 caracteres (ej: "4° B", "5to 1ra").
     [REG-05] Unicidad de DNI y Correo: Impedir duplicados en el registro escolar.
     [REG-06] Robustez de Contraseña en Registro: Mínimo 6 y máximo 12 caracteres, con inclusión obligatoria de al menos un número.


2. VALIDACIONES DE NEGOCIO - CATÁLOGO, CARRITO Y MERIENDA ESCOLAR (ALUMNO)
--------------------------------------------------------------------------------
2.1. Selección y Carrito de Compras Interactivo (CarritoDialog):
     [NEG-01] Cantidad mínima de compra: Mínimo 1 unidad por producto.
     [NEG-02] Límite máximo escolar por ítem: Máximo 10 unidades por producto por pedido para evitar compras excesivas o errores en el recreo.
     [NEG-03] Control de Stock Disponible en Tiempo Real: No se puede añadir al carrito ni comprar más unidades que las disponibles en el inventario real.
     [NEG-04] Carrito no vacío para Checkout: Bloqueo del botón de pago si el carrito contiene 0 ítems o total $0.
     [NEG-05] Visualización y Gestión del Carrito: Tabla interactiva con ID, producto, precio unitario, cantidad y subtotal.
     [NEG-06] Modificación Segura de Cantidades: Permite ajustar la cantidad de cualquier producto del carrito validando los topes de stock y límites escolares.
     [NEG-07] Confirmación para Eliminar y Vaciar: Pregunta de confirmación antes de quitar un ítem o vaciar el carrito completo.


3. VALIDACIONES DE PAGO Y VERIFICACIÓN DE DATOS (PAGODIALOG)
--------------------------------------------------------------------------------
3.1. Verificación de Datos del Alumno:
     [PAG-01] Verificación obligatoria de DNI, Nombre y Curso antes de procesar el pago.
     [PAG-02] Horario de pedido y retiro (de un recreo para el siguiente):
              - De 06:00 a 07:45 (antes de entrar)  -> retira en el 1er Recreo TM (09:00 a 09:15 hs)
              - Durante el 1er Recreo TM            -> retira en el 2do Recreo TM (10:35 a 10:45 hs)
              - Durante el 2do Recreo TM            -> retira en el Almuerzo (12:05 a 13:30 hs)
              - Durante el Almuerzo                 -> retira en el 1er Recreo TT (14:50 a 15:00 hs)
              - Durante el 1er Recreo TT            -> retira en el 2do Recreo TT (16:20 a 16:30 hs)
              - Durante el 2do Recreo TT            -> retira en la Atención Post-Clases (17:50 a 20:00 hs)
              - En horario de clases la app se puede usar, pero no confirma pedidos.
              - A las 07:45 entran a clase: no hay retiro a esa hora.

3.2. Métodos de Pago y Reglas Financieras:
     [PAG-03] Efectivo en Mostrador:
              - Monto abonado obligatorio y numérico.
              - Validación estricta: Monto_Abonado >= Monto_Total.
              - Cálculo automático y en tiempo real del vuelto a entregar en caja.
     [PAG-04] Saldo de Cuenta Escolar Buffet:
              - Validación de saldo suficiente: Saldo_Disponible >= Monto_Total.
              - Bloqueo inmediato si el saldo es insuficiente; descuento automático si se confirma.
     [PAG-05] Mercado Pago / Transferencia Institucional:
              - Validación de formato de comprobante: exactamente 4 dígitos numéricos obligatorios.
     [PAG-06] Términos y Compromiso de Retiro: Checkbox obligatorio para asumir el compromiso de retiro escolar.
     [PAG-07] Emisión de Comprobante: Generación de código alfanumérico único de 5 caracteres (ej. 3C6MB).


4. VALIDACIONES DE MOSTRADOR Y COBRO (CAJERO)
--------------------------------------------------------------------------------
4.1. Búsqueda y Control de Retiros:
     [CAJ-01] Formato de Código: Máscara regex ^[A-Z0-9]{5}$ y conversión automática a mayúsculas.
     [CAJ-02] Existencia de Pedido: Verificación en la base de pedidos vivos del sistema.
     [CAJ-03] Prevención de Doble Entrega (Idempotencia): Bloqueo total si el pedido ya figura como ENTREGADO, informando qué cajero lo entregó y a qué hora.
     [CAJ-04] Bloqueo de Pedidos Anulados: Si el estado es CANCELADO, los botones de entrega quedan inhabilitados.
     [CAJ-05] Anulación Controlada: Cancelar un pedido exige ingresar un motivo justificado y reintegra el stock al inventario.
     [CAJ-06] Identificación del Personal: Cada entrega o cancelación queda firmada con el nombre del cajero en turno.


5. VALIDACIONES DE GESTIÓN DE INVENTARIO Y AUDITORÍA (ADMIN)
--------------------------------------------------------------------------------
5.1. Catálogo de Productos:
     [ADM-01] Nombre válido: Mínimo 3 caracteres, obligatorio.
     [ADM-02] Precio positivo estricto: Formato numérico decimal mayor a $0.
     [ADM-03] Stock entero no negativo: Valor entero >= 0.
     [ADM-04] Control de Nombres Duplicados: Impide registrar dos productos con el mismo nombre.
     [ADM-05] Edición y Guardado en Vivo: Validación de celdas modificadas antes de persistir en memoria.
     [ADM-06] Baja de Producto Protegida: Confirmación previa antes de eliminar cualquier ítem del catálogo.

5.2. Sistema de Auditoría en Tiempo Real:
     [LOG-01] Registro Automático e Inmutable: Registra fecha/hora, usuario, rol, tipo de acción y detalle técnico.
     [LOG-02] Trazabilidad Completa: Registra logins (exitosos y fallidos de alumnos, personal y desarrollador), registros, emisiones, cobros, cancelaciones y ajustes.


6. ARQUITECTURA DE DATOS PREPARADA PARA MYSQL (MODO DESARROLLADOR)
--------------------------------------------------------------------------------
6.1. Compatibilidad Relacional:
     [BDD-01] Parámetros Oficiales: localhost:3306, Base ElBuffetDeAlejandro, root y la clave configurada en app/basedatos.cpp.
     [BDD-02] Fallback Transparente: Si el servidor MySQL no está corriendo aún, el motor C++ en memoria responde con la misma estructura del esquema de Codd en 3FN sin caídas.
     [BDD-03] Testing de Stored Procedures: Módulo de verificación de SPs cumpliendo los 4 casos de prueba exigidos por la consigna escolar.
```
