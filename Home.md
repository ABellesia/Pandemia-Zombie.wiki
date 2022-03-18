# Simulación de una epidemia Zombie
## Tabla de contendo
- [Información general ](#informacion-general)- [Información previa](#indormacion-previa)
  - [Modelo SIR](#modelo-sir)
  - [Modelo con infección latente (SIRZ)](#modelo-con-infección-latente)
  - [Modelo con cuarentena](#modelo-con-cuarentena)
  - [Modelo con tratamiento](#modelo-con-tratamiento)
- [Implementación](#implementacion)
  - [Librerías necesarias para la implementación](#librerias-necesarias-para-la-implementacion)
  - [Códigos base para los modelos](#codigos-base-para-los-modelos)
  - [Simulaciones](#simulaciones)
- [Conclusiones y resulatados ](#conclusiones-y-resultados)
- [Autores](#autores)

## Información general
Este proyecto busca mostrar el cambio en la demografía y el comportamiento de la población en el caso de que se diera una epidemia zombie. Los resultados obtenidos en este proyecto se mostrarán como gráficas o como animaciones dentro de un archivo .py.

## Información previa
Los diferentes modelos utilizados y representados pueden encontrarse en los siguientes documentos:
- **Philip Munz, Ioan Hudea, Joe Imad, Robert J. Smith?** *WHEN ZOMBIES ATTACK!: MATHEMATICAL MODELLING OF AN OUTBREAK OF ZOMBIE INFECTION* In: **Infectious Disease Modelling Research Progress** `2009 Nova Science Publishers`
- [Zombie infection simulator](https://asymptote.wordpress.com/2008/01/13/asymptotes-zombie-infection-simulator/) 
- [The Tortoise's Lense](http://thetortoiseslens.blogspot.com/2010/03/agent-based-computational-model-of.html)

El proyecto que realizamos se basa mayoritariamente en los modelos desarrolados por Munz, Hudea, Imad y Smith, los cuales son:
- el modelo SIR,
- el modelo con infección latente o SIRZ,
- el modelo con cuarentena y
- el modelo con tratamiento.

## Modelo SIR

En el modelo básico, también llamado "Modelo SIR", se consideran tres categorías o tres tipos de agentes diferentes:
- Susceptibles [S]: aquellas personas sanas que podrían ser infectadas
- Zombie [Z]: zombies
- Removidos [I]: personas muertas que puden regresar como zombies

A partir de estos tres factores podemos optener tres ecuaciones que serán la base del modelo:

$$
S'= \pi-\beta SZ-\delta S 
$$
$$
Z' = \beta SZ + \zeta R -\alpha SZ
$$
$$
R' = \delta S+ \alpha SZ - \zeta R
$$

En este modelo, $\alpha$ describe la capacidad de los Zombies para ser transferidos a la categoría de *Removidos*, esto es, ser eliminados completamente, lo cual únicmente se logra si se destruye su cerebro. Por otro lado, el parámetro $\beta$ corresponde a a probabilidad de que los *Susceptibles* se infecten y se conviertan en zombies. En este modelo, la probabilidad de que los *Susceptibles* puedan coonvertirse en *Removidos* por causas naturales está representada por el parámetro $\delta$, mientras que $\zeta$ son aquellos *Removidos* que podrán revivir como *Zombies*. Finalmente, es necesario agregar al modelo una constante que represente la tasa de nacimiento ($\pi$).

En la FIgura 1 se muestra la relación entre cada tipo de agente y bajo qué parametros los agentes pueden pasar de un estado a otro.

