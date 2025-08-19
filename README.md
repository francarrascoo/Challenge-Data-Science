# 📊 Análisis de Churn – TelecomX

## 📌 Introducción
Este proyecto analiza la **evasión de clientes (churn)** en TelecomX con el fin de identificar patrones de cancelación y proponer estrategias de retención.

---

## 🛠️ Limpieza de Datos
- Importación desde JSON.  
- Normalización de columnas con `pandas.json_normalize`.  
- Conversión de tipos:  
  - Binarias (Yes/No → 0/1).  
  - Categóricas (género, contrato, método de pago).  
  - Numéricas (tenure, cargos).  
- Tratamiento de valores nulos y espacios en blanco.  

---

## 📈 Análisis Exploratorio
- **Churn total:** ~26% de los clientes.  
- **Tenure:** churners duran menos (18 meses vs. 37 meses).  
- **Cargos mensuales:** más altos en clientes que cancelan.  
- **Contratos:** mensual → mayor churn.  
- **Método de pago:** cheque electrónico → más evasión.  

---

## 🔎 Conclusiones
1. El churn ocurre sobre todo en clientes nuevos con cargos altos.  
2. Contratos largos y cargos moderados → clientes más fieles.  
3. Retener aporta más valor que captar nuevos clientes.  

---

## 💡 Recomendaciones
1. **Fidelizar en los primeros 12–18 meses.**  
2. **Ofrecer planes escalonados y flexibles.**  
3. **Implementar programas de lealtad.**  
4. **Monitorear clientes en riesgo con modelos predictivos.**  

---

## 🚀 Tecnologías
- Python, Pandas, NumPy, Seaborn, Matplotlib  

✍️ **Autora:** *Francisca Carrasco Lozano* · 
📅 **2025**
