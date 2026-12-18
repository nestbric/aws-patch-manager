# Gestión de parches con AWS Systems Manager

Laboratorio guiado realizado durante mi formación en **AWS re/Start**. La documentación está redactada con mis palabras y se apoya en capturas de mi propia práctica.

**Objetivo:** actualizar seis instancias EC2 (tres Linux y tres Windows) y comprobar que todas cumplen la política de parches.

**Servicios:** AWS Systems Manager (Patch Manager, State Manager, Fleet Manager) y Amazon EC2. **Región:** Oregón (us-west-2).

## Flujo de trabajo

```mermaid
flowchart LR
    L["3 Linux · LinuxProd"] --> DB[Línea base predeterminada] --> P[Patch now]
    W["3 Windows · WindowsProd"] --> CB[WindowsServerSecurityUpdates] --> P
    P --> C[Informe de cumplimiento]
```

## Pasos

### 1. Revisar las instancias
Seis instancias `t2.micro` en ejecución, preparadas por el laboratorio y gestionables desde Systems Manager.

![Las seis instancias en ejecución](01-instancias.png)

### 2. Parchear Linux con la línea base predeterminada
Con **Patch now** (analizar e instalar, reiniciando si hace falta), seleccionando las instancias por la etiqueta `Patch Group = LinuxProd` y la línea base predeterminada de Amazon Linux 2.

### 3. Crear una línea base para Windows
`WindowsServerSecurityUpdates`, para actualizaciones de seguridad de Windows Server 2019.

| Severidad | Clasificación | Aprobación automática | Nivel de cumplimiento |
|---|---|---|---|
| Critical | SecurityUpdates | A los 3 días | Critical |
| Important | SecurityUpdates | A los 3 días | High |

![Reglas de la línea base](02-baseline.png)

### 4. Asociar el grupo de parches
La línea base queda vinculada al grupo `WindowsProd`, y las tres instancias Windows reciben la etiqueta `Patch Group = WindowsProd`.

![Grupo de parches asociado](03-patch-group.png)

### 5. Parchear Windows
Nuevo **Patch now** sobre `WindowsProd`. La asociación ejecutó el documento `AWS-RunPatchBaseline` y terminó correctamente en las 3 instancias.

![Ejecución correcta en State Manager](04-ejecucion.png)

## Resultados

Las 6 instancias quedaron en estado **Compliant**, sin parches pendientes ni fallidos.

![Detalle de cumplimiento por instancia](05-cumplimiento.png)

![Resumen de cumplimiento](06-panel.png)

En `Windows-1` constan 27 actualizaciones instaladas, 0 con errores y 0 pendientes.

![Parches instalados en Windows-1](07-parches.png)

## Qué aprendí

- Una línea base define qué parches se aprueban y cuándo; el grupo de parches decide a qué máquinas se aplica.
- Las etiquetas permiten actuar sobre varias instancias a la vez, sin elegirlas una a una.
- Lanzar el parcheo no basta: hay que comprobar el cumplimiento después.

## Mejoras posibles

- Programar el parcheo en una ventana de mantenimiento en lugar de lanzarlo a mano.
- Probar los parches en un grupo de pruebas antes de pasar a producción.
- Configurar avisos cuando una instancia deje de cumplir.
