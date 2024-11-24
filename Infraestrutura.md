# A Camada de Infraestrutura no Projeto Semantica

Na [[Clean Architecture]], a camada de infraestrutura é responsável por implementar as funcionalidades técnicas relacionadas ao armazenamento, manipulação e recuperação de dados. No projeto **Semantica**, os dados são armazenados e manipulados em formato **RDF** (Resource Description Framework), uma tecnologia central da web semântica que modela dados como grafos e facilita a criação de relações estruturadas.

A camada de infraestrutura conecta a aplicação aos dados em RDF, isolando os detalhes técnicos das outras camadas.

## Responsabilidades da Camada de Infraestrutura
1. **Gerenciar dados RDF:**
   * Consultar, criar, atualizar e excluir dados RDF.
   * Utilizar SPARQL para consultas complexas no grafo RDF.

2. **Converter dados RDF para entidades do domínio:**
   * Traduzir o formato RDF em **entidades** que são compreendidas pela camada de domínio.

3. **Esconder detalhes técnicos:**
   * As outras camadas (domínio e aplicação) não precisam saber que os dados estão em RDF, interagindo apenas com **repositórios** que fornecem métodos de alto nível.

## Estrutura da Camada de Infraestrutura
A organização típica dessa camada no **Semantica* seria:

```
lib/
└── features/
    └── notas/
        └── data/
            ├── models/
            ├── datasources/
            └── repositories/
```

## Componentes da Camada de Infraestrutura

### 1. Models (Conversão entre RDF e Entidade)
Os **models** convertem dados RDF para entidades do domínio (Nota) e vice-versa. Eles centralizam as regras para traduzir o formato técnico para o formato compreensível pelo domínio.

Exemplo: Modelo RDF de Nota
```dart
import '../../domain/entities/nota.dart';

class NotaRdfModel {
  final String id;
  final String titulo;
  final String conteudo; // Markdown puro.
  final DateTime dataCriacao;
  final DateTime? dataEdicao;

  NotaRdfModel({
    required this.id,
    required this.titulo,
    required this.conteudo,
    required this.dataCriacao,
    this.dataEdicao,
  });

  // Conversão de RDF para NotaRdfModel
  factory NotaRdfModel.fromRdf(Map<String, String> rdfData) {
    return NotaRdfModel(
      id: rdfData['id']!,
      titulo: rdfData['titulo']!,
      conteudo: rdfData['conteudo']!,
      dataCriacao: DateTime.parse(rdfData['dataCriacao']!),
      dataEdicao: rdfData['dataEdicao'] != null
          ? DateTime.parse(rdfData['dataEdicao']!)
          : null,
    );
  }

  // Converter NotaRdfModel para Entidade do domínio
  Nota toEntity() {
    return Nota(
      id: id,
      titulo: titulo,
      conteudo: conteudo,
      dataCriacao: dataCriacao,
      dataEdicao: dataEdicao,
    );
  }

  // Converter Entidade para NotaRdfModel
  factory NotaRdfModel.fromEntity(Nota nota) {
    return NotaRdfModel(
      id: nota.id,
      titulo: nota.titulo,
      conteudo: nota.conteudo,
      dataCriacao: nota.dataCriacao,
      dataEdicao: nota.dataEdicao,
    );
  }

  // Conversão para RDF
  Map<String, String> toRdf() {
    return {
      'id': id,
      'titulo': titulo,
      'conteudo': conteudo,
      'dataCriacao': dataCriacao.toIso8601String(),
      'dataEdicao': dataEdicao?.toIso8601String() ?? '',
    };
  }
}
```

### 2. Fontes de Dados (Data Sources)
As **fontes de dados** manipulam diretamente o grafo RDF, usando bibliotecas como RDFLib para consultas e atualizações.

Exemplo: Fonte de Dados RDF
```dart
import 'package:some_rdf_library/rdf_library.dart';
import '../models/nota_rdf_model.dart';

class RdfDataSource {
  final RdfGraph rdfGraph;

  RdfDataSource(this.rdfGraph);

  Future<List<NotaRdfModel>> getNotas() async {
    final query = """
      PREFIX : <http://semantica.com/ontology#>
      SELECT ?id ?titulo ?conteudo ?dataCriacao ?dataEdicao
      WHERE {
        ?nota a :Nota ;
              :id ?id ;
              :titulo ?titulo ;
              :conteudo ?conteudo ;
              :dataCriacao ?dataCriacao .
        OPTIONAL { ?nota :dataEdicao ?dataEdicao . }
      }
    """;

    final results = await rdfGraph.query(query);

    return results.map((result) {
      return NotaRdfModel.fromRdf({
        'id': result['id'],
        'titulo': result['titulo'],
        'conteudo': result['conteudo'],
        'dataCriacao': result['dataCriacao'],
        'dataEdicao': result['dataEdicao'],
      });
    }).toList();
  }

  Future<void> salvarNota(NotaRdfModel notaModel) async {
    final triples = {
      ':id': notaModel.id,
      ':titulo': notaModel.titulo,
      ':conteudo': notaModel.conteudo,
      ':dataCriacao': notaModel.dataCriacao.toIso8601String(),
      if (notaModel.dataEdicao != null)
        ':dataEdicao': notaModel.dataEdicao!.toIso8601String(),
    };

    rdfGraph.addTriples(triples);
  }

  Future<void> excluirNota(String id) async {
    final query = """
      PREFIX : <http://semantica.com/ontology#>
      DELETE WHERE {
        ?nota a :Nota ;
              :id "$id" ;
              ?p ?o .
      }
    """;

    await rdfGraph.update(query);
  }
}
```
### 3. Repositórios

Os repositórios combinam os dados fornecidos pelas fontes e os adaptam para o domínio. Eles implementam os contratos definidos na camada de domínio.

Exemplo: Implementação do Repositório
```dart
import '../../domain/entities/nota.dart';
import '../../domain/repositories/nota_repository.dart';
import '../datasources/rdf_data_source.dart';
import '../models/nota_rdf_model.dart';

class NotaRepositoryImpl implements NotaRepository {
  final RdfDataSource rdfDataSource;

  NotaRepositoryImpl(this.rdfDataSource);

  @override
  Future<List<Nota>> buscarNotas() async {
    final models = await rdfDataSource.getNotas();
    return models.map((model) => model.toEntity()).toList();
  }

  @override
  Future<void> salvarNota(Nota nota) async {
    final model = NotaRdfModel.fromEntity(nota);
    await rdfDataSource.salvarNota(model);
  }

  @override
  Future<void> excluirNota(String id) async {
    await rdfDataSource.excluirNota(id);
  }
}
```

### Fluxo de Dados na Camada de Infraestrutura

Cenário: Buscar Notas
1. **Aplicação chama o caso de uso `BuscarNotas`** na camada de domínio.
2. **Caso de uso solicita ao repositório `NotaRepositoryImpl`** que busque as notas.
3. **Repositório utiliza a fonte de dados `RdfDataSource`** para executar uma consulta SPARQL no grafo RDF.
4. **Fonte de dados retorna os resultados RDF**, que são convertidos em models.
5. **Repositório converte os models em entidades** e retorna à camada de domínio.

## Boas Práticas para a Camada de Infraestrutura

1. **Isolar os Detalhes do RDF:**
   * Apenas a camada de infraestrutura deve lidar diretamente com RDF e SPARQL.

2. **Centralizar Conversões:**
   * Utilize models como NotaRdfModel para todas as conversões entre RDF e o domínio.

3. **Uso Eficiente de SPARQL:**
   * Garanta que as consultas sejam otimizadas para evitar lentidão no grafo RDF.

4. **Testabilidade:**
   * Teste separadamente os repositórios e fontes de dados usando dados RDF simulados.

## Resumo
A camada de infraestrutura no Semantica:
* Lida diretamente com os dados RDF.
* Implementa os repositórios para atender aos contratos definidos no domínio.
* Converte dados entre RDF e entidades.

Com essa organização, o projeto é modular, escalável e aproveita todo o poder da web semântica.