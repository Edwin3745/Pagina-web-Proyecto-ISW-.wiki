# Patrón Factory Method

Se aplicó para crear los productos según su categoría, sin condicionales en el servicio.

| Participante | Clase |
|---|---|
| Product | `Producto` (abstracta) |
| ConcreteProduct | `Entrada`, `PlatoFuerte`, `Acompanamiento`, `Postre`, `Bebida` |
| Creator | `ProductoCreador` |
| ConcreteCreator | `EntradaCreador`, `PlatoFuerteCreador`, `AcompanamientoCreador`, `PostreCreador`, `BebidaCreador` |
| Selector | `ProductoCreadorProvider` |
