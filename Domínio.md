# A Camada de Domínio na Clean Architecture

A camada de domínio é o coração da aplicação na [[Clean Architecture]]. Ela contém as regras de negócio e a lógica central do sistema, completamente isolada de detalhes técnicos, como APIs, bancos de dados ou a interface do usuário.

No Semantica, a camada de domínio é responsável por gerenciar as operações fundamentais relacionadas às notas (páginas em Markdown). Aqui, a lógica de negócios é definida de forma pura e desacoplada, garantindo que ela seja testável, reutilizável e independente das outras camadas.

## Objetivo da Camada de Domínio
A camada de domínio lida com o que deve ser feito, enquanto delega como fazer para outras camadas. Por exemplo:

Exemplos no Semantica:
* A lógica sabe que uma página Markdown precisa ser salva, mas não importa se isso será feito em um banco de dados ou arquivo local.
* A camada reconhece que uma página deve ser carregada, mas não define como isso ocorre, deixando para a camada de dados decidir.

Essa separação torna a aplicação mais robusta, pois mudanças em tecnologias (como substituir uma API) não impactam a lógica central.

## Componentes da Camada de Domínio

A camada de domínio no Semantica é composta por três elementos principais: **Entidades**, **Casos de Uso** e **Repositórios (Contratos)**.

1. Entidades

As entidades representam os objetos centrais do sistema e encapsulam as regras de negócio relacionadas a esses objetos.
São simples e independentes, focadas apenas nos dados e operações fundamentais.

Exemplo no Semantica:

```dart
class Page {
  final String path;
  String title;
  DateTime timestamp;
  List<String> metadata;
  String content;

  Page({
    required this.path,
    required this.title,
    required this.timestamp,
    required this.metadata,
    required this.content,
  });
}
```


2. Casos de Uso

* Os casos de uso (ou "interatores") definem ações específicas que o sistema pode executar.
* Eles unem a lógica de negócio às operações solicitadas, garantindo que a lógica esteja concentrada e reutilizável.

Exemplos no Semantica:

**Carregar uma Página:** `GetPageUseCase` Este caso de uso lida com a lógica de carregar uma página a partir de seu caminho:

```dart
class GetPageUseCase {
  final PageRepository repository;

  GetPageUseCase({required this.repository});

  Future<Page> call(String path) async {
    return await repository.getPage(path);
  }
}
```

* **Responsabilidade:** Delegar a tarefa de carregar uma página ao repositório, retornando a entidade Page.
* **Independência:** Não se preocupa com a origem dos dados (arquivo, banco de dados, etc.).

**Salvar Conteúdo de uma Página:** `SavePageContentUseCase` Este caso de uso lida com a lógica de salvar as alterações feitas em uma página:

```dart
class SavePageContentUseCase {
  final PageRepository repository;

  SavePageContentUseCase({required this.repository});

  Future<void> call(Page page) async {
    await repository.savePageContent(page);
  }
}
```

* **Responsabilidade:** Garantir que o conteúdo da página seja salvo.
* **Independência:** O caso de uso não sabe onde os dados serão armazenados; ele apenas delega ao repositório.

Este caso de uso lida com a lógica de transformar o conteúdo Markdown em algo legível (ou simplesmente retorná-lo).

3. Repositórios (Contratos)

* Os repositórios na camada de domínio são contratos que definem como o domínio acessa dados. Eles são abstrações sem nenhuma lógica concreta.

Exemplo no Semantica:

A interface `PageRepository` define os métodos necessários para acessar os dados das páginas.

```dart
abstract class PageRepository {
  Future<void> savePageContent(Page page);
  Future<Page> getPage(String path);
}
```

Essa interface é implementada pela classe `PageRepositoryImpl` na camada de dados, conectando a lógica do domínio às operações específicas de armazenamento.

## Por Que a Camada de Domínio é Importante?
1. **Isolamento e Independência:**

* A lógica de negócios não depende de frameworks, bancos de dados ou bibliotecas externas.
* Você pode mudar o back-end, a interface ou a tecnologia usada, e o domínio continuará funcionando.

2. **Facilidade de Testes:**

* A camada de domínio pode ser testada de forma isolada, pois não interage diretamente com APIs ou bancos de dados.

3. **Reutilização:**

* Casos de uso e entidades podem ser reutilizados em diferentes partes da aplicação ou até em outros projetos.

4. **Manutenção e Escalabilidade:**

* Mudanças na lógica de negócios são centralizadas no domínio, tornando a manutenção mais fácil.

## Resumo
A camada de domínio:

* É **independente** de tecnologias externas.
* Contém **entidades**, que representam os objetos principais do sistema.
* Define **casos de uso**, que implementam ações específicas.
* Usa **repositórios (contratos)** para delegar o acesso a dados, sem conhecer detalhes de implementação.

Essa separação clara torna o projeto Semantica modular, fácil de testar e preparado para crescer com futuras mudanças ou integrações.