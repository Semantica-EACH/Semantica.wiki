# A Camada de Interface na Clean Architecture

A camada de interface (Presentation) é a parte visível do sistema para o usuário. É onde os dados processados pela aplicação são exibidos e as interações do usuário são capturadas. No contexto da [[Clean Architecture]], esta camada é responsável apenas pela exibição e pela comunicação com a camada de aplicação (geralmente por meio de `Cubit` ou `BLoC`).

No projeto Semantica, a camada de interface gerencia a exibição e a interação com as notas, que são páginas Markdown. Ela utiliza widgets do Flutter para criar uma interface moderna, intuitiva e responsiva.

## Objetivo da Camada de Interface

* **Exibir dados ao usuário:** Renderizar informações fornecidas pela camada de aplicação no formato visual correto.
* **Capturar interações:** Permitir que o usuário interaja com a aplicação (ex.: clicar em botões, editar texto).
* **Comunicar mudanças:** Informar a camada de aplicação sobre as ações do usuário.

A camada de interface não contém lógica de negócios ou detalhes técnicos relacionados a dados. Ela simplesmente **reage a estados** fornecidos pela camada de aplicação.

## Estrutura da Camada de Interface
A organização da camada de interface pode ser algo como:

```
lib/
└── features/
    └── notas/
        └── presentation/
            ├── cubit/
            ├── pages/
            └── widgets/
```

## Componentes da Camada de Interface
### 1. Páginas

As páginas são os widgets principais que compõem a interface. Elas representam telas completas, como uma lista de notas ou o editor de Markdown. Cada página interage com um `Cubit` (ou `BLoC`) para acessar e exibir os dados.

Exemplo: Página de Notas
```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import '../cubit/nota_cubit.dart';

class NotaPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Minhas Notas'),
        actions: [
          IconButton(
            icon: Icon(Icons.add),
            onPressed: () {
              // Navegar para a página de criação de nota
              Navigator.pushNamed(context, '/editarNota');
            },
          ),
        ],
      ),
      body: BlocBuilder<NotaCubit, NotaState>(
        builder: (context, state) {
          if (state is NotaLoading) {
            return Center(child: CircularProgressIndicator());
          } else if (state is NotaLoaded) {
            return ListView.builder(
              itemCount: state.notas.length,
              itemBuilder: (context, index) {
                return NotaCard(nota: state.notas[index]);
              },
            );
          } else if (state is NotaError) {
            return Center(child: Text(state.mensagem));
          }
          return Center(child: Text('Nenhuma nota encontrada.'));
        },
      ),
    );
  }
}
```

Explicação:
* A página usa `BlocBuilder` para observar o `NotaCubit` e reconstruir a interface com base no estado.
* Dependendo do estado, ela exibe um loader, uma lista de notas ou uma mensagem de erro.

### 2. Widgets
Os widgets são componentes reutilizáveis que compõem as páginas. Eles encapsulam a lógica de exibição de partes menores da interface.

Exemplo: Widget NotaCard
```dart
import 'package:flutter/material.dart';
import '../../domain/entities/nota.dart';

class NotaCard extends StatelessWidget {
  final Nota nota;

  const NotaCard({required this.nota});

  @override
  Widget build(BuildContext context) {
    return Card(
      child: ListTile(
        title: Text(nota.titulo),
        subtitle: Text(
          nota.conteudo.length > 50
              ? '${nota.conteudo.substring(0, 50)}...'
              : nota.conteudo,
        ),
        onTap: () {
          Navigator.pushNamed(context, '/editarNota', arguments: nota);
        },
      ),
    );
  }
}
```

Explicação:
* `NotaCard` exibe o título e uma prévia do conteúdo da nota.
* Quando clicado, o widget navega para a página de edição.

### 3. Renderização de Markdown

O projeto Semantica usa um widget dedicado para renderizar conteúdo Markdown.

Exemplo: Widget MarkdownViewer
```dart
import 'package:flutter/material.dart';
import 'package:flutter_markdown/flutter_markdown.dart';

class MarkdownViewer extends StatelessWidget {
  final String markdownContent;

  const MarkdownViewer({required this.markdownContent});

  @override
  Widget build(BuildContext context) {
    return Markdown(
      data: markdownContent,
      styleSheet: MarkdownStyleSheet(
        p: TextStyle(fontSize: 16.0),
        h1: TextStyle(fontSize: 24.0, fontWeight: FontWeight.bold),
      ),
    );
  }
}
```

Explicação:
O widget usa o pacote `flutter_markdown` para transformar texto Markdown em um formato visual.

## Fluxo de Interação na Camada de Interface
Cenário: Carregar e Exibir Notas

1. Usuário abre a aplicação:
   * A `NotaPage` é carregada.

2. Cubit inicia a busca por notas:
   * A página chama o método `carregarNotas` do `NotaCubit`.

3. O estado muda para `NotaLoading`.
   * Cubit retorna o estado com as notas:
   * Após carregar as notas da camada de domínio, o `NotaCubit` emite o estado `NotaLoaded`.

4. Interface exibe as notas:
   * O `BlocBuilder` detecta o novo estado e atualiza a lista de notas na interface.

## Boas Práticas para a Camada de Interface

1. Sem lógica de negócios:
   * Não misture lógica de negócios (ex.: validação de dados) na camada de interface. Isso deve ficar no domínio ou na aplicação.

2. Reutilização de Widgets:
   * Crie widgets reutilizáveis, como `NotaCard` e `MarkdownViewer`, para evitar duplicação de código.

3. Gerenciamento de Estado:
   * Use `Cubit` ou `BLoC` para gerenciar estados complexos e evitar misturar lógica de estado nos widgets.

4. Testabilidade:
   * Mantenha widgets focados na exibição para facilitar testes com ferramentas como o `WidgetTester`.

## Resumo
Na [[Clean Architecture]], a camada de interface:

* Exibe informações ao usuário (ex.: lista de notas).
* Captura interações do usuário (ex.: clicar em um botão ou editar uma nota).
* Depende da camada de aplicação para gerenciar estado e da camada de domínio para lógica de negócios.

Com essa organização, o Semantica proporciona uma interface intuitiva e flexível, enquanto mantém o código modular e de fácil manutenção.