# Lab 1: Automatización de solicitudes de servicio y SLA

Programa en Python que valida, clasifica y prioriza solicitudes de servicio, y calcula si cumplen su acuerdo de nivel de servicio (SLA). El caso se basa en una empresa ficticia, TechServices LATAM.

## Qué hace

- Asigna el departamento y el SLA según el tipo de solicitud.
- Determina la prioridad de cada caso.
- Calcula el porcentaje de SLA consumido y el estado del caso.
- Indica qué compras requieren aprobación de Gerencia.
- Registra como errores las solicitudes inválidas o duplicadas, sin detener el resto.

## Categorías y SLA

| Tipo | Departamento | SLA |
| --- | --- | --- |
| `soporte` | Tecnología | 4 horas |
| `compra` | Proveeduría | 24 horas |
| `reclamo` | Servicio al cliente | 8 horas |
| `consulta` | Atención al cliente | 48 horas |

## Reglas de negocio

**Prioridad**

- **Crítica:** soporte que afecta a más de 20 usuarios.
- **Alta:** reclamos cuya descripción contiene la palabra "cobro".
- **Media:** los demás casos de soporte y reclamo, y todas las compras.
- **Baja:** consultas.

**Estado del SLA**

- **Incumplido:** las horas transcurridas superan el SLA.
- **Alerta preventiva:** se consumió al menos el 80 % del SLA, sin superarlo.
- **Dentro del plazo:** se consumió menos del 80 %.

**Aprobación de Gerencia:** compras de más de ₡500 000.

## Cómo ejecutarlo

Requiere Python 3. No necesita instalar librerías adicionales.

```
python "Lab 1.py"
```

Resultado con los datos de ejemplo:

```
Resumen:
procesadas: 2
errores: 0
SLA Incumplidos: 1
Alertas preventivas: 0
```

## Datos de entrada

Las solicitudes se definen en la lista `solicitudes`, dentro de `Lab 1.py`:

```python
{
    "id": 101,
    "tipo": "compra",
    "descripcion": "compra de 10 computadoras",
    "usuarios_afectados": 0,
    "horas_transcurridas": 12,
    "monto": 850000
}
```
