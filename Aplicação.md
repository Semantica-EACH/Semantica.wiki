# A Camada de Aplicação na Clean Architecture

A camada de aplicação (ou Application Layer) é responsável por conectar a lógica central da aplicação (camada de domínio) à interface do usuário (camada de apresentação). Ela gerencia o estado da aplicação e coordena as interações entre os casos de uso e a interface.

No contexto do Semantica, a camada de aplicação:

* Gerencia estados relacionados às páginas Markdown.
* Interage com os casos de uso da camada de domínio para executar operações como carregar e salvar páginas.
* Transforma resultados do domínio em estados compreensíveis pela interface do usuário.

## Objetivo da Camada de Aplicação

* Atuar como um intermediário entre o domínio e a interface.
* Gerenciar estado de curto prazo (ex.: carregamento de dados ou erros).
* Garantir que a interface do usuário receba os dados no formato correto.

## Estrutura da Camada de Aplicação
No **Semantica**, a camada de aplicação é organizada utilizando o **Cubit**, uma ferramenta do pacote Flutter Bloc, para gerenciar estados de forma eficiente e reativa.

Principais Componentes:
* Cubit (Gerenciador de Estado):
  * Lida com a lógica de estado, como alternar entre os modos de visualização e edição.
  * Interage diretamente com os casos de uso para executar ações específicas.
* Estados:
  * Representam diferentes situações, como "modo de edição", "visualização" ou "erro".

## Componentes da Camada de Aplicação

A camada de aplicação no Flutter é comumente implementada usando ferramentas como **Cubit** (ou **BLoC**). Esses componentes:

* Observam mudanças nos estados.
* Chamam os casos de uso para executar ações.
* Notificam a interface quando o estado muda.

### 1. Cubit: Gerenciador de Estado

Um **Cubit** é uma classe que gerencia o estado e emite mudanças para a interface. Ele interage diretamente com os casos de uso e transforma os resultados para exibição.

Exemplo de um Cubit:

```dart
class PageCubit extends Cubit<PageState> {
  final Page page;
  final SavePageContentUseCase savePageContentUseCase;

  PageCubit({required this.page, required this.savePageContentUseCase})
      : super(PageViewing());

  void enterEditMode() {
    emit(PageEditing());
  }

  void exitEditMode(String newContent) async {
    page.content = newContent;
    await savePageContentUseCase.call(page);
    emit(PageViewing());
  }

  void returnToViewing() {
    emit(PageViewing());
  }
}
```

Responsabilidades do `PageCubit`
* Gerenciar Estados:
  * Alterna entre `PageViewing` (visualização) e `PageEditing` (edição).
* Interagir com Casos de Uso:
  * Usa o `SavePageContentUseCase` para salvar alterações no conteúdo.
* Notificar a Interface:
  * Emite estados específicos para informar à interface sobre mudanças, como entrada no modo de edição.

### 2. Estados
Um Cubit utiliza estados para informar à interface o que está acontecendo.

Exemplo no Semantica:

```dart
abstract class PageState {}

class PageViewing extends PageState {}

class PageEditing extends PageState {}
```

Explicação:
* `PageViewing`: Indica que a página está no modo de visualização.
* `PageEditing`: Indica que a página está sendo editada.

## Fluxo de Dados na Camada de Aplicação
1. Usuário Interage com a Interface:

   * O usuário aciona uma ação (por exemplo, entrar no modo de edição).

2. Cubit:

   * O `PageCubit` recebe a solicitação e executa a lógica apropriada (por exemplo, alternar para `PageEditing`).

3. Casos de Uso:

   * Durante certas ações, o `PageCubit` chama os casos de uso (como `SavePageContentUseCase`) para interagir com o domínio.

4. Atualização o Estado:

   * O `PageCubit` emite um novo estado, que é capturado pela interface.

5. Interface:

   * Reage ao novo estado e atualiza a exibição (por exemplo, exibe o editor de texto).



## Benefícios da Camada de Aplicação
1. Gerenciamento Centralizado do Estado:

   * Todo o estado relacionado às páginas Markdown é gerenciado pelo `PageCubit`, facilitando a manutenção e o rastreamento.

2. Separação de Responsabilidades:

   * A camada de aplicação é responsável por gerenciar estado e interagir com o domínio, enquanto a interface apenas reage aos estados.

3. Facilidade de Testes:

   * É simples testar Cubits isoladamente, verificando se eles emitem os estados corretos para diferentes entradas.

## Resumo

Na [[Clean Architecture]], a camada de aplicação:

* Atua como um **controlador de estado**, usando ferramentas como Cubit ou BLoC.
* Coordena a comunicação entre a interface e os casos de uso na camada de domínio.
* Garante que a interface do usuário responda de forma consistente a mudanças de estado.

Com essa organização, o Semantica será um sistema robusto, com código modular e fácil de testar, garantindo uma experiência fluida para o usuário.




