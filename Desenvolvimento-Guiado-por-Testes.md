# Desenvolvimento Guiado por Testes (TDD) em Flutter

O **Desenvolvimento Guiado por Testes (TDD)** é uma metodologia de programação que consiste em escrever testes antes de implementar o código funcional. No contexto do Flutter, o TDD ajuda a criar aplicativos confiáveis, modularizados e fáceis de manter.

## Por Que Usar TDD em Flutter?

* **Qualidade de código:** Força você a pensar nos requisitos antes de começar a codificar.
* **Prevenção de erros:** Reduz bugs ao garantir que o código implementado atenda aos critérios especificados pelos testes.
* **Manutenção segura:** Permite refatorar o código sem medo de introduzir problemas, já que os testes verificam a funcionalidade.
* **Documentação viva:** Os testes servem como especificação técnica que descreve o comportamento esperado da aplicação.

## Ciclo do TDD
O TDD segue três etapas simples:

1. **Red:** Escreva um teste que falhe (porque a funcionalidade ainda não foi implementada).
2. **Green:** Escreva o código mínimo necessário para passar no teste.
3. **Refactor:** Melhore o código mantendo os testes verdes (passando).

## Estrutura de Testes no Flutter
No Flutter, você pode realizar diferentes tipos de testes:

1. **Testes de Unidade:**
   * Testam uma única função, método ou classe isoladamente.
   * Garantem que a lógica de negócios funcione corretamente.

2. **Testes de Widget:**
   * Verificam widgets individuais e como eles interagem com outros widgets.
   * Útil para testar a interface e a integração com o estado.

3. **Testes de Integração:**
   * Testam o aplicativo como um todo, simulando interações do usuário.

No TDD, geralmente começamos com testes de unidade e depois expandimos para testes de widget e integração.

## Configuração de TDD no Flutter

1. Adicione o pacote de teste no arquivo pubspec.yaml:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  mocktail: ^0.3.0 # Para mocks nos testes de unidade
```

2. Certifique-se de que o diretório `test/` está criado no seu projeto. Todos os arquivos de teste serão colocados aqui.

## Exemplo de TDD em Flutter

Cenário: Testar a Lógica de Negócios

Vamos criar um caso de uso simples no projeto Semantica: o usuário pode buscar notas salvas.

### 1. Escreva o Teste Primeiro (Red)
Crie um arquivo de teste: `test/buscar_notas_test.dart`.

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:semantica/features/notas/domain/entities/nota.dart';
import 'package:semantica/features/notas/domain/repositories/nota_repository.dart';
import 'package:semantica/features/notas/domain/usecases/buscar_notas.dart';

// Mock para o repositório
class MockNotaRepository extends Mock implements NotaRepository {}

void main() {
  late MockNotaRepository mockRepository;
  late BuscarNotas buscarNotas;

  setUp(() {
    mockRepository = MockNotaRepository();
    buscarNotas = BuscarNotas(mockRepository);
  });

  test('Deve retornar uma lista de notas do repositório', () async {
    // Dados simulados
    final notasSimuladas = [
      Nota(
        id: '1',
        titulo: 'Nota 1',
        conteudo: 'Conteúdo da nota 1',
        dataCriacao: DateTime.now(),
      ),
    ];

    // Configuração do mock
    when(() => mockRepository.buscarNotas())
        .thenAnswer((_) async => notasSimuladas);

    // Chamada ao caso de uso
    final resultado = await buscarNotas();

    // Validação
    expect(resultado, notasSimuladas);
    verify(() => mockRepository.buscarNotas()).called(1);
  });
}
```

O que acontece?

Esse teste falha inicialmente, porque o caso de uso BuscarNotas ainda não está implementado.

### 2. Implemente o Código (Green)
Crie o caso de uso `BuscarNotas` na camada de domínio.

Arquivo: `lib/features/notas/domain/usecases/buscar_notas.dart`

```dart
import '../entities/nota.dart';
import '../repositories/nota_repository.dart';

class BuscarNotas {
  final NotaRepository repository;

  BuscarNotas(this.repository);

  Future<List<Nota>> call() async {
    return await repository.buscarNotas();
  }
}
```

O que acontece agora?
O teste passa, porque o caso de uso retorna exatamente o que o mock do repositório fornece.

### 3. Refatore o Código (Refactor)

* Garanta que o caso de uso está claro e coeso.
* Adicione comentários ou documentação, se necessário.
* Não altere o comportamento funcional.

**Resultado Final:** O caso de uso está implementado, e o teste verifica que ele funciona conforme esperado.

## Expandindo para Testes de Widget
Depois de testar a lógica de negócios, você pode avançar para testar widgets que utilizam o caso de uso.

Exemplo: Teste a exibição de uma lista de notas em um widget.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:semantica/features/notas/presentation/cubit/nota_cubit.dart';
import 'package:semantica/features/notas/presentation/pages/nota_page.dart';
import 'package:semantica/features/notas/domain/entities/nota.dart';

class MockNotaCubit extends Mock implements NotaCubit {}

void main() {
  late MockNotaCubit mockCubit;

  setUp(() {
    mockCubit = MockNotaCubit();
  });

  testWidgets('Deve exibir uma lista de notas carregadas', (WidgetTester tester) async {
    // Dados simulados
    final notasSimuladas = [
      Nota(
        id: '1',
        titulo: 'Nota 1',
        conteudo: 'Conteúdo da nota 1',
        dataCriacao: DateTime.now(),
      ),
    ];

    // Configuração do cubit
    when(() => mockCubit.state).thenReturn(NotaLoaded(notasSimuladas));

    // Renderizar o widget
    await tester.pumpWidget(
      MaterialApp(
        home: BlocProvider<NotaCubit>(
          create: (_) => mockCubit,
          child: NotaPage(),
        ),
      ),
    );

    // Verificar se as notas aparecem na tela
    expect(find.text('Nota 1'), findsOneWidget);
    expect(find.text('Conteúdo da nota 1'), findsNothing); // Exibe apenas o título
  });
}
```

## Boas Práticas para TDD no Flutter
1. Comece com testes de unidade:
   * Eles são rápidos de executar e ajudam a validar a lógica de negócios.

2. Adicione testes de widget:
   * Garanta que a interface responda corretamente a mudanças de estado.

3. Priorize cenários críticos:
   * Concentre os testes em partes do sistema que têm maior impacto no usuário ou maior risco de bugs.

4. Teste erros e exceções:
   * Certifique-se de que o sistema lida corretamente com falhas (ex.: conexão perdida).

5. Automatize testes de integração:
   * Use o flutter_driver ou integration_test para simular interações completas no aplicativo.

## Resumo
O **TDD em Flutter** ajuda a criar aplicações robustas e bem estruturadas. O fluxo básico é:
1. Escreva o teste primeiro (defina o comportamento esperado).
2. Implemente o código para passar no teste.
3. Refatore para melhorar o código.

Com testes de unidade, widget e integração, você pode garantir que cada camada da aplicação funcione corretamente, resultando em um sistema confiável e fácil de manter.









Chats do espaço de trabalho Monitor do Debate Político não são usados para treinar nossos modelos. O ChatGPT pode cometer erros.