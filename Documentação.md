- [Javadoc](#javadoc)
- [Diagrama de classes](#diagrama-de-classes)

### Javadoc
Veja [Documentação Javadoc](https://salgado2004.github.io/Trabalho-Final-LPOO-UFPR/)

### Diagrama de classes
```mermaid
classDiagram
  direction LR
  class ContaI{
    <<interface>>
    +deposita(double) bool
    +saca(double) bool
    +getDono() Cliente
    +getNumero() int
    +getSaldo() double
    +remunera() void
  }
  class Conta{
    <<abstract>>
    - numero: int
    - saldo: double
    - dono: Cliente
    - contador: int $
    +deposita(double) bool
    +saca(double) bool
    +getDono() Cliente
    +getNumero() int
    +getSaldo() double
    +remunera() void*
  }
  class Cliente{
    - nome: String
    - sobrenome: String
    - endereco: Endereco
    - cpf: String
    - rg: String
    - conta: Conta
    +getNome() String
    +setNome(String) void
    +getSobrenome() String
    +setSobrenome(String) void
    +getEndereco() Endereço
    +setEndereco(Endereço) Void
    +getRg() String
    +setRg(String) void
    +getCpf() String
    +getConta() Conta
    +setConta(Conta) void
    -validaNome(String) bool 
    -validaCpf(String) bool
  }
  class Endereco["Endereço"]{
    - logradouro: String
    - bairro: String
    - numero: int
    - cidade: String
    +getLogradouro() String
    +getBairro() String
    +getNumero() int
    +getCidade() String
    -isNumeroValido() bool
  }
  class ContaCorrente{
    - depositoInicial: double
    - limite: double
    +getLimite() double
    +setLimite(double) void
    +getDepositoInicial() double
    +saca(double) bool
    +remunera() void
  }
  class ContaInvestimento{
    - depositoInicial: double
    - depositoMinimo: double
    - montanteMinimo: double
    +saca(double) bool
    +deposita(double) bool
    +remunera() void
    +getDepositoInicial() double
    +getDepositoMinimo() double
    +getMontanteMinimo() double
  }

  style ContaInvestimento stroke:#5d7f99,stroke-width:2px
  style Conta stroke:#5d7f99,stroke-width:2px
  style ContaI stroke:#5d7f99,stroke-width:2px
  style ContaCorrente stroke:#5d7f99,stroke-width:2px
  style Cliente stroke:#5d7f99,stroke-width:2px
  style Endereco stroke:#5d7f99,stroke-width:2px

  ContaI <|.. Conta
  ContaCorrente --|> Conta
  ContaInvestimento --|> Conta
  Conta "1" -- "1" Cliente
  Cliente "*" -- "1" Endereco
```