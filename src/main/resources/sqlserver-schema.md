### SQL Server 2022 — Esquema y datos iniciales

Este documento contiene el script T‑SQL para crear las tablas y los datos base necesarios en SQL Server 2022, junto con instrucciones para ejecutarlo en Docker y `sqlcmd`.

#### Requisitos
- Contenedor SQL Server 2022 en Docker:
  ```bash
  sudo docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Pruebas123*" -p 1433:1433 --name mssql -h mssql -d mcr.microsoft.com/mssql/server:2022-latest
  ```
  Nota: si tu shell expande `*`, usa comillas simples: `'Pruebas123*'`.

#### Crear base y esquema
Copia y ejecuta el siguiente script completo en SQL Server Management Studio (SSMS) o con `sqlcmd` dentro del contenedor.

```sql
/* Crear base de datos si no existe y usarla */
IF DB_ID(N'controlneg_rmx_db') IS NULL
BEGIN
    CREATE DATABASE controlneg_rmx_db;
END
GO

USE controlneg_rmx_db;
GO

/* =====================
   Tablas base
   ===================== */

-- sesion
IF OBJECT_ID(N'dbo.sesion', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.sesion (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        cookie VARCHAR(255) NULL,
        ultimo_ticket_id BIGINT NULL
    );
END
GO

-- ticket
IF OBJECT_ID(N'dbo.ticket', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.ticket (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        sesion_id BIGINT NULL,
        nombre VARCHAR(255) NULL,
        fecha_creacion DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
        CONSTRAINT fk_ticket_sesion FOREIGN KEY (sesion_id) REFERENCES dbo.sesion(id)
    );
END
GO

-- client
IF OBJECT_ID(N'dbo.client', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.client (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        nombre VARCHAR(255) NULL DEFAULT 'anonimo',
        telefono VARCHAR(50) NULL,
        documento VARCHAR(100) NULL
    );
END
GO

-- estado_recibos
IF OBJECT_ID(N'dbo.estado_recibos', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.estado_recibos (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        descripcion VARCHAR(255) NOT NULL,
        sigla VARCHAR(10) NULL
    );
END
GO

-- metodo_pago
IF OBJECT_ID(N'dbo.metodo_pago', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.metodo_pago (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        descripcion VARCHAR(255) NOT NULL,
        estado VARCHAR(50) NOT NULL,
        [file] VARCHAR(300) NULL,
        sigla VARCHAR(10) NOT NULL,
        color VARCHAR(20) NOT NULL
    );
END
GO

-- company
IF OBJECT_ID(N'dbo.company', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.company (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        name VARCHAR(255) NULL,
        description VARCHAR(MAX) NULL,
        email VARCHAR(255) NULL,
        telefono VARCHAR(50) NULL,
        contact_name VARCHAR(255) NULL
    );
END
GO

-- producto
IF OBJECT_ID(N'dbo.producto', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.producto (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        codigo_barras VARCHAR(100) NULL,
        nombre VARCHAR(255) NULL, -- en el script original luego lo dejaban NULL
        foto VARCHAR(300) NULL,
        precio DECIMAL(10, 2) NULL,
        precio_compra DECIMAL(10, 2) NOT NULL DEFAULT 0,
        activate INT NOT NULL DEFAULT 1
    );
END
GO

-- historial_producto
IF OBJECT_ID(N'dbo.historial_producto', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.historial_producto (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        producto_id BIGINT NULL,
        evento VARCHAR(100) NULL,
        precio DECIMAL(10, 2) NULL,
        fecha_creacion DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
        activo BIT NULL,
        CONSTRAINT fk_historial_producto__producto FOREIGN KEY (producto_id) REFERENCES dbo.producto(id)
    );
END
GO

-- recibo
IF OBJECT_ID(N'dbo.recibo', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.recibo (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        cliente_id BIGINT NOT NULL,
        fecha_creacion DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
        estado_id BIGINT NOT NULL,
        metodo_pago_id BIGINT NULL,
        sesion_id BIGINT NULL,
        total DECIMAL(10, 2) NOT NULL,
        CONSTRAINT fk_recibo_cliente FOREIGN KEY (cliente_id) REFERENCES dbo.client(id),
        CONSTRAINT fk_recibo_metodo_pago FOREIGN KEY (metodo_pago_id) REFERENCES dbo.metodo_pago(id)
        -- Nota: no se crea FK a estado_recibos, replicando el script que la eliminaba
    );
END
GO

-- recibo_detalle
IF OBJECT_ID(N'dbo.recibo_detalle', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.recibo_detalle (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        recibo_id BIGINT NOT NULL,
        producto_id BIGINT NOT NULL,
        cantidad INT NOT NULL,
        subtotal DECIMAL(10, 2) NOT NULL,
        CONSTRAINT fk_recibo_detalle_recibo FOREIGN KEY (recibo_id) REFERENCES dbo.recibo(id),
        CONSTRAINT fk_recibo_detalle_producto FOREIGN KEY (producto_id) REFERENCES dbo.producto(id)
    );
END
GO

-- ticket_recibo (sin FK a ticket, como en el script final)
IF OBJECT_ID(N'dbo.ticket_recibo', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.ticket_recibo (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        ticket_id BIGINT NOT NULL,
        recibo_id BIGINT NOT NULL,
        CONSTRAINT fk_ticket_recibo_recibo FOREIGN KEY (recibo_id) REFERENCES dbo.recibo(id),
        CONSTRAINT uk_ticket_recibo UNIQUE (ticket_id, recibo_id)
    );
END
GO

-- historial_recibo
IF OBJECT_ID(N'dbo.historial_recibo', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.historial_recibo (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        cliente_id BIGINT NOT NULL,
        fecha_creacion DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
        estado_id BIGINT NOT NULL,
        metodo_pago_id BIGINT NULL,
        sesion_id BIGINT NULL,
        total DECIMAL(10, 2) NOT NULL
    );
END
GO

-- historial_recibo_detalle
IF OBJECT_ID(N'dbo.historial_recibo_detalle', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.historial_recibo_detalle (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        recibo_id BIGINT NOT NULL, -- referencia a historial_recibo.id
        producto_id BIGINT NOT NULL,
        cantidad INT NOT NULL,
        subtotal DECIMAL(10, 2) NOT NULL,
        CONSTRAINT fk_hist_recibo_detalle_recibo FOREIGN KEY (recibo_id) REFERENCES dbo.historial_recibo(id)
    );
END
GO

-- flujo_dinero
IF OBJECT_ID(N'dbo.flujo_dinero', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.flujo_dinero (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        fecha DATE NOT NULL,
        tipo_id SMALLINT NOT NULL,
        total DECIMAL(10, 2) NOT NULL,
        user_id BIGINT NULL
    );
END
GO

-- edicion_recibo
IF OBJECT_ID(N'dbo.edicion_recibo', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.edicion_recibo (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        recibo_id BIGINT NULL,
        historial_recibo_id BIGINT NULL,
        cliente_id BIGINT NOT NULL,
        fecha_creacion DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
        estado_id BIGINT NOT NULL,
        metodo_pago_id BIGINT NULL,
        sesion_id BIGINT NULL,
        total DECIMAL(10, 2) NOT NULL
    );
END
GO

-- edicion_recibo_detalle
IF OBJECT_ID(N'dbo.edicion_recibo_detalle', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.edicion_recibo_detalle (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        edicion_id BIGINT NOT NULL,
        producto_id BIGINT NOT NULL,
        cantidad INT NOT NULL,
        subtotal DECIMAL(10, 2) NOT NULL,
        CONSTRAINT fk_recibo_edic_rec_detalle_recibo FOREIGN KEY (edicion_id) REFERENCES dbo.edicion_recibo(id)
    );
END
GO

-- ventas_tipo
IF OBJECT_ID(N'dbo.ventas_tipo', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.ventas_tipo (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        metodo_pago_id BIGINT NULL,
        fecha DATE NOT NULL,
        total DECIMAL(10, 2) NOT NULL
    );
END
GO

-- tipo_egreso
IF OBJECT_ID(N'dbo.tipo_egreso', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.tipo_egreso (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        descripcion VARCHAR(100) NOT NULL,
        sigla VARCHAR(10) NOT NULL
    );
END
GO

-- proveedor
IF OBJECT_ID(N'dbo.proveedor', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.proveedor (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        nombre VARCHAR(100) NOT NULL,
        telefono VARCHAR(12) NULL,
        correo VARCHAR(100) NULL
    );
END
GO

-- egresos
IF OBJECT_ID(N'dbo.egresos', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.egresos (
        id BIGINT IDENTITY(1,1) PRIMARY KEY,
        proveedor_id INT NULL,
        tipo_egreso_id BIGINT NOT NULL,
        edicion_recibo_id BIGINT NULL,
        fecha DATE NOT NULL,
        descripcion VARCHAR(100) NULL,
        total DECIMAL(10, 2) NOT NULL
    );
END
GO

/* =====================
   Datos iniciales
   ===================== */

-- estado_recibos
IF NOT EXISTS (SELECT 1 FROM dbo.estado_recibos)
BEGIN
    INSERT INTO dbo.estado_recibos (descripcion, sigla) VALUES
        ('pendiente pago','PP'),
        ('pagado','P'),
        ('anulado','AN'),
        ('edicion','ED');
END

-- metodo_pago
IF NOT EXISTS (SELECT 1 FROM dbo.metodo_pago)
BEGIN
    INSERT INTO dbo.metodo_pago (descripcion, estado, [file], sigla, color) VALUES
        ('Efectivo', 'activo', 'money.png', 'EF', '#28A745'),
        ('Bancolombia - QR', 'activo', 'qr-bancolombia.png', 'QR', '#0033A0'),
        ('Nequi', 'pendiente-desactivacion', 'nequi-logo.png', 'NEQUI', '#8A2BE2');
END

-- cliente anónimo por defecto
IF NOT EXISTS (SELECT 1 FROM dbo.client)
BEGIN
    INSERT INTO dbo.client (nombre, telefono, documento) VALUES
        ('ANONIMO', '', '1000000');
END

-- tipo_egreso
IF NOT EXISTS (SELECT 1 FROM dbo.tipo_egreso)
BEGIN
    INSERT INTO dbo.tipo_egreso (descripcion, sigla) VALUES
        ('Pago de proveedor o servicio','PPS'),
        ('Mantenimiento','M'),
        ('Impuesto','I'),
        ('DEVOLUCION RECIBO','DEV');
END
GO

#### Ejecutar con sqlcmd (opcional)
- Desde tu host:
  ```bash
  /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P 'Pruebas123*' -d controlneg_rmx_db -i script.sql
  ```
- Dentro del contenedor:
  ```bash
  sudo docker exec -it mssql /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P 'Pruebas123*' -Q "SELECT DB_NAME();"
  ```

#### Notas
- Si necesitas reiniciar el `IDENTITY` de una tabla después de borrar datos, usa:
  ```sql
  DBCC CHECKIDENT ('dbo.producto', RESEED, 0);
  ```
- El dialecto Hibernate configurado es `org.hibernate.dialect.SQLServerDialect` y la URL JDBC en la app apunta a `controlneg_rmx_db` en `localhost:1433`.