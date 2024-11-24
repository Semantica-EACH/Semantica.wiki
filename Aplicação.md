# A Camada de Aplicação na Clean Architecture

A camada de aplicação (ou Application Layer) é responsável por conectar a lógica central da aplicação (camada de domínio) à interface do usuário (camada de apresentação). Ela gerencia o estado da aplicação e coordena as interações entre os casos de uso e a interface.

No contexto do **Semantica**, a camada de aplicação:

* Gerencia o estado das operações relacionadas às notas.
* Interage com os **casos de uso** para executar ações no sistema.
* Organiza e transforma os resultados do domínio para exibição na interface do usuário.

## Objetivo da Camada de Aplicação

* Atuar como um intermediário entre o domínio e a interface.
* Gerenciar estado de curto prazo (ex.: carregamento de dados ou erros).
* Garantir que a interface do usuário receba os dados no formato correto.

## Estrutura da Camada de Aplicação
No *Semantica*, a camada de aplicação pode ser organizada da seguinte forma:

```
lib/
└── features/
    └── notas/
        └──  presentation/ 
            ├── cubit/
            └── pages/
```

A camada de aplicação está dentro do diretório `presentation/cubit`, que gerencia o estado e fornece dados para os widgets.

## Componentes da Camada de Aplicação

A camada de aplicação no Flutter é comumente implementada usando ferramentas como **Cubit** (ou **BLoC**). Esses componentes:

* Observam mudanças nos estados.
* Chamam os casos de uso para executar ações.
* Notificam a interface quando o estado muda.

### 1. Cubit: Gerenciador de Estado

Um **Cubit** é uma classe que gerencia o estado e emite mudanças para a interface. Ele interage diretamente com os casos de uso e transforma os resultados para exibição.

Exemplo de um Cubit:

```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import '../../domain/entities/nota.dart';
import '../../domain/usecases/buscar_notas.dart';

part 'nota_state.dart';

class NotaCubit extends Cubit<NotaState> {
  final BuscarNotas buscarNotas;

  NotaCubit(this.buscarNotas) : super(NotaInitial());

  Future<void> carregarNotas() async {
    emit(NotaLoading());
    try {
      final notas = await buscarNotas();
      emit(NotaLoaded(notas));
    } catch (e) {
      emit(NotaError("Erro ao carregar notas."));
    }
  }
}
```

Explicação:

* **Construtor:** Recebe o caso de uso BuscarNotas, que lida com a lógica de negócios.
* **Método `carregarNotas`:**
  1. Altera o estado para NotaLoading para indicar que os dados estão sendo carregados.
  2. Chama o caso de uso buscarNotas.
  3. Atualiza o estado para NotaLoaded com a lista de notas ou para NotaError em caso de falha.

### 2. Estados
Um Cubit utiliza estados para informar à interface o que está acontecendo.

Exemplo de Estados para `NotaCubit`:

```dart
part of 'nota_cubit.dart';

abstract class NotaState {}

class NotaInitial extends NotaState {}

class NotaLoading extends NotaState {}

class NotaLoaded extends NotaState {
  final List<Nota> notas;

  NotaLoaded(this.notas);
}

class NotaError extends NotaState {
  final String mensagem;

  NotaError(this.mensagem);
}
```

Explicação:
* `NotaInitial`: Estado inicial, antes de qualquer ação.
* `NotaLoading`: Estado enquanto as notas estão sendo carregadas.
* `NotaLoaded`: Estado quando as notas foram carregadas com sucesso.
* `NotaError`: Estado em caso de erro ao carregar notas.

## Fluxo de Dados na Camada de Aplicação
1. Usuário Interage com a Interface:

   * Um botão na interface chama o método `carregarNotas` no `NotaCubit`.

2. Cubit Invoca o Caso de Uso:

   * O `NotaCubit` chama o caso de uso `BuscarNotas` na camada de domínio.

3. Caso de Uso Retorna os Dados:

   * O caso de uso interage com o repositório e retorna a lista de notas.

4. Cubit Atualiza o Estado:

   * O `NotaCubit` emite um novo estado (`NotaLoaded` ou `NotaError`).

5. Interface Reage ao Estado:

   * Widgets como `BlocBuilder` são atualizados automaticamente com base no novo estado.

### Como o Cubit Interage com a Interface

O `BlocBuilder` é um widget que constrói a interface com base no estado atual.

Exemplo na Interface:

```dart
BlocBuilder<NotaCubit, NotaState>(
  builder: (context, state) {
    if (state is NotaLoading) {
      return Center(child: CircularProgressIndicator());
    } else if (state is NotaLoaded) {
      return ListView.builder(
        itemCount: state.notas.length,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text(state.notas[index].titulo),
          );
        },
      );
    } else if (state is NotaError) {
      return Center(child: Text(state.mensagem));
    }
    return Center(child: Text("Nenhuma nota encontrada."));
  },
);
```

Explicação:
* Quando o estado é `NotaLoading`, exibe um loader.
* Quando o estado é `NotaLoaded`, exibe a lista de notas.
* Quando o estado é `NotaError`, exibe uma mensagem de erro.
* No estado inicial, exibe uma mensagem padrão.

## Benefícios da Camada de Aplicação
1. Gerenciamento Centralizado do Estado:

   * Todo o estado relacionado às notas é controlado pelo NotaCubit, facilitando o rastreamento e depuração.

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




