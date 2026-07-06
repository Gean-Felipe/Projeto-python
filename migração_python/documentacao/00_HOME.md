
---

# 1. Objetivo

## 1.1 Finalidade

Desenvolver um framework de migração de documentos capaz de automatizar processos de extração, transformação, normalização e carga (ETL), reduzindo atividades manuais e permitindo a reutilização do código em diferentes projetos de migração.

O framework deverá ser independente do sistema de origem, permitindo a migração de diferentes plataformas para um único sistema de destino (Edocman).

---

# 2. Escopo

O framework será responsável por:

- Conectar-se ao banco de dados de origem;
- Executar consultas SQL;
- Extrair dados para DataFrames do Pandas;
- Descobrir automaticamente categorias;
- Normalizar informações;
- Construir hierarquias;
- Inserir categorias no destino;
- Migrar documentos;
- Criar relacionamentos entre documentos e categorias;
- Gerar relatórios e logs.

O framework **não será responsável** pela criação do banco de dados de destino.

---

# 3. Objetivos

- Automatizar migrações.
- Reduzir atividades manuais.
- Eliminar dependência de Excel.
- Diminuir erros.
- Reutilizar código.
- Facilitar futuras migrações.

---

# 4. Problema Atual

Atualmente o processo apresenta diversas atividades manuais.

## Principais problemas

- Comparação manual de categorias;
- Uso intenso de Excel;
- Ajuste manual de `parent_id`;
- Relacionamentos criados manualmente;
- Validações manuais;
- Alto tempo gasto por cliente.

---

# 5. Visão Geral da Solução

```text
Banco Origem
      │
      ▼
Extração SQL
      │
      ▼
DataFrames
      │
      ▼
Descoberta das Categorias
      │
      ▼
Normalização
      │
      ▼
Construção da Hierarquia
      │
      ▼
Validação
      │
      ▼
Inserção das Categorias
      │
      ▼
MAP_CAT
      │
      ▼
Migração Documentos
      │
      ▼
Relacionamento Documento × Categoria
      │
      ▼
Relatório Final
```

---

# 6. Requisitos Funcionais

## RF001 - Conexão

O framework deverá conectar-se ao banco de origem utilizando parâmetros configuráveis.

---

## RF002 - Execução de SQL

O framework deverá executar consultas SQL armazenadas em arquivos externos.

---

## RF003 - Extração

Os dados extraídos deverão ser carregados em DataFrames do Pandas.

---

## RF004 - Descoberta de Categorias

O framework deverá identificar categorias independentemente da estrutura utilizada pelo sistema de origem.

Exemplos:

- tabela de categorias;
- storage_path;
- campo texto;
- regra personalizada.

---

## RF005 - Normalização

O framework deverá permitir:

- Trim;
- Upper;
- Lower;
- Title Case;
- Slug;
- Datas;
- Remoção de caracteres especiais;
- Remoção de acentos;
- Alias.

---

## RF006 - Construção da Hierarquia

O framework deverá construir automaticamente a árvore de categorias.

---

## RF007 - Inserção

O framework deverá inserir categorias no Edocman.

---

## RF008 - MAP_CAT

Após inserir as categorias, deverá gerar automaticamente uma tabela de relacionamento entre origem e destino.

---

## RF009 - Migração de Documentos

O framework deverá migrar documentos utilizando SQL parametrizado.

---

## RF010 - Relacionamentos

O framework deverá preencher automaticamente a tabela:

- GWS_edocman_document_category

---

## RF011 - Validação

O framework deverá validar:

- Categorias duplicadas;
- Categorias órfãs;
- Documentos sem categoria;
- Datas inválidas;
- Campos obrigatórios.

---

## RF012 - Relatórios

O framework deverá gerar:

- Quantidade migrada;
- Erros;
- Avisos;
- Tempo de execução.

---

# 7. Requisitos Não Funcionais

## RNF001

O framework deverá ser reutilizável.

---

## RNF002

Novos clientes deverão ser adicionados sem alterar o núcleo do sistema.

---

## RNF003

Toda configuração deverá estar em arquivos externos.

---

## RNF004

Todas as etapas deverão gerar logs.

---

## RNF005

A migração deverá ser reexecutável.

---

## RNF006

Cada módulo deverá possuir apenas uma responsabilidade.

---

# 8. Arquitetura Conceitual

```text
Framework
│
├── Configuração
├── Banco de Dados
├── Extração
├── Discovery
├── Normalização
├── Hierarquia
├── Validação
├── Mapeamento
├── Exportação
├── Logs
└── Relatórios
```

---

# 9. Princípios de Desenvolvimento

## Reutilização

Nenhum código deverá ser desenvolvido para um único cliente.

---

## Configuração acima de Código

Toda personalização deverá ocorrer através de arquivos de configuração.

---

## Modularização

Cada módulo deverá possuir apenas uma responsabilidade.

---

## Baixo Acoplamento

Os módulos deverão possuir o menor número possível de dependências.

---

## Alta Coesão

Cada módulo deverá executar apenas tarefas relacionadas ao seu domínio.

---

## Padronização

Todos os extratores deverão produzir a mesma estrutura de dados.

---

# 10. Resultado Esperado

Ao final do projeto, o framework deverá permitir executar uma migração completa apenas alterando os arquivos de configuração do cliente, reutilizando toda a infraestrutura de código desenvolvida.

---

# Histórico de Versões

| Versão | Data       | Autor | Descrição            |
| ------ | ---------- | ----- | -------------------- |
| 1.0    | Julho/2026 | Gean  | Criação do documento |
