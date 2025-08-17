**Celda 41**
---
Por supuesto, aquí tienes el desglose **paso a paso** del código:

````python
df_norm[df_norm['Charges.Total'].isna()][['tenure', 'Charges.Total']]
````

### Paso a paso

1. **df_norm['Charges.Total'].isna()**
   - Esta parte genera una **serie booleana** (True/False) que indica si el valor en la columna `Charges.Total` es **NaN** (faltante) para cada fila del DataFrame.
   - Ejemplo:  
     ```
     0    False
     1    False
     2    True
     ...
     ```

2. **df_norm[ ... ]**
   - Usando la serie booleana anterior, **filtra** el DataFrame `df_norm` y selecciona **solo las filas** donde `Charges.Total` es NaN.
   - Resultado: un DataFrame con solo los registros donde falta el cargo total acumulado.

3. **[['tenure', 'Charges.Total']]**
   - De las filas filtradas, **selecciona únicamente** las columnas `tenure` (meses de permanencia) y `Charges.Total`.
   - Así, solo ves la información relevante para analizar por qué falta el dato.

---

### ¿Qué obtienes?

- Un DataFrame que **muestra solo los clientes** con `Charges.Total` faltante, junto con su tiempo de permanencia (`tenure`).
- Esto te ayuda a identificar si los valores faltantes en `Charges.Total` están relacionados con clientes nuevos (`tenure` = 0) u otra causa.

---
