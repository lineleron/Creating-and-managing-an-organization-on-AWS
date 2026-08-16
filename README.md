![Arquitectura AWS](docs/organization-aws.png)
# AWS Organizations — Creación y gestión de una organización en AWS

## Descripción

Este proyecto consiste en la creación y configuración de una **AWS Organization** utilizando el servicio **AWS Organizations**.

El objetivo principal es comprender cómo una organización puede administrar varias cuentas de AWS desde un punto centralizado, facilitando la gestión, la seguridad y la gobernanza de los diferentes entornos.

Durante el proyecto se trabajaron conceptos relacionados con:

* AWS Organizations.
* Cuenta de administración.
* Cuentas miembro.
* Gestión centralizada de cuentas.
* Gobernanza de recursos.
* Políticas y permisos.
* AWS Identity and Access Management (IAM).
* Usuarios, grupos, roles y políticas de IAM.

## Objetivo

El objetivo de este laboratorio es comprender cómo estructurar un entorno de múltiples cuentas en AWS y cómo aplicar mecanismos de control y seguridad para administrar el acceso a los recursos.

Una arquitectura basada en múltiples cuentas permite separar diferentes entornos o responsabilidades, por ejemplo:

```text
AWS Organization
│
├── Management Account
│
├── Production Account
│
├── Development Account
│
└── Testing Account
```

De esta forma, cada cuenta puede tener una finalidad específica, manteniendo una separación entre los diferentes entornos.

## AWS Organizations

AWS Organizations permite administrar varias cuentas de AWS desde una organización central.

En lugar de gestionar cada cuenta de forma completamente independiente, Organizations permite establecer una estructura jerárquica y aplicar determinadas configuraciones y políticas de manera centralizada.

Entre sus principales ventajas se encuentran:

* Administración centralizada de cuentas.
* Separación de entornos.
* Control y gobernanza.
* Aplicación de políticas.
* Gestión de costes y facturación de forma centralizada.
* Mayor control sobre los permisos y recursos.

## Creación de la organización

Durante el laboratorio se creó una organización utilizando AWS Organizations.

El proceso general fue:

1. Acceder a la consola de AWS.
2. Acceder al servicio **AWS Organizations**.
3. Crear la organización.
4. Identificar la cuenta de administración.
5. Crear o asociar cuentas miembro.
6. Comprobar la estructura de la organización.
7. Revisar las opciones de administración y gobernanza.

### Capturas

Las evidencias del proceso se encuentran en la carpeta `/screenshots`.

## Gestión de cuentas

Una de las principales funcionalidades de AWS Organizations es la posibilidad de gestionar varias cuentas desde una cuenta de administración.

Las cuentas pueden utilizarse para separar diferentes entornos, departamentos o cargas de trabajo.

Por ejemplo:

* **Producción:** recursos utilizados por las aplicaciones reales.
* **Desarrollo:** entorno utilizado durante el desarrollo.
* **Testing:** entorno destinado a pruebas.

Esta separación ayuda a reducir riesgos y facilita la administración del entorno cloud.

## AWS IAM

Otro de los servicios analizados durante este proyecto es **AWS Identity and Access Management (IAM)**.

IAM permite controlar quién puede acceder a los recursos de AWS y qué acciones puede realizar cada identidad.

Los principales elementos de IAM son:

### Usuarios

Representan identidades individuales que pueden acceder a AWS.

### Grupos

Permiten agrupar usuarios y asignar permisos de forma más sencilla.

### Roles

Permiten conceder permisos a una identidad o servicio sin necesidad de utilizar credenciales permanentes.

### Políticas

Son documentos que definen qué acciones están permitidas o denegadas sobre determinados recursos.

Un ejemplo conceptual sería:

```text
Usuario
   │
   └── Grupo
         │
         └── Política
               │
               └── Permisos sobre recursos AWS
```

## Organizations vs IAM

Aunque AWS Organizations e IAM están relacionados con la seguridad y administración, cumplen funciones diferentes.

**AWS Organizations** se centra principalmente en la administración y gobernanza de múltiples cuentas de AWS.

**IAM** se centra en controlar las identidades y los permisos dentro de AWS.

En un entorno empresarial ambos servicios pueden utilizarse conjuntamente para conseguir una administración más segura y organizada.

## Resultado del proyecto

Como resultado del laboratorio se obtuvo una organización de AWS capaz de gestionar diferentes cuentas desde un punto centralizado.

Además, se analizaron los conceptos fundamentales de IAM y su importancia para controlar el acceso a los recursos de AWS.

## Conclusiones

AWS Organizations es una herramienta fundamental para entornos empresariales que necesitan trabajar con múltiples cuentas de AWS.

La utilización de una estructura basada en varias cuentas permite separar responsabilidades y entornos, mientras que los mecanismos de gobernanza y permisos ayudan a mantener un entorno más seguro y controlado.

Por otro lado, IAM permite definir de forma granular quién puede acceder a los recursos y qué acciones puede realizar.

Este proyecto permitió comprender de forma práctica la relación entre **organización, cuentas, gobernanza e identidad dentro de AWS**.

## Tecnologías y servicios utilizados

* Amazon Web Services (AWS)
* AWS Organizations
* AWS IAM
* AWS Management Console

## Tipo de proyecto

**Laboratorio práctico / Documentación técnica**

Este repositorio no contiene código de aplicación. Su objetivo es documentar el proceso de creación y gestión de una organización en AWS mediante evidencias, explicaciones y capturas de pantalla.

