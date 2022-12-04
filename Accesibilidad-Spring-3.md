# Optimizaciones en accesibilidad 
## Descripción de elementos gráficos

Se usa la propiedad `android:contentDescription` para poder brindar una descripción textual acerca del elemento gráfico en cuestión, en este caso se hace uso de piezas gráficas en dos historias de usuario.

### Detalle álbum

![image](https://user-images.githubusercontent.com/68089493/205504235-f1e146e6-1139-4473-a5f6-bb82ab7be481.png)

![image](https://user-images.githubusercontent.com/68089493/205500219-8fdd1f52-a0a8-41d2-9b28-1f68060590e1.png)

![image](https://user-images.githubusercontent.com/68089493/205500232-cdeeb1d3-7b45-42b0-8876-f2e8b34da423.png)

### Detalle artista

![image](https://user-images.githubusercontent.com/68089493/205504227-00fb5dda-bffe-43cf-9d73-eabbc6d948b9.png)

![image](https://user-images.githubusercontent.com/68089493/205504203-e70d45aa-6ae9-4540-a60c-0a7fe1207116.png)

![image](https://user-images.githubusercontent.com/68089493/205504213-78f60b33-f7d6-41e7-95ca-e4ebe43514e9.png)

## Asociar "Edit Text" con un "Text View"

Se usa la propiedad `android:labelFor` para asociar un `Edit Text` con un `Text View` a partir del id.

### Crear álbum

![image](https://user-images.githubusercontent.com/68089493/205517572-83034725-51cc-4f86-91e4-2a58f72242f5.png)

Campo nombre del álbum

![image](https://user-images.githubusercontent.com/68089493/205517586-ffc62d8c-22fa-4663-b48c-55f439792665.png)

![image](https://user-images.githubusercontent.com/68089493/205517595-7162a605-944f-49c5-b43a-65b9f690a3f3.png)

Campo cover del álbum

![image](https://user-images.githubusercontent.com/68089493/205517659-da9e58d0-f669-4d87-b620-1b919a0db3be.png)

![image](https://user-images.githubusercontent.com/68089493/205517663-b1cf8b0f-1f2e-4bb9-9b8f-bccfe65a2551.png)

Campo fecha

![image](https://user-images.githubusercontent.com/68089493/205517709-5cf24137-3592-4c3f-88ec-5c54a33a1a2c.png)

![image](https://user-images.githubusercontent.com/68089493/205517718-519d4354-9255-4b95-82aa-9ea016a0f228.png)

Campo Descripción del álbum

![image](https://user-images.githubusercontent.com/68089493/205517783-629a5517-c8f6-4628-a6c8-bb65d8e401c3.png)

![image](https://user-images.githubusercontent.com/68089493/205517789-f81faaa2-cf21-44a8-ba76-03bc642aa1cc.png)

# Pruebas de accesibilidad con la aplicación "Test de Accesibilidad"

Se realizaron las pruebas correspondientes en las interfaces de usuario en las que se hicieron las optimizaciones.

## Detalle álbum

Aquí se detallan algunas recomendaciones que nos brinda la aplicación de tester correspondiente a la propiedad de altura del componente, ya que esta es fija y el texto es escalable, por el momento decidimos dejar la altura fija ya que si la dejamos dinámica se rompe la interfaz que diseñamos, por tanto es una tarea que se propone para el siguiente spring.

Con respecto a lo que se realizó anteriormente en las optimizaciones no nos lanzó recomendaciones, por tanto se logró el objetivo con el trabajo realizado.

![51eceb56-90b1-4770-8efb-9017982addaa](https://user-images.githubusercontent.com/68089493/205518848-177a7d36-9322-449b-b8c7-7009d2d080cd.jpg)

![d6ac262e-1c64-46ac-8fc6-3d3611e869be](https://user-images.githubusercontent.com/68089493/205518857-14ba626c-2dfc-4ef1-8653-d8ecdb375344.jpg)

## Detalle artista

Aquí se detallan algunas recomendaciones que nos brinda la aplicación de tester correspondiente a la propiedad de altura del componente, ya que esta es fija y el texto es escalable, por el momento decidimos dejar la altura fija ya que si la dejamos dinámica se rompe la interfaz que diseñamos, por tanto es una tarea que se propone para el siguiente spring.

Con respecto a lo que se realizó anteriormente en las optimizaciones no nos lanzó recomendaciones, por tanto se logró el objetivo con el trabajo realizado.

![bb47401e-50b6-4e86-8d86-743a8b21ac78](https://user-images.githubusercontent.com/68089493/205518935-e3163ba6-3221-46dc-aef5-5ffb3b1dfa0c.jpg)

![6c4d2660-bd01-44bd-9bfc-1ff8d44ea11e](https://user-images.githubusercontent.com/68089493/205518943-9efc6fdd-7bed-422e-9f7d-639f574ea6da.jpg)

## Crear álbum

Para esta interfaz la aplicación nos indica 18 puntos de mejora, en su mayoría son recomendaciones sobre la altura del componente fija y el texto escalable, estas indicaciones serán recomendaciones para el próximo sprint. Igualmente se recomiendan otras acciones que por cuestión de tiempo no se alcanzaron a corregir en este sprint, por tanto serán acciones recomendadas para el siguiente.

Con respecto a lo que se realizó anteriormente en las optimizaciones no nos lanzó recomendaciones, por tanto se logró el objetivo con el trabajo realizado.

![bf116f90-e110-4c7d-b385-e862bf32ce20](https://user-images.githubusercontent.com/68089493/205519127-e5de05aa-1e2c-48cb-9da6-7d7833159b17.jpg)

![27a2f0e9-21ff-4244-b5d5-fe54dce90cd5](https://user-images.githubusercontent.com/68089493/205519140-0ac83204-50da-4fe5-9b01-a619af9fc481.jpg)

![ad20545b-5ff3-4dfa-82d6-5e83dfe9dbb2](https://user-images.githubusercontent.com/68089493/205519151-496c047b-3d7e-4336-b8e9-b81263066a28.jpg)

![2f055357-b876-49bd-88f7-09494c1419ed](https://user-images.githubusercontent.com/68089493/205519163-f3b02ed1-ece7-4e20-9643-9ed2508fc5dd.jpg)

![668e21fb-5b44-456c-82ec-716c13936ded](https://user-images.githubusercontent.com/68089493/205519171-1dd7a320-350a-48b0-b7cd-678e9ed528cb.jpg)

