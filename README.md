[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?host=matlab.mathworks.com&repo=open/github&project=/MATLAB Drive/Proyecto/ValadezM26210087.mlx)
\documentclass[11pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[spanish]{babel}
\usepackage{lmodern}
\usepackage[a4paper, margin=2.2cm]{geometry}
\usepackage{enumitem}
\setlist[itemize]{label=-}
\usepackage{amsmath}
\usepackage{booktabs}
\usepackage{tabularx}
\usepackage{hyperref}

\title{\textbf{Análisis e Interpretación de un Modelo Matemático Obtenido mediante Regresión Simbólica}}
\author{Maestría en Ciencias de la Ingeniería -- Modelado Matemático}
\date{}

\begin{document}

\maketitle

\section{Descripción del sistema biológico y variables de estado}

El sistema corresponde a un cultivo o proceso fermentativo con una \textbf{cepa de bacterias ácido lácticas (BAL)}, microorganismos Gram-positivos, microaerófilos o anaerobios facultativos que metabolizan carbohidratos (como glucosa o lactosa) principalmente mediante fermentación homoláctica o heteroláctica, produciendo \textbf{ácido láctico} como metabolito principal. En un sistema cerrado tipo lote (\emph{batch}), el crecimiento microbiano depende de la disponibilidad de sustrato y se ve condicionado por la acumulación de ácidos orgánicos y el descenso del pH del medio.

Las variables de estado y la variable independiente se definen como sigue:
\begin{itemize}
    \item $x(t)$ \textbf{(Población bacteriana):} concentración celular viable en el instante $t$, medida en unidades formadoras de colonias por mililitro ($\mathrm{UFC/mL}$); en los datos graficados presenta escala normalizada en $[0, 1]$.
    \item $y(t)$ \textbf{(Alimento / sustrato limitante):} concentración molar de fuente de carbono o nutriente disponible en el medio en el instante $t$, medida en moles por litro ($\mathrm{mol/L}$); en las gráficas parte de $y(0) = 1$.
    \item $z(t)$ \textbf{(Cantidad de ácido láctico):} concentración molar acumulada de ácido láctico en el sistema en el instante $t$, medida en moles por litro ($\mathrm{mol/L}$); en los datos oscila en el rango $[0, 1]$.
    \item $t$ \textbf{(Tiempo):} variable independiente temporal medida en horas ($\mathrm{h}$), observada en el intervalo $[0, 25]$.
\end{itemize}

En términos biológicos establecidos, las BAL consumen sustrato para crecer y generar ácido láctico, mientras que el exceso de ácido láctico suele ejercer inhibición metabólica o de crecimiento. En cambio, las interacciones no lineales de alto orden que aparecen en el modelo obtenido por regresión simbólica (Eureqa) constituyen \textbf{hipótesis fenomenológicas o computacionales} sujetas a evaluación crítica, no mecanismos fisiológicos probados \emph{a priori}.

\section{Formulación matemática del modelo}

El sistema de ecuaciones diferenciales ordinarias (EDO) identificado mediante Eureqa, con condición inicial $(x(0), y(0), z(0)) = (0.137138,\; 1,\; 0.0416895)$ y parámetros estimados $a_1 = 0.063594$, $b_1 = 0.42168$, $a_2 = 0.7369$, $a_3 = 0.56163$, $b_3 = 0.57036$ y $c_3 = 1.1949$, se expresa como:

\begin{align}
    \frac{dx}{dt} &= a_1 x y + b_1 x y z \\
    \frac{dy}{dt} &= -a_2 x y z \\
    \frac{dz}{dt} &= a_3 z - b_3 z^2 - c_3 x z y^2
\end{align}

\begin{itemize}
    \item \textbf{Ecuación para $x(t)$:} describe la tasa de cambio de la población bacteriana. Consta de dos términos positivos aditivos para $x, y, z > 0$: $a_1 x y$ (interacción bilineal de primer orden entre población y sustrato) y $b_1 x y z$ (interacción trilineal entre población, sustrato y ácido láctico). Ambos aumentan $\frac{dx}{dt}$ cuando las variables involucradas son positivas, con mayor peso numérico de $b_1$ que de $a_1$.
    \item \textbf{Ecuación para $y(t)$:} describe la tasa de cambio del alimento. Posee un único término $-a_2 x y z$, con signo negativo para $x, y, z > 0$, lo que implica decremento monótono de $y(t)$ mientras existan simultáneamente biomasa, sustrato y ácido láctico; si $z = 0$, $x = 0$ o $y = 0$, la tasa se anula.
    \item \textbf{Ecuación para $z(t)$:} describe la tasa de cambio de la cantidad de ácido láctico. Se descompone en tres términos: $a_3 z$ (crecimiento lineal proporcional a $z$), $-b_3 z^2$ (término cuadrático negativo de autorregulación o saturación en $z$) y $-c_3 x z y^2$ (término negativo de orden cúbico en el producto de $x$, $z$ y $y^2$, con el mayor coeficiente del sistema, $c_3 = 1.1949$).
\end{itemize}

\section{Interpretación matemática y biológica de las ecuaciones}

\textbf{Ecuación de la población $\frac{dx}{dt} = a_1 x y + b_1 x y z$:} el término $a_1 x y$ admite una \textbf{interpretación fenomenológica} cercana a la ley de acción de masas para el encuentro entre bacterias y sustrato, aunque sin saturación tipo Monod explícita. Por su parte, el término $b_1 x y z$ sugiere que la presencia de ácido láctico potencia la tasa de cambio poblacional junto con el alimento; dado que en fermentaciones lácticas el ácido suele inhibir en lugar de estimular el crecimiento, este término tiene una \textbf{interpretación estrictamente hipotética o fenomenológica} derivada del ajuste simbólico, y no representa un mecanismo fisiológico generalizado de estimulación por ácido láctico.

\textbf{Ecuación del alimento $\frac{dy}{dt} = -a_2 x y z$:} su estructura expresa una disminución del sustrato mediada por el producto de $x$, $y$ y $z$. Aunque el consumo de sustrato por la biomasa es un proceso \textbf{mecanístico} fundamental, la inclusión del factor $z$ como multiplicador necesario para que ocurra el consumo ($y$ no decrece si $z = 0$) es \textbf{fenomenológica/hipotética} y resulta atípica frente al consumo directo clásico proporcional a $x \cdot y$ o a la tasa de crecimiento.

\textbf{Ecuación del ácido láctico $\frac{dz}{dt} = a_3 z - b_3 z^2 - c_3 x z y^2$:} los términos $a_3 z - b_3 z^2$ tienen forma logística en $z$, lo que puede leerse de manera \textbf{fenomenológica} como una dinámica autocatalítica o de acumulación acotada en $z$. Sin embargo, hacer $\frac{dz}{dt}$ proporcional a $z$ implica que sin ácido láctico inicial ($z = 0$) no se generaría ácido láctico, lo cual contradice la producción directa asociada al metabolismo bacteriano de sustrato; además, el término $-c_3 x z y^2$ resta ácido láctico en presencia de alimento abundante ($y^2$) y biomasa, careciendo de un \textbf{mecanismo bioquímico claro} de consumo o desaparición de ácido láctico en este contexto.

\section{Identificación, denominación e interpretación de parámetros}

Considerando $[X] = \mathrm{UFC/mL}$ para la población bacteriana, $[Y] = \mathrm{mol/L}$ para el alimento, $[Z] = \mathrm{mol/L}$ para el ácido láctico y $[T] = \mathrm{h}$ para el tiempo, las unidades de cada parámetro se determinan por homogeneidad dimensional en el Cuadro~\ref{tab:parametros}.

\begin{table}[h!]
\centering
\caption{Identificación, valores estimados, función matemática e interpretación de los parámetros del modelo.}
\label{tab:parametros}
\small
\begin{tabularx}{\textwidth}{@{} l l >{\raggedright\arraybackslash}p{2.3cm} >{\raggedright\arraybackslash}p{2.2cm} >{\raggedright\arraybackslash}X >{\raggedright\arraybackslash}p{2.5cm} @{}}
\toprule
\textbf{Parám.} & \textbf{Valor} & \textbf{Nombre propuesto} & \textbf{Función matemática} & \textbf{Interpretación biológica} & \textbf{Unidades} \\
\midrule
$a_1$ & $0.063594$ & Coeficiente bilineal población-sustrato & Multiplica a $xy$ en $\frac{dx}{dt}$ & Fenomenológica: pondera el aporte conjunto de población y sustrato al cambio de $x$ & $\mathrm{L \cdot mol^{-1} \cdot h^{-1}}$ \\
\addlinespace
$b_1$ & $0.42168$ & Coeficiente trilineal de interacción en $x$ & Multiplica a $xyz$ en $\frac{dx}{dt}$ & Hipotética: sugiere modulación conjunta por sustrato y ácido láctico sobre $\frac{dx}{dt}$ & $\mathrm{L^2 \cdot mol^{-2} \cdot h^{-1}}$ \\
\addlinespace
$a_2$ & $0.7369$ & Coeficiente de decremento de sustrato & Multiplica a $-xyz$ en $\frac{dy}{dt}$ & Fenomenológica: regula la rapidez de caída de $y$ condicionada por $x$, $y$ y $z$ & $\mathrm{mL \cdot UFC^{-1} \cdot L \cdot mol^{-1} \cdot h^{-1}}$ \\
\addlinespace
$a_3$ & $0.56163$ & Tasa lineal de variación de ácido láctico & Multiplica a $z$ en $\frac{dz}{dt}$ & Fenomenológica: rige el crecimiento lineal inicial de $z$ respecto a sí mismo & $\mathrm{h^{-1}}$ \\
\addlinespace
$b_3$ & $0.57036$ & Coeficiente cuadrático limitante en $z$ & Multiplica a $-z^2$ en $\frac{dz}{dt}$ & Fenomenológica: modera el crecimiento de $z$ a niveles altos de $z$ & $\mathrm{L \cdot mol^{-1} \cdot h^{-1}}$ \\
\addlinespace
$c_3$ & $1.1949$ & Coeficiente cúbico de reducción en $z$ & Multiplica a $-xzy^2$ en $\frac{dz}{dt}$ & Hipotética (sin mecanismo claro): reduce $\frac{dz}{dt}$ cuando $x$, $z$ y $y^2$ son positivos & $\mathrm{mL \cdot UFC^{-1} \cdot L^2 \cdot mol^{-2} \cdot h^{-1}}$ \\
\bottomrule
\end{tabularx}
\end{table}

Todos los parámetros estimados son positivos. En $\frac{dx}{dt}$, $a_1 > 0$ y $b_1 > 0$ hacen que ambos términos incrementen $\frac{dx}{dt}$ para $x, y, z > 0$, siendo $b_1$ aproximadamente $6.6$ veces mayor que $a_1$. En $\frac{dy}{dt}$, $a_2 > 0$ con signo negativo garantiza decrecimiento de $y$ cuando $x, y, z > 0$. En $\frac{dz}{dt}$, $a_3 > 0$ impulsa el aumento de $z$, mientras que $b_3 > 0$ y $c_3 > 0$ actúan con signo negativo, destacando $c_3 = 1.1949$ como el parámetro de mayor magnitud numérica del modelo.

\section{Análisis de consistencia matemática y plausibilidad biológica}

\begin{itemize}
    \item \textbf{Consistencia dimensional:} para que cada ecuación sea dimensionalmente homogénea, todos los términos de $\frac{dx}{dt}$ deben tener unidades $\mathrm{UFC \cdot mL^{-1} \cdot h^{-1}}$, los de $\frac{dy}{dt}$ unidades $\mathrm{mol \cdot L^{-1} \cdot h^{-1}}$ y los de $\frac{dz}{dt}$ unidades $\mathrm{mol \cdot L^{-1} \cdot h^{-1}}$. Al asignar las unidades del Cuadro~\ref{tab:parametros}, cada sumando iguala las unidades de su respectiva derivada (por ejemplo, en $\frac{dx}{dt}$, $(\mathrm{L \cdot mol^{-1} \cdot h^{-1}})(\mathrm{UFC \cdot mL^{-1}})(\mathrm{mol \cdot L^{-1}}) = \mathrm{UFC \cdot mL^{-1} \cdot h^{-1}}$ y $(\mathrm{L^2 \cdot mol^{-2} \cdot h^{-1}})(\mathrm{UFC \cdot mL^{-1}})(\mathrm{mol \cdot L^{-1}})^2 = \mathrm{UFC \cdot mL^{-1} \cdot h^{-1}}$).
    \item \textbf{Consistencia de signos:} para $x, y, z > 0$, $\frac{dx}{dt}$ tiene dos términos positivos; $\frac{dy}{dt}$ tiene un término negativo; y $\frac{dz}{dt}$ combina un término positivo ($a_3 z$) con dos términos negativos ($-b_3 z^2$ y $-c_3 x z y^2$).
    \item \textbf{No negatividad:} en la estructura del sistema, el término $-a_2 x y z$ se anula cuando $y = 0$, y los términos en $\frac{dz}{dt}$ contienen el factor común $z$, anulándose cuando $z = 0$; sin embargo, una verificación rigurosa de invarianza del octante no negativo requeriría comprobar el comportamiento en toda la frontera del dominio y para condiciones iniciales arbitrarias, lo cual no se demuestra formalmente aquí. Tampoco se establecen \emph{a priori} acotamiento global, estabilidad ni equilibrios sin un análisis formal adicional.
    \item \textbf{Plausibilidad biológica e interacciones:} el modelo presenta acoplamientos no lineales entre las tres variables, pero muestra incongruencias biológicas relevantes: (i) si $z(0) = 0$, $\frac{dz}{dt}$ partiría de cero en lugar de reflejar producción activa desde el consumo de alimento; (ii) el término $-c_3 x z y^2$ reduce la tasa de cambio de $z$ en presencia de sustrato abundante, sin justificación metabólica clara; y (iii) el término $b_1 x y z$ sugiere un efecto positivo de $z$ sobre $\frac{dx}{dt}$ que debe tratarse con cautela frente a la inhibición ácida habitual en BAL.
\end{itemize}

\section{Relación cualitativa entre el modelo y los datos}

La inspección visual de las gráficas discretas en $t \in [0, 25]$ muestra tres comportamientos principales:
\begin{itemize}
    \item $x(t)$: inicia cerca de $0.14$, crece de forma suave y sigmoidal ---con pendiente creciente en etapas intermedias y desaceleración gradual hacia el final--- estabilizándose cerca de $1.0$ sin fluctuaciones visibles.
    \item $y(t)$: comienza en $1.0$, permanece casi plana o con caída leve al inicio, presenta una pendiente negativa pronunciada en la región media ($t \approx 6$ a $16$) y desciende asintóticamente hacia $0$ sin rebotes.
    \item $z(t)$: parte cerca de $0.04$, crece de manera progresiva con una fase de mayor pendiente intermedia y tiende a estabilizarse cerca de $0.97\text{--}1.0$ hacia $t = 24\text{--}25$.
\end{itemize}

Cualitativamente, el decrecimiento de $y(t)$ coincide con el signo negativo de $-a_2 x y z$ cuando $x, y, z > 0$, y el crecimiento inicial e intermedio de $x(t)$ y $z(t)$ es compatible con términos positivos como $a_1 x y + b_1 x y z$ y $a_3 z$, moderándose hacia el final a medida que $y(t) \to 0$ anula los términos que contienen a $y$. No obstante, los puntos graficados son \textbf{observaciones discretas} y no trayectorias continuas simuladas del modelo; sin ejecutar la integración numérica ni calcular métricas de ajuste, no puede afirmarse que el modelo reproduzca fielmente los datos ni atribuir causalidad biológica a sus términos.

\section{Limitaciones y conclusiones}

La regresión simbólica con Eureqa busca expresiones algebraicas compactas que se ajusten a los datos, lo que conlleva limitaciones importantes: distintas estructuras matemáticas pueden ajustar un mismo conjunto de observaciones, un buen ajuste empírico no implica validez mecanística ni causalidad biológica, y los parámetros estimados son ajustes numéricos sujetos a sobreajuste o sensibilidad al ruido. Es indispensable distinguir entre \textbf{ajuste de datos} (capacidad descriptiva sobre las muestras), \textbf{interpretación biológica} (coherencia con procesos reales) y \textbf{validación del modelo} (verificación independiente frente a datos no usados en el ajuste y pruebas de perturbación).

Para fortalecer el análisis se requieren: (1) verificar los factores de escala o normalización entre las mediciones experimentales en $\mathrm{UFC/mL}$ y $\mathrm{mol/L}$ y los datos adimensionalizados en $[0,1]$; (2) realizar la integración numérica del sistema y comparar con datos experimentales adicionales (por ejemplo, distintas concentraciones iniciales de sustrato o mediciones de pH y lactato); y (3) efectuar un análisis matemático de positividad, puntos de equilibrio y estabilidad local.

En conclusión, el sistema obtenido por Eureqa ofrece una representación fenomenológica compacta de las tendencias observadas en $x(t)$, $y(t)$ y $z(t)$, pero contiene términos de alto orden e interacciones cuya plausibilidad biológica es limitada y debe contrastarse rigurosamente antes de emplearse como modelo predictivo del sistema.

\section{Referencias bibliográficas}

\begin{itemize}
    \item Edelstein-Keshet, L. (2005). \emph{Mathematical Models in Biology}. Society for Industrial and Applied Mathematics (SIAM). \url{https://doi.org/10.1137/1.9780898719147}
    \item Luedeking, R., \& Piret, E. L. (1959). A kinetic study of the lactic acid fermentation. Batch process at controlled pH. \emph{Journal of Biochemical and Microbiological Technology and Engineering}, 1(4), 393--412. \url{https://doi.org/10.1002/jbmte.390010406}
    \item Monod, J. (1949). The growth of bacterial cultures. \emph{Annual Review of Microbiology}, 3(1), 371--394. \url{https://doi.org/10.1146/annurev.mi.03.100149.002103}
    \item Murray, J. D. (2002). \emph{Mathematical Biology I: An Introduction} (3rd ed.). Springer. \url{https://doi.org/10.1007/b98868}
\end{itemize}

\end{document}
