# Primer classe

Go: Lenguaje de programación compilado, tipado estático, concurrente y con garbage collector.

Características:

- **Compilado**: Se compila a código máquina, lo que lo hace muy rápido. No es un lengage _interpretado_.
- **Tipado estático**: Las variables deben tener un tipo definido al momento de la compilación.
- **Concurrente**: Tiene soporte nativo para concurrencia a través de goroutines y channels.
- **Garbage collector**: Tiene un recolector de basura que se encarga de liberar la memoria no utilizada.
- Lengugade de **bajo nivel** pero que puede trabajar con **alto nivel**.
- **lenguatge concurrent**: no utilitza fils d'execiucio, sino canals creats des del mateix codi font: _go routines_.
- Go no permite la herencia de tipos. **No es un lenguaje orientado a objetos**. Es un lenguaje de programacion orientado a **TIPOS**.
- No hi ha maquina virtual ni dependencies.
- Go get <-> pip / npm ...
- Tens tipat static, pero tambe admet tipat dinamic. Hi ha declaracio implicitas.

  Implicita:

  ```
  nom:="Oriol"
  ```

  Explícita:

  ```
  var nom string
  ```

- **Dos variants: precompilado y compilado**.

## Ventajas:

- Compilado rapido.
- Compacto en tamaño y eficiente en memoria y ejecucion.

* No deja compilar variables que no sean utilizadas, y _borra librerias que no esta utilizadas_.

* Indentacion funciona como en Python, pero si algo no esta bien indentado, lo arregla automaticamente.

- Recolector propi de brossa.

- Concurrencia nativa y paralelismo. Es mas eficiente que usar threads. las _go routines_ son muy ligeras y usan menos RAM.

## Use cases:

- Efficient cloud functions to reduce costs.
- Apps nativas
- Webapps
- Machine learning
- Balanceador de cargas (para contenido)
- Criptografia
- Desarrollo de IA y procesamiento de imagenes.

## Ejemplos de productos reales en GO:

- Docker
- Kubernetes
- Terraform
- Prometheus
- Grafana
- Revolut

## Desventajas:

- No te control de excepcions.
- No existen los valores preeterminados o conceptos de sobrecarga.
- No existe la herencia de tipos.

## Recursos:

- [Go Documentation](https://golang.org/doc/)
- [Go Tour](https://tour.golang.org/)
- [Go by Example](https://gobyexample.com/)
- [Go Playground](https://play.golang.org/)
- [Go Forum](https://forum.golangbridge.org/)
- [Go Slack](https://invite.slack.golangbridge.org/)
- [Go Reddit](https://www.reddit.com/r/golang/)
- [Go Discord](https://discord.gg/golang)
- [Go Telegram](https://t.me/golang_ru)
- [Go Stack Overflow](https://stackoverflow.com/questions/tagged/go)
- [Go GitHub](https://github.com/golang/go)
- [Go Awesome List](https://github.com/golang/awesome-go)
- [Go Awesome Cheatsheet](https://github.com/golang/awesome-go/blob/master/cheatsheet.md)
