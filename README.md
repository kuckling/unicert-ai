# UniCert.AI

**Del acta en PDF al certificado verificable con QR.**

## El problema

En la universidad, la emisión de certificaciones académicas se hace a mano: revisar actas, transcribir notas, emitir certificados uno por uno. Es un proceso lento y propenso a errores.

## La solución

UniCert.AI automatiza ese proceso: lee el acta, un revisor humano la verifica y el sistema emite el certificado en PDF con un código QR que cualquiera puede verificar.

### 1. Subir el acta

![Subir el acta](imagenes/01-subir-acta.png)

Se sube el acta en PDF y el sistema extrae los datos: estudiante, curso y notas.

### 2. Revisión humana

![Revisión humana](imagenes/02-revision-humana.png)

Un revisor verifica los datos extraídos y aprueba el acta. El sistema advierte; la persona decide.

### 3. Certificado en PDF con QR

![Certificado en PDF](imagenes/03-emision-qr.png)

Al aprobarse, se emite el certificado en PDF real, con número correlativo y código QR.

### 4. Verificación con QR

![Verificación con QR](imagenes/04-certificado-pdf.png)

Al escanear el código, cualquiera puede comprobar que el certificado es válido.

### 5. Usuarios y roles

![Usuarios y roles](imagenes/05-usuarios-roles.png)

Solo el administrador crea y gestiona usuarios: Administrador, Operador y Revisor, cada uno con sus permisos. Las contraseñas nunca se muestran.

## Base legal

Diseñado bajo la Ley de Firmas Electrónicas de Guatemala (Decreto 47-2008): integridad por hash, trazabilidad en bitácora y aprobación por un revisor identificado.

## Estado

Proyecto en desarrollo y pruebas. Es también mi tema de tesis.

## Autor

**Marlon Estuardo Alvarado Kuckling** — Ingeniero Industrial (UVEG, México), estudiante de último año de Derecho, Guatemala.

[LinkedIn](https://www.linkedin.com/in/marlon-alvarado-kuckling-311933201/)

---

El código fuente es privado.
