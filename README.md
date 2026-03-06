# Entornos-7.2

## Ejercicio 1: El Sistema de Iluminación Inteligente
```mermaid
graph LR
%%actor
Usuario((Usuario))

%%funcionalidades
subgraph "Sistema de iluminación inteligente"
  CU1([Encender luces])
  CU2([Apagar luces])
end

%%relaciones
Usuario --- CU1
Usuario --- CU2
```

## Ejercicio 2: Gestión de Tienda Online
```mermaid
graph LR
%%actores
Cliente((Cliente))
Administrador((Administrador))

%%funcionalidades
subgraph "Gestión de tienda online"
  CU1([Comprar producto])
  CU2([Gestionar Stock])
  CU3([Aplicar Cupón Descuento])
%%caso de uso especial
  CU2 -.->|&lt;&lt;extend&gt;&gt;| CU1
end

%%relaciones
Cliente --- CU1
Administrador --- CU3
```

## Ejercicio 3: Complejo - Plataforma de Streaming (Estilo Netflix)
```mermaid
graph LR
%%actores
Espectador((Espectador))
Editor_de_Contenido((Editor de Contenido))
Pasarela_de_Pagos((Pasarela de Pagos))

%%funcionalidades
subgraph "Plataforma de streaming"
  CU1([Reproducir Película])
  CU2([Validar Suscripción])
  CU3([Activar Subtítulos])
  CU4([Subir Nuevo Video])
  CU5([Renovar Suscripción])
%%casos de uso especial
  CU1 -.->|&lt;&lt;include&gt;&gt;| CU2
  CU3 -.->|&lt;&lt;extend&gt;&gt;| CU1
end

%%relaciones
Espectador --- CU1
Espectador --- CU5
Editor_de_Contenido --- CU4
Pasarela_de_Pagos ---  CU5 
```
