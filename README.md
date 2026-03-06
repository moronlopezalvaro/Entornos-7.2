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
