## ⚙️ Operaciones con Valores Faltantes

> "Aprender otro idioma no es solo aprender diferentes palabras para las mismas cosas, sino aprender otra forma de pensar sobre las cosas."

### 1. Python Estándar (`None`) 🐍

* **Comportamiento:**
    * `None` **no tiene definido operaciones** con valores numéricos o booleanos (arroja error).
    * Al comparar (`==`) o usar `is`, `None` arroja **`True`** (`None == None` y `None is None`).

---

### 2. NumPy (`NaN`) 🔢

* **Representación:** **`np.nan`** (*Not a Number*). Es de tipo **`float`**.
* **Comportamiento:**
    * **Operaciones:** Tiene definido operaciones con valores numéricos; cualquier cálculo con `np.nan` resulta en **`np.nan`** (ej., `5 + np.nan` $\rightarrow$ `np.nan`).
    * **Identidad (⚠️):** La comparación directa **`np.nan == np.nan`** devuelve **`False`**.
    * **Verificación:** Para buscar nulos, se debe usar **`np.isnan(valor)`**.

---

### 3. Pandas (Múltiples Representaciones) 🐼

* **Representaciones:** Existen varias maneras de representar los valores faltantes (`np.nan`, `<NA>`, `None`).

#### 🔍 Funciones para Buscar Valores Nulos

Ambas funciones son sinónimos:

* `nombre_df.isna()`
* `nombre_df.isnull()`
