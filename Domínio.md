# A Camada de Domínio na Clean Architecture

A camada de domínio é o coração da aplicação na [[Clean Architecture]]. Ela contém as regras de negócio e a lógica central do sistema, completamente isolada de detalhes técnicos, como APIs, bancos de dados ou a interface do usuário.

No Semantica, a camada de domínio é responsável por gerenciar as operações fundamentais relacionadas às notas (páginas em Markdown). Aqui, a lógica de negócios é definida de forma pura e desacoplada, garantindo que ela seja testável, reutilizável e independente das outras camadas.

## Objetivo da Camada de Domínio
A camada de domínio lida com o que deve ser feito, enquanto delega como fazer para outras camadas. Por exemplo:

* Ela sabe que uma nota precisa ser criada, mas não se importa se isso será salvo em um banco de dados ou arquivo local.
* Ela sabe que uma nota precisa ser renderizada, mas não define como será exibida na tela.

Essa separação torna a aplicação mais robusta, pois mudanças em tecnologias (como substituir uma API) não impactam a lógica central.

## Componentes da Camada de Domínio

A camada de domínio é composta por três elementos principais:

1. Entidades

As entidades representam os objetos centrais do sistema e encapsulam as regras de negócio relacionadas a esses objetos.
São simples e independentes, focadas apenas nos dados e operações fundamentais.

Exemplo no Semantica:

```dart
class Nota {
  final String id;
  final String titulo;
  final String conteudo; // Markdown puro.
  final DateTime dataCriacao;
  final DateTime? dataEdicao;

  Nota({
    required this.id,
    required this.titulo,
    required this.conteudo,
    required this.dataCriacao,
    this.dataEdicao,
  });

  Nota editar(String novoConteudo) {
    return Nota(
      id: id,
      titulo: titulo,
      conteudo: novoConteudo,
      dataCriacao: dataCriacao,
      dataEdicao: DateTime.now(),
    );
  }
}
```

Nota é uma das principais entidade do Semantica. Ela contém os atributos da nota (título, conteúdo em Markdown, etc.) e métodos que encapsulam regras de negócio, como atualizar o conteúdo (editar).

2. Casos de Uso

* Os casos de uso (ou "interatores") definem ações específicas que o sistema pode executar.
* Eles unem a lógica de negócio às operações solicitadas, garantindo que a lógica esteja concentrada e reutilizável.

Exemplos no Semantica:

**Caso de uso: Criar uma Nota**

```dart
class CriarNota {
  final NotaRepository repository;

  CriarNota(this.repository);

  Future<void> call(String titulo, String conteudo) async {
    final novaNota = Nota(
      id: DateTime.now().millisecondsSinceEpoch.toString(),
      titulo: titulo,
      conteudo: conteudo,
      dataCriacao: DateTime.now(),
    );
    await repository.salvarNota(novaNota);
  }
}
```

Este caso de uso define como criar uma nova nota. Ele delega a tarefa de salvar a nota para um repositório, que será implementado na camada de dados.

**Caso de uso: Renderizar uma Nota**

```dart
class RenderizarNota {
  RenderizarNota();

  String call(Nota nota) {
    // Apenas retorna o conteúdo Markdown da nota. Lógica mais complexa pode ser adicionada no futuro.
    return nota.conteudo;
  }
}
```

Este caso de uso lida com a lógica de transformar o conteúdo Markdown em algo legível (ou simplesmente retorná-lo).

3. Repositórios (Contratos)

* Os repositórios na camada de domínio são contratos que definem como o domínio acessa dados. Eles são abstrações sem nenhuma lógica concreta.

Exemplo no Semantica:

```dart
abstract class NotaRepository {
  Future<List<Nota>> buscarNotas(); // Busca todas as notas.
  Future<Nota> buscarNotaPorId(String id); // Busca uma nota específica.
  Future<void> salvarNota(Nota nota); // Salva ou atualiza uma nota.
  Future<void> excluirNota(String id); // Exclui uma nota.
}
```

A implementação desses repositórios acontece na camada de dados, mas o domínio só se preocupa com a existência desses métodos.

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

## Como Funciona na Prática?

Imagine o seguinte fluxo no Semantica:

1. Usuário cria uma nota:

* A interface do usuário chama o caso de uso CriarNota, passando título e conteúdo.
* O caso de uso cria uma instância da entidade Nota e delega a tarefa de salvá-la ao repositório.

2. Usuário quer renderizar uma nota:

* A interface solicita ao caso de uso RenderizarNota que processe a entidade Nota.
* O caso de uso retorna o conteúdo Markdown da nota.

3. Usuário edita uma nota:

* A interface chama o caso de uso CriarNota novamente, agora com o ID da nota existente.
* O caso de uso atualiza o conteúdo da nota e salva as alterações.

## Resumo
A camada de domínio:

* É **independente** de tecnologias externas.
* Contém **entidades**, que representam os objetos principais do sistema.
* Define **casos de uso**, que implementam ações específicas.
* Usa **repositórios (contratos)** para delegar o acesso a dados, sem conhecer detalhes de implementação.

Essa separação clara torna o projeto Semantica modular, fácil de testar e preparado para crescer com futuras mudanças ou integrações.