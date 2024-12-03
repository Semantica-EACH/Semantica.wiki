# Visão Geral do Sistema de Componentes

O sistema de componentes descrito no código é uma arquitetura modular que permite a gestão e exibição de diferentes componentes em uma aplicação Flutter. Ele é composto por várias partes interconectadas que gerenciam a lógica de apresentação e estado dos componentes, bem como a interação entre a área central e a barra lateral.

## Componentes e ComponentViews

1. **Component:**
   * `Component` é uma classe abstrata que representa um componente genérico. Cada componente tem um título (`title`) e um ícone (`icon`).
   * A classe `Component` define um método abstrato `toComponentView` que deve ser implementado para retornar a view correspondente ao componente (`ComponentView`).

2. **ComponentView:**
   * `ComponentView` é uma classe abstrata que representa a view de um componente. Ela estende `StatelessWidget` e contém um componente (`Component`) associado.
   * A classe define dois métodos abstratos: `renderCentralContent` e `renderSidebarContent`, que devem ser implementados para renderizar o conteúdo específico do componente na área central e na barra lateral, respectivamente.

## Áreas Central e Lateral

1. **CentralArea:**
   * `CentralArea` é um widget que exibe o componente central. Ele usa um BlocBuilder para escutar as mudanças de estado do `ComponentCubit` e renderizar o componente central atualizado.
   * Quando o estado é atualizado para `ComponentUpdated`, o `CentralArea` obtém o `ComponentView` do componente central e o renderiza.
   * A área central também inclui botões para minimizar e fechar o componente.
2. **Sidebar:**
   * `Sidebar` é um widget que exibe a lista de componentes na barra lateral. Ele também usa um `BlocBuilder` para escutar as mudanças de estado do `ComponentCubit` e renderizar a lista de componentes atualizada.
   * Cada componente na barra lateral tem botões para expandir, maximizar e fechar. Quando expandido, o `Sidebar` renderiza o conteúdo específico do componente usando `renderSidebarContent`.

## Gerenciamento de Estado com Cubits
1. **ComponentCubit:**
   * `ComponentCubit` é um cubit responsável por gerenciar o estado dos componentes. Ele usa vários use cases (`OpenComponentUseCase`, `CloseComponentUseCase`, `MaximizeComponentUseCase`, `MinimizeComponentUseCase`) para manipular os componentes.
   * O cubit emite estados (`ComponentState`) que representam o estado atual dos componentes. O estado inicial é `ComponentInitial`, e o estado atualizado é `ComponentUpdated`, que contém a lista de componentes na barra lateral e o componente central.

## Use Cases
1. **OpenComponentUseCase:**
   * Adiciona um novo componente à área central.
2. **CloseComponentUseCase:**
   * Remove um componente da lista fornecida (barra lateral ou área central).
3. **MaximizeComponentUseCase:**
   * Remove um componente da barra lateral e o adiciona à área central.
4. **MinimizeComponentUseCase:**
   * Remove um componente da área central e o adiciona à barra lateral.

## Listas de Componentes
1. **ComponentList:**
   * `ComponentList` é uma interface que define métodos para adicionar e remover componentes.
2. **SideList:**
   * `SideList` é uma implementação de `ComponentList` que representa a lista de componentes na barra lateral. Ela permite adicionar, inserir e remover componentes.
3. **CentralStack:**
   * `CentralStack` é uma implementação de `ComponentList` que representa a pilha de componentes na área central. Ela permite adicionar e remover componentes, além de navegar entre os componentes na pilha.