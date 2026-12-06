# Go First Project

Repositório de estudos iniciais em **Go**, seguindo o tutorial oficial da documentação do Go para criação de módulos, pacotes reutilizáveis, tratamento de erros e testes unitários.

## Estrutura do Projeto

- `greetings/` (`example.com/greetings`): pacote de saudações contendo as funções `Hello()`, `Hellos()`, `randomFormat()` e os testes unitários (`TestHelloName()`, `TestHelloEmpty()`).
- `hello/` (`example.com/hello`): binário consumidor (`main()`) que importa e utiliza o pacote `greetings`.

## Como Executar

### Rodar o programa principal

```bash
cd hello
go run .
```

### Executar os testes unitários

```bash
cd greetings
go test -v ./...
```

## Segurança

Projeto introdutório em Go sem uso de criptografia assimétrica (sem chaves RSA).
