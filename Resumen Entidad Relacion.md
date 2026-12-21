
### Entidades y Atributos: Los Sustantivos y sus Adjetivos

Imagina que tienes que organizar la información de un "minimundo" (como una universidad, una empresa o una biblioteca). Lo primero que harías es identificar las "cosas" u "objetos" más importantes que lo componen.

- **Tipo de Entidad**: Es la plantilla o categoría de un objeto importante. Piensa en ello como el nombre de una ficha que vas a rellenar. Por ejemplo: `Empleado`, `Departamento`, `Proyecto`. Son nuestros **sustantivos**.  
    
- **Entidad**: Es una "cosa" específica y real de un tipo de entidad. Es la ficha ya rellenada. Por ejemplo, la persona "José Pérez" es una entidad del tipo `Empleado`.  
    
- **Atributos**: Son las propiedades o características que describen a un tipo de entidad. Son los campos que tiene la ficha para rellenar. Para la ficha `Empleado`, los atributos serían `nombre`, `dni`, `dirección`, etc. Son nuestros **adjetivos**.  
    

> **Analogía clave 🧠:**
> 
> - **Tipo de Entidad** = Una plantilla de ficha en blanco (ej: Ficha de `Empleado`).  
>     
> - **Entidad** = Una ficha específica ya rellenada (ej: La ficha de "José Pérez").  
>     
> - **Atributos** = Los apartados o campos de la ficha (ej: `nombre`, `dni`, `salario`).

### Tipos de Relación: Categorizando las Acciones

Al igual que agrupamos entidades similares en "Tipos de Entidad", agrupamos relaciones similares en **Tipos de Relación**.

- **Tipo de Relación**: Es la definición abstracta de una asociación entre tipos de entidad. Por ejemplo, `trabaja_en` es el tipo de relación que conecta `Empleado` y `Proyecto` y `dirige` es el tipo de relación que conecta `Empleado` y `Departamento`.
    
- **Grado de una Relación**: Es el número de tipos de entidad que conecta la relación. La gran mayoría de las veces trabajarás con relaciones de **grado 2 (binarias)**, como todas las de nuestro ejemplo ( tanto `dirige` como `trabaja_en` son binarias).
    
- **Instancias de Relación:** Las conexiones _reales_ entre entidades _específicas_.

![](../imgs/BD%20-%20Instancias%20del%20conjunto%20de%20relación%20TRABAJA_EN.png)

### Las Reglas del Juego: Restricciones Estructurales

Aquí es donde el modelo se vuelve realmente potente. No basta con decir que dos entidades se conectan; debemos especificar las **reglas de negocio** de esa conexión. Hay dos tipos de reglas principales.

#### A) Razón de Cardinalidad (Cardinalidad Máxima)

Esta regla responde a la pregunta: **"¿Con cuántas entidades te puedes relacionar como máximo?"**.

- **Uno a Uno (1:1)**: una entidad de un lado solo puede relacionarse con, como máximo, una del otro, y viceversa.
    - **Ejemplo (dirige)**: un `Empleado` solo puede dirigir **un** `Departamento`. Y un `Departamento` solo puede tener **un** director.  
        
- **Uno a Muchos (1:N)**: una entidad del lado "1" se relaciona con muchas del lado "N", pero una del lado "N" solo se relaciona con una del lado "1".
    - **Ejemplo (trabaja_para)**: un `Departamento` puede tener **muchos** `Empleados`, pero un `Empleado` solo trabaja para **un** `Departamento`.  
        
- **Muchos a Muchos (M:N)**: sin restricción de máximo en ninguno de los dos lados: una entidad de un lado puede relacionarse con muchas del otro, y viceversa.
    - **Ejemplo (trabaja_en)**: un `Empleado` puede trabajar en **varios** `Proyectos`, y un `Proyecto` puede tener **varios** `Empleados`.
    - En `relationship trabaja_para { Empleado[1..N] -> Departamento[1..1] }`,  la cardinalidad escrita junto a una entidad indica **cuántas instancias de esa entidad** pueden asociarse a **una** instancia de la otra.
	    - `Empleado[1..N]` se lee: «un departamento tiene entre 1 y N empleados».
	    - `Departamento[1..1]` se lee: «un empleado trabaja para exactamente un departamento». Fíjate en que la cardinalidad "pertenece" a la entidad junto a la que está escrita, no a la de enfrente. En el diagrama Crow's Foot ocurre lo mismo: el símbolo dibujado junto a una entidad indica cuántas instancias de _esa_ entidad participan.


#### B) Restricción de Participación (Cardinalidad Mínima)

Esta regla responde a la pregunta: **"¿Es obligatorio participar en esta relación?"**.

- **Participación Total (Obligatoria)**: Significa que cada entidad de un tipo **debe** participar en la relación.
    - **Ejemplo**: Si la política es que "todo `Empleado` debe pertenecer a un `Departamento`", la participación del `Empleado` en la relación `trabaja_para` es total. No puede existir un empleado sin departamento.  
        
- **Participación Parcial (Opcional)**: Significa que una entidad puede existir sin necesidad de participar en la relación.
    - **Ejemplo**: La participación de `Empleado` en la relación `dirige` es parcial. Un empleado no tiene por qué dirigir un departamento para existir en la base de datos. ¡La mayoría no lo hacen!


### Relaciones Recursivas: Cuando una Entidad se Relaciona Consigo Misma

El caso de la relación `supervisa` es especial. Aquí, el tipo de entidad `Empleado` se relaciona consigo mismo. Esto se llama **relación recursiva**.

Para que tenga sentido, la entidad participa en la relación desempeñando distintos **roles**.

> **Analogía del Teatro 🎭**: Piensa en el tipo de entidad `Empleado` como un grupo de actores. En la relación `supervisa`, un actor interpreta el **rol de "supervisor"** y otro actor interpreta el **rol de "supervisado"**. La relación conecta a un empleado en un rol con otro empleado en otro rol.

Cada instancia de la relación (ej: "Ana supervisa a Juan") siempre implicará a dos instancias distintas de la entidad que se está relacionando, aunque ambas pertenezcan al mismo tipo `Empleado`.

### Atributos en las Relaciones: Describiendo la Conexión

A veces, una característica no describe a una entidad, sino a la **interacción entre ellas**. En esos casos, el atributo pertenece a la relación.

> **Ejemplo (trabaja_en)**: Un empleado trabaja un número de `horas` semanales en un proyecto.
> 
> - Las `horas` no son un atributo del `Empleado`, porque esa persona trabajará un número diferente de horas en cada proyecto.  
>     
> - Las `horas` no son un atributo del `Proyecto`, porque diferentes empleados le dedican diferentes horas.  
>     
> 
> Las `horas` son una propiedad de la **conexión específica** entre un empleado y un proyecto. Por lo tanto, `horas` es un atributo del tipo de relación `trabaja_en`.

**Regla de colocación de atributos de relación**:

- En relaciones **M:N**, los atributos que describen la interacción **deben** ir en la relación.
- En relaciones **1:N**, el atributo se puede mover al tipo de entidad del lado "N".
- En relaciones **1:1**, el atributo se puede mover a cualquiera de las dos entidades


## Entidades Débiles - Cuando una Entidad Necesita Ayuda para Identificarse

### Las dos condiciones a cumplir: Existencia e Identificación

Para que una entidad sea débil, debe cumplir con dos condiciones muy específicas.

#### A) Dependencia de Existencia

Esto significa que una entidad no puede existir si la entidad de la que depende desaparece.

Pensemos en la entidad `Familiar`. Es evidente que un familiar solo tiene sentido en nuestra base de datos si está asociado a un `Empleado`. Si un empleado deja la empresa y eliminamos su registro, los registros de sus familiares a cargo ya no tienen razón de ser. Esto es una clara **dependencia de existencia**.

**¡Pero Cuidado!** Este es solo el primer paso. Tener dependencia de existencia no convierte automáticamente a una entidad en débil. Necesita cumplir la segunda condición, que es la más importante.

#### B) Dependencia de Identificación

Esta es la verdadera marca de una entidad débil. Significa que, además de depender para existir, **no se puede identificar de forma única por sí misma** usando solo sus propios atributos.

Volvamos a la entidad `Familiar`. Como ya vimos, su atributo `nombre` no es suficiente para identificar a una persona de forma inequívoca en toda la empresa, ya que podría haber muchos familiares con el mismo nombre. Para encontrar a un familiar específico (por ejemplo, "Ana García"), necesitamos preguntar: "¿Ana García, familiar de qué empleado?".

La identidad única solo se consigue al combinar la clave de su entidad "dueña" (`dni` del `Empleado`) con su propio atributo discriminante (`nombre`). Esta necesidad de "tomar prestada" la clave de la entidad fuerte para poder identificarse es lo que se conoce como **dependencia de identificación**. Es esta segunda condición la que convierte a `Familiar` en una entidad débil.

### La Anatomía de una Entidad Débil

Una entidad débil siempre viene acompañada de tres elementos que la definen:

1. **Entidad Propietaria (o Fuerte)**: Es la entidad de la que depende (ej: `Empleado`).
2. **Relación débil de Identificación**: la conexión entre una entidad fuerte y su entidad débil **siempre** es mediante una relación, también denominada débil, que tendrá cardinalidad `[1..1]` en el lado de la entidad fuerte y `[0..N]` o `[1..N]` en el lado de la entidad débil. Es decir, una instancia de la entidad débil no puede existir sin su entidad fuerte de la que depende y solo tiene una. Mientras que una instancia de la entidad fuerte puede no estar relacionada con ninguna de la entidad débil, con una o con muchas.
3. **Clave Parcial (o Discriminante)**: Es el atributo (o conjunto de atributos) dentro de la entidad débil que la identifica de forma única **entre sus hermanas**, es decir, entre todas las que dependen del mismo propietario. En nuestro ejemplo, el `nombre` del `Familiar` es la clave parcial.

**Clave Primaria de la Entidad Débil**: La clave primaria completa de una entidad débil se forma combinando la **clave primaria de su entidad propietaria** con su propia **clave parcial**.

### Casos de Uso de Entidades Débiles

#### Caso 1: Para modelar atributos multivalor de una entidad

Queremos modelar `Curso` y las distintas repeticiones de dicho curso a lo largo del tiempo en un atributo `edicion`.  
Además, cada edición tomará sus propios valores en `fecha_inicio`, `fecha_fin` y `aula`.  
**Solución**: El posible atributo multivalor `edicion` hay que convertirlo en la entidad débil `Edicion` que depende de `Curso`. Su clave parcial puede ser `fecha_inicio` si sabemos que no hay dos o más ediciones que comiencen en la misma fecha. Así, podemos almacenar toda la información de cada edición de forma ordenada.

#### Caso 2: Para gestionar atributos multivaluados en una relación M:N con repetición de relaciones entre instancias.

En el mundo real, las relaciones no son estáticas; muchas cambian con el tiempo. Un empleado cambia de departamento, un médico deja de estar adscrito a un hospital, un proveedor suministra la misma pieza a un proyecto en diferentes fechas. Hasta ahora sabemos cómo hacer la "foto" actual, pero ¿cómo guardamos el **álbum de fotos completo**?

Por ejemplo, un `Profesor` imparte una `Asignatura`. Esta es una relación M:N. Ahora queremos registrar en qué **año académico (`curso`)** se impartió cada docencia. El problema es que un profesor puede impartir la asignatura de "BD" en múltiples cursos (20/21, 22/23, 23/24). Es decir, el mismo par (Profesor, Asignatura) se puede repetir por lo que el atributo curso de la relación `imparte` realmente sería multivaluado.

**Solución**: la solución es un patrón de diseño muy potente: "reificar" ( del inglés _reify_) la relación. Esto significa convertir la interacción a lo largo del tiempo en una **entidad débil con repetición** (o histórica). Esta nueva entidad guardará cada "evento" de la relación, y su clave primaria ==casi siempre== incluirá un atributo de tiempo (como `curso`o `fecha`).

En nuestro ejemplo de un `Profesor` imparte una `Asignatura` "reificamos" la relación, es decir, la convertimos en una entidad débil llamada `Docencia`. Esta entidad depende de `Profesor` y `Asignatura`, y su clave parcial es `curso`.  
- `nif` por la relación débil que tiene con Profesor  
- `codigo` por la relación débil que tiene con Asignatura  
- `curso` la clave parcial que aporta Docencia  
Esta clave compuesta por 3 atributos ahora sí es única.
![](../imgs/BD%20-%20BigER%20Debil%20Docencia.png)


#### Caso 2.1: Dependencia Doble

- **La Regla de Negocio**: En una fecha concreta, una instancia de la Entidad_1 puede relacionarse con **varias** instancias de la Entidad_2, y viceversa.
    
- **Análisis**: Para identificar un evento único, no basta con saber `(Entidad_1, Fecha)`, porque en esa fecha podría estar relacionada con varias Entidad_2. Tampoco basta con `(Entidad_2, Fecha)`. Necesitamos la combinación de los tres elementos para garantizar la unicidad.
    
- **Solución de Diseño**: La entidad débil histórica **debe depender de ambas entidades propietarias**. Es el caso que se ve en el ejemplo que ya hemos visto de un `Profesor` imparte una `Asignatura`.

#### Caso 2.2: Dependencia Simple a Elegir

- **La Regla de Negocio**: En una fecha concreta, una instancia de la Entidad1 solo puede relacionarse con **una** instancia de la Entidad2, y viceversa.
    
- **Análisis**: Dado que la conexión es única por ambos lados en cualquier fecha, tanto `(Entidad1, Fecha)` como `(Entidad2, Fecha)` son combinaciones que identifican unívocamente el evento.
    
- **Solución de Diseño**: La entidad débil histórica puede depender **o de la Entidad1 o de la Entidad2**. La elección depende del significado del negocio.

#### Caso 2.3: Dependencia Simple Obligatoria

- **La Regla de Negocio**: En una fecha concreta, una instancia de la Entidad1 solo puede relacionarse con **una** instancia de la Entidad2, pero una instancia de la Entidad2 puede relacionarse con **varias** de la Entidad1.
    
- **Análisis**: Debemos encontrar el lado de la relación que garantiza la unicidad cuando se combina con la fecha. El lado "1" de la relación es el que nos sirve, es decir, la entidad que en una fecha concreta solo se relaciona con una de la otra.
    
- **Solución de Diseño**: La entidad débil histórica **debe depender obligatoriamente de la Entidad1**, es decir, la que solo puede tener una relación en esa fecha.

- **Error a Evitar**: hacerla depender de la Entidad2, es decir, de la que puede tener varias relaciones en esa fecha, o hacerla depender de ambas.

Restricciones: Las Reglas de la Jerarquía

Podemos (y debemos) definir reglas precisas sobre cómo funcionan nuestras jerarquías de herencia. Hay dos tipos de restricciones:
#### A) Restricción de Completitud (¿Obligatorias o No?)

Controla si todos los miembros de la superclase deben pertenecer a alguna subclase.
- **Total (total al definir la jerarquía en BigER)** : 
	- **Toda** entidad de la superclase **debe** pertenecer a **al menos una** de las subclases. No hay "huecos". Las generalizaciones suelen ser totales.
	    - _Ejemplo_: `{Tiempo_Completo, Tiempo_Parcial}` es total. Todo empleado tiene una de esas dos jornadas.
        
- **Parcial (partial al definir la jerarquía en BigER)** : 
	- Una entidad de la superclase **puede no pertenecer a ninguna** de las subclases.
        - _Ejemplo_: `{Administrativo, Tecnico, Ingeniero}` es parcial. Puede haber empleados que no sean ninguno de los tres (como un `Gerente`).
        
#### B) Restricción de Disyunción (¿Exclusivas o No?)

Controla si las subclases pueden compartir miembros.

- **Disjunta (disjoint al definir la jerarquía en BigER)** : 
	- Las subclases son **mutuamente excluyentes**. Una entidad de la superclase puede pertenecer, como máximo, a **una** de las subclases.
        - _Ejemplo_: `{Administrativo, Tecnico, Ingeniero}` es disjunta. No puedes ser dos a la vez.
        
- **Solapada (overlapping al definir la jerarquía en BigER)** : 
	- Las subclases **pueden compartir miembros**. Una entidad puede pertenecer a **más de una** subclase simultáneamente.
        - _Ejemplo_: Si tuviéramos una especialización `{Investigador, Docente}`, podría ser solapada, ya que un empleado podría ser ambas cosas.
        

#### Combinaciones Posibles

Estas restricciones se combinan dando lugar a cuatro tipos de jerarquías:

1. **Total y Disjunta (total disjoint)**: Una instancia pertenece obligatoriamente a una y solo una subclase.
    
2. **Total y Solapada (total overlapping)**: Una instancia pertenece obligatoriamente a al menos una subclase.
    
3. **Parcial y Disjunta (partial disjoint)**: Una instancia puede pertenecer, como mucho, a una subclase o no pertenecer a ninguna.
    
4. **Parcial y Solapada (partial overlapping)**: Una instancia puede pertenecer a ninguna, a una o a varias subclases.
    
    (Existe un caso especial si la jerarquía solo tiene una subclase, donde solo aplica la restricción parcial).