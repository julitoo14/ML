# Cómo creé una IA con 60% de acierto que logró perder la mitad de mi dinero 📉

**Tags:** #machinelearning #python #finance #datascience #fail

## La Premisa
Como desarrollador Backend (Java) transicionando al mundo de la Ciencia de Datos, decidí empezar con el "Hola Mundo" de las finanzas: **Predecir si Bitcoin va a subir o bajar mañana.**

Mi objetivo no era hacerme rico (bueno, un poco sí), sino entender el flujo de trabajo real de un Ingeniero de ML: desde la ingeniería de datos en Linux hasta el despliegue del modelo.

Spoiler: Logré vencer al azar, pero el mercado me venció a mí.

## 1. El Entorno (Linux & Python)
Antes de predecir nada, necesité un entorno robusto. Usando **Arch Linux**, configuré un entorno aislado con Miniconda para no romper mi sistema base.

*(Aquí puedes poner una foto de tu terminal o setup si quieres)*

La herramienta elegida fue **Random Forest Classifier** de la librería `scikit-learn`. ¿Por qué? Porque a diferencia de una Red Neuronal "caja negra", los árboles de decisión me permiten ver *por qué* la IA toma decisiones.

## 2. El Primer Intento: La Moneda al Aire (50%)
Mi primera versión usaba medias móviles simples (`Media_2d`, `Media_7d`).
El resultado fue decepcionante:
* **Precisión:** 50%
* **Problema:** El modelo aprendió que Bitcoin sube a largo plazo, así que su estrategia era predecir siempre "1" (Subir).

## 3. Ingeniería de Features y Grid Search
Para salir del empate técnico, saqué la artillería pesada:
1.  **Indicadores Técnicos:** Usé la librería `ta` para calcular RSI, MACD y Bandas de Bollinger.
2.  **Grid Search:** Usé fuerza bruta computacional para probar 81 combinaciones de hiperparámetros (`n_estimators`, `max_depth`, etc.) y encontrar la configuración perfecta.

```python
# Un fragmento de mi Grid Search
param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [None, 10, 20],
    'min_samples_split': [20, 50, 100]
}
```
El resultado mejoró: 54% de precisión. Ya tenía ventaja matemática sobre el casino.

(Aquí inserta la imagen de tu terminal mostrando el 54% o los resultados del Grid Search)

## 4. El "Breakthrough" (60% de Precisión) 🚀
No contento con el 54%, decidí ampliar la ventana de prueba a 400 días para capturar diferentes regímenes de mercado. El modelo, alimentado con datos macroeconómicos (S&P 500) y técnicos, logró algo increíble:

*   **Precisión:** 60%
*   **Operaciones:** 68

Arriba: Al modelo le importaron mucho las Bandas de Bollinger y la correlación con el S&P 500.

Estadísticamente, un 60% de acierto en trading es el Santo Grial. Los fondos de inversión (Quants) matan por un 55%. Yo me sentía un genio.

Hasta que hice el Backtest.

## 5. El Valle de la Muerte 💀
Decidí simular: "¿Qué hubiera pasado si invertía 1.000 USD siguiendo a esta IA en los últimos 400 días?".

El resultado es este gráfico de terror:

*   **Línea Gris (Buy & Hold):** Si solo compraba Bitcoin y no hacía nada, ganaba un +33%.
*   **Línea Verde (Mi IA):** Siguiendo las señales del 60% de acierto, perdí el 51.33% de mi capital.

### Conclusión: ¿Por qué falló?
Descubrí una lección valiosa que no te enseñan en los cursos: La Precisión (Accuracy) no es lo mismo que la Rentabilidad.

Mi IA tenía un problema de magnitud:

*   **Aciertos:** Ganaba muchas veces (60%), pero eran subidas pequeñas (+0.5%, +1%).
*   **Fallos:** Se equivocaba pocas veces (40%), pero cuando fallaba, eran caídas catastróficas (-5%, -10%).

Es como un boxeador que conecta muchos golpes débiles pero tiene mandíbula de cristal: un solo golpe fuerte lo noquea.

Siguientes pasos: Para la v2.0, no necesito mejorar la precisión. Necesito implementar Gestión de Riesgo (Stop Loss). La IA debe aprender a vender rápido cuando se equivoca.

Pero esa será historia para otro post.

Escrito por Julian, documentando mi viaje de Desarrollo Web a Machine Learning.
