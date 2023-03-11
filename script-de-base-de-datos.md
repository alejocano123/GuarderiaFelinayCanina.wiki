create database GuarderiaFelinayCanina;

Use GuarderiaFelinayCanina;

Create Table ClientePeludo
(
IdClientePeludo int Primary key,
Nombre Varchar(50),
Genero Varchar(50),
FechaDeNacimiento Date
 );
Create Table Propietario 
(
IdPropietario  int Primary Key,
Nombre Varchar(50),
Apellido Varchar(50),
telefono numeric (10)
 );
 Create Table Clasificacion
 (
 IdClasificacion Int Primary Key,
 Tamaño varchar(30),
 Raza Varchar (30),
 Tipo Varchar (50)
 );
Create Table TipoDeDocumento
(
IdTipoDeDocumento Int Primary key,
Geero varchar(20),
DNI Int,
Nacionalidad Varchar (30),
FechaDeNcimiento date
);
Create Table PlanesAfiliacion
(
IdPlanesAfiliacion Int Primary Key,
Nombre Varchar(20),
Condicion Varchar (20)
);
Create Table TiposDeAfiliacion
(
IdTiposDeAfiliacion Int Primary Key,
Diamante varchar(20),
Gold Varchar(20),
Silver Varchar(20),
Promociones Int 
);
Create Table Factura
(
IdFactura Int Primary Key,
Nombre Varchar(50),
Fecha Date,
Precio float
);
Create Table TipoPago
(
IdTipoPago Int Primary Key,
Nombre Varchar (50)

); 
Create Table Peluqueria
(
IdPeluqueria Int Primary Key,
cabello varchar(50),
nombre varchar(50)
);
Create Table MedicinaVeterinaria
(
IdMedicinaVeterinaria Int Primary Key,
Cirugia Varchar(30),
Fisoterapia Varchar (30),
Odontologia Varchar(30)
);
Create Table Transporte
(
IdTransporte Int Primary Key,
Carro Varchar(30),
Moto Varchar(30),
Camioneta Varchar(30)
);

