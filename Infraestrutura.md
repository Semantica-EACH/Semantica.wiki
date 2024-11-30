# A Camada de Infraestrutura no Projeto Semantica

Na [[Clean Architecture]], a camada de infraestrutura é responsável por implementar as funcionalidades técnicas relacionadas ao armazenamento, manipulação e recuperação de dados.  No projeto **Semantica**, essa camada é híbrida, utilizando duas abordagens principais:

1. RDF (Resource Description Framework):
  * Um modelo semântico de dados baseado em grafos que permite consultas estruturadas e relacionamentos complexos usando SPARQL.

2. Arquivos:
  * Um método direto para gerenciar páginas Markdown armazenadas localmente, utilizando o sistema de arquivos para leitura e escrita.

A camada de infraestrutura conecta a aplicação aos dados em RDF, isolando os detalhes técnicos das outras camadas.

## Responsabilidades da Camada de Infraestrutura
1. **Gerenciar dados RDF e manipular arquivos locais:**
   * Consultar, criar, atualizar e excluir dados RDF.
   * Utilizar SPARQL para consultas complexas no grafo RDF.
   * Gerenciar leitura e escrita de arquivos Markdown.
   * Extrair informações dos arquivos, como título, conteúdo e metadados.

2. **Converter dados RDF para entidades do domínio:**
   * Traduzir o formato RDF em **entidades** que são compreendidas pela camada de domínio.

3. **Esconder detalhes técnicos:**
   * As outras camadas (domínio e aplicação) não precisam saber que os dados estão em RDF, interagindo apenas com **repositórios** que fornecem métodos de alto nível.

## Estrutura da Camada de Infraestrutura
A organização típica dessa camada no **Semantica* seria:

```
lib/
└── features/
    └── page/
        └── data/
            ├── models/
            ├── datasources/
            └── repositories/
```

* **Models:** Fazem a conversão entre formatos técnicos (RDF, arquivos) e entidades do domínio.
* **Datasources:** Manipulam diretamente as fontes de dados (grafos RDF e arquivos).
* **Repositories:** Implementam os contratos definidos no domínio e combinam dados de diferentes fontes.

## Componentes da Camada de Infraestrutura

### 1. Models (Conversão entre RDF e Entidade)
Os **models** convertem dados RDF para entidades do domínio (Nota) e vice-versa. Eles centralizam as regras para traduzir o formato técnico para o formato compreensível pelo domínio.


### 2. Fontes de Dados (Data Sources)
As **fontes de dados** manipulam diretamente o grafo RDF, usando bibliotecas como RDFLib para consultas e atualizações.

Exemplo:
```dart
import 'dart:io';
import 'package:path/path.dart' as p;
import 'package:semantica/features/pages/domain/entities/page.dart';

typedef FileFactory = File Function(String path);

class PageLoader {
  final FileFactory fileFactory;

  PageLoader({FileFactory? fileFactory})
      : fileFactory = fileFactory ?? ((path) => File(path));

  Future<Page> loadPage(String path) async {
    try {
      final file = fileFactory(path);

      // Verifica se o arquivo existe
      if (!await file.exists()) {
        throw Exception('Arquivo não encontrado: $path');
      }

      // Lê o conteúdo do arquivo
      final content = await file.readAsString();

      // Extrai o título (nome do arquivo sem extensão)
      final title = p.basenameWithoutExtension(path);

      // Obtém o timestamp (data de criação do arquivo)
      final timestamp = await file.lastModified();

      // Retorna uma instância de Page
      return Page(
        path: path,
        title: title,
        timestamp: timestamp,
        metadata: [],
        content: content,
      );
    } catch (e) {
      throw Exception('Erro ao carregar o arquivo: $e');
    }
  }
}
```

### 3. Repositórios

Os repositórios combinam os dados fornecidos pelas fontes e os adaptam para o domínio. Eles implementam os contratos definidos na camada de domínio.

Exemplo: Implementação do Repositório
```dart
class PageRepositoryImpl implements PageRepository {
  final FileDataSource fileDataSource;

  PageRepositoryImpl(this.fileDataSource);

  @override
  Future<Page> getPage(String path) async {
    final model = await fileDataSource.loadPage(path);
    return model.toEntity();
  }

  @override
  Future<void> savePageContent(Page page) async {
    await fileDataSource.savePage(page.path, page.content);
  }
}
```

### Fluxo de Dados na Camada de Infraestrutura

Cenário: Carregar uma Página Markdown

1. O caso de uso na camada de aplicação solicita uma página ao `PageRepositoryImpl`.
2. O repositório chama o `FileDataSource` para carregar o arquivo do sistema de arquivos.
3. O datasource retorna um `PageModel`, que é convertido em uma entidade Page pelo repositório.
4. A entidade é retornada à camada de aplicação.

## Resumo

A camada de infraestrutura no Semantica:

* Integra dados RDF e arquivos Markdown, permitindo flexibilidade e robustez.
* Implementa repositórios que conectam os casos de uso às fontes de dados.
* Isola os detalhes técnicos das outras camadas, garantindo manutenibilidade.

Essa abordagem híbrida permite que o sistema seja escalável e adaptável a diferentes necessidades, enquanto mantém a lógica de domínio e aplicação desacoplada dos detalhes técnicos.




