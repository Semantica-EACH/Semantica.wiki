# Clean Architecture

[Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) é uma abordagem de design de software que organiza o código em camadas de responsabilidade, visando facilitar a manutenção, a escalabilidade e a testabilidade. Ela é amplamente usada para criar sistemas robustos e desacoplados, especialmente em projetos complexos como o nosso.

## Princípios Fundamentais
* **Separação de responsabilidades:** Cada camada tem uma responsabilidade bem definida e é independente das demais.

* **Independência de detalhes:** A lógica de negócios não deve depender de frameworks, bibliotecas ou detalhes de implementação.

* **Regras de dependência:** As dependências do código devem sempre apontar para o núcleo da aplicação (camada de domínio).

## Estrutura do Projeto
A Clean Architecture organiza o código em quatro camadas principais:

1. **[[Domínio]] (Domain)**:
   É o núcleo da aplicação, contendo:
   * *Entidades:* Objetos de negócio.
   * *Casos de Uso:* Regras de negócios específicas que a aplicação deve implementar.
   * *Interfaces (contratos):* Definem como outras camadas podem interagir com o domínio.

2. **[[Aplicação]] (Application)**:
  Contém a lógica de orquestração e coordenação entre a interface do usuário e o domínio.
  Aqui estão os controladores, cubits, blocos ou view models.

3. **[[Interface]] (Presentation)**:
  A camada de interface com o usuário.
  Contém widgets, páginas e lógica de exibição.

4. **[[Infraestrutura]] (Data)**:
  Implementa os contratos definidos no domínio.
  Contém os detalhes de persistência, API, ou qualquer serviço externo.

## Benefícios da Clean Architecture
* **Facilidade de manutenção:** Alterações em uma camada não afetam diretamente as outras.
* **Reutilização de código:** Componentes desacoplados são mais fáceis de reutilizar.
* **Testabilidade:** Cada camada pode ser testada isoladamente, facilitando o uso de TDD.

## Estrutura do Código
```
lib/
└── features/
    └── markdown_viewer/
        ├── domain/
        │   ├── entities/
        │   ├── repositories/
        │   └── usecases/
        ├── presentation/
        │   ├── cubit/
        │   └── pages/
        └── data/
            ├── datasources/
            └── repositories/
```