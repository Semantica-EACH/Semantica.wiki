# A Camada de Interface na Clean Architecture

A camada de interface (Presentation) é a parte visível do sistema para o usuário. É onde os dados processados pela aplicação são exibidos e as interações do usuário são capturadas. No contexto da [[Clean Architecture]], esta camada é responsável apenas pela exibição e pela comunicação com a camada de aplicação (geralmente por meio de `Cubit` ou `BLoC`).

No projeto Semantica, a camada de interface gerencia a exibição e a interação com as notas, que são páginas Markdown. Ela utiliza widgets do Flutter para criar uma interface moderna, intuitiva e responsiva.

## Objetivo da Camada de Interface

* **Exibir dados ao usuário:** Renderizar informações fornecidas pela camada de aplicação no formato visual correto.
* **Capturar interações:** Permitir que o usuário interaja com a aplicação (ex.: clicar em botões, editar texto).
* **Comunicar mudanças:** Informar a camada de aplicação sobre as ações do usuário.

A camada de interface não contém lógica de negócios ou detalhes técnicos relacionados a dados. Ela simplesmente **reage a estados** fornecidos pela camada de aplicação.


## Componentes da Camada de Interface
### 1. Páginas

As páginas são os widgets principais que compõem a interface. Elas representam telas completas, como uma lista de notas ou o editor de Markdown. Cada página interage com um `Cubit` (ou `BLoC`) para acessar e exibir os dados.

Exemplo: `HomeScreen`
A `HomeScreen` é a página principal, onde as páginas Markdown podem ser editadas ou visualizadas.

```dart
class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  HomeScreenState createState() => HomeScreenState();
}

class HomeScreenState extends State<HomeScreen> {
  // Controla o componente atual a ser exibido
  Component? _currentComponent;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: CustomAppBar(
        onShowPageDialog: _showPageDialog, // Mostra o diálogo para carregar uma página
      ),
      body: Row(
        children: [
          Expanded(
            flex: 5,
            child: CentralArea(component: _currentComponent),
          ),
        ],
      ),
    );
  }

  void _showPageDialog() {
    // Exibe o diálogo para carregar ou salvar uma página
  }
}
```

Explicação:
* Gerencia Componentes Dinâmicos:
  * A `HomeScreen` alterna entre diferentes componentes com base nas ações do usuário.
* Interage com `CustomAppBar`:
  * Um widget reutilizável que captura eventos, como mostrar o diálogo de carregar páginas.

### 2. Widgets
Os widgets são componentes reutilizáveis que compõem as páginas. Eles encapsulam a lógica de exibição de partes menores da interface.

Exemplo: `MarkdownEditor`
Permite ao usuário editar conteúdo Markdown com pré-visualização de sintaxe.

```dart
class MarkdownEditor extends StatelessWidget {
  final String initialContent;
  final ValueChanged<String> onContentChanged;

  const MarkdownEditor({
    super.key,
    required this.initialContent,
    required this.onContentChanged,
  });

  @override
  Widget build(BuildContext context) {
    final TextEditingController controller =
        TextEditingController(text: initialContent);

    return Column(
      children: [
        Expanded(
          child: TextField(
            controller: controller,
            maxLines: null,
            decoration: const InputDecoration(
              border: OutlineInputBorder(),
              hintText: 'Digite o conteúdo Markdown aqui...',
            ),
            onChanged: onContentChanged,
          ),
        ),
        Expanded(
          child: HighlightView(
            controller.text,
            language: 'markdown',
            theme: githubTheme,
            padding: const EdgeInsets.all(16),
            textStyle: const TextStyle(fontFamily: 'monospace', fontSize: 16),
          ),
        ),
      ],
    );
  }
}
```

Explicação:
* Edição e Pré-visualização:
  * Combina um editor de texto com uma pré-visualização de sintaxe em tempo real.
* Callback `onContentChanged`:
  * Comunica alterações de conteúdo para a camada de aplicação.

Outros Widgets Reutilizáveis
* MarkdownViewer:
  * Renderiza o conteúdo Markdown em um formato visual.
* CentralArea:
  * Renderiza dinamicamente um componente central com base no estado da aplicação.

## Fluxo de Interação na Camada de Interface

Cenário: O usuário clica na página para modificar seu conteúdo.

Fluxo:
1. A interação é capturada pelo Widget
2. O evento é delegado para o `PageCubit`, que altera o estado para `PageEditing`
3. A interface escuta a mudança de estado e renderiza o `MarkdownEditor`
Exemplo:
```dart
BlocBuilder<PageCubit, PageState>(
  builder: (context, state) {
    if (state is PageViewing) {
      return MarkdownViewer(markdownContent: context.read<PageCubit>().page.content);
    } else if (state is PageEditing) {
      return MarkdownEditor(
        initialContent: context.read<PageCubit>().page.content,
        onContentChanged: (newContent) {
          context.read<PageCubit>().exitEditMode(newContent);
        },
      );
    }
    return Container();
  },
);
```


## Boas Práticas para a Camada de Interface

1. Sem lógica de negócios:
   * Não misture lógica de negócios (ex.: validação de dados) na camada de interface. Isso deve ficar no domínio ou na aplicação.

2. Reutilização de Widgets:
   * Crie widgets reutilizáveis, como `MarkdownEditor` e `MarkdownViewer`, para evitar duplicação de código.

3. Gerenciamento de Estado:
   * Use `Cubit` para gerenciar estados complexos e evitar misturar lógica de estado nos widgets.

4. Testabilidade:
   * Mantenha widgets focados na exibição para facilitar testes com ferramentas como o `WidgetTester`.

## Resumo
Na [[Clean Architecture]], a camada de interface é a ponte entre o usuário e o sistema, exibindo informações e capturando interações de maneira reativa. No Semantica, essa camada foi projetada com:
* **Páginas principais**: Como a `HomeScreen`, que organiza a interface e integra componentes reutilizáveis.
* **Widgets modulares**: Como `MarkdownEditor` e `MarkdownViewer`, que lidam com a exibição e edição de páginas Markdown.

Ao manter a camada de interface desacoplada da lógica de negócios e do gerenciamento de estado, o sistema se torna mais modular, testável e fácil de manter, proporcionando uma experiência fluida para o usuário.




