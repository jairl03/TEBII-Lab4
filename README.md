# TEBII-Lab4-Verificación del sistema de alarmas de un monitor de O₂ mediante simulación
En esta práctica se verificó, mediante simulación en LTspice, el sistema de alarmas de un monitor de oxígeno para máquina de anestesia. El modelo consta de una celda galvánica (10 mV a 21 % de FiO₂), un amplificador no inversor de ganancia 21 (Rf = 20 kΩ, Rg = 1 kΩ) y dos comparadores con umbrales de 0,30 V (FiO₂ baja, 30 %) y 1,091 V (alarma técnica, 109 %). El offset del grupo, Vos = −1,667 mV, se calculó a partir de los −35 mV medidos en TP2 en el banco con la entrada a tierra. Dicho offset desplazó TP2 en −35,0 mV en todo el rango, mientras que el banco superó a la teoría en +47 mV (21 %) y +137 mV (100 %), lo que revela además un error de ganancia. La FiO₂ de activación de la alarma varió de 61,49 % (Vos = −15 mV) a 23,70 % (+3 mV) y no se activó con +15 mV, en acuerdo con FiO₂,act = 30 − 2,1·Vos (mV), con diferencias menores a 0,05 puntos porcentuales. En el caso 95 de VitalDB, cuya FiO₂ real no baja de ~35 % en el mantenimiento, la alarma se activó de forma espuria con Vos = −15 mV (2 490,7 s) y −3 mV (1 586,2 s), pero no con el offset del grupo. Ante fallas del canal, las alarmas detectaron F1, F3 y F4; F2 pasó inadvertida y F5 solo se manifestó de forma incidental. Se concluye que un umbral fijo es sensible al offset y a la tensión de alimentación, y que se requieren calibración, referencia independiente de VCC e histéresis.

#Integrantes:
- Tito Fernandez, Dante Adrian           23190133
- Lázaro Canales, Jair Renato            23190377
-  Arroyo Ramos, Rosbeth Nayelhy         23190114
-  Sotomayor Villanueva Genny Solangch   23190393

