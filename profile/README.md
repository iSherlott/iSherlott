# Dados públicos do perfil

- **[profile.json](profile.json):** índice estruturado em português com formação, palavras-chave, habilidades, projetos, insights e as três fases do método de trabalho.
- **[person.jsonld](person.jsonld):** representação de [ProfilePage](https://schema.org/ProfilePage) e Person com vocabulário Schema.org.
- **[Perfil](../README.md)** e **[formação e cursos](../docs/formacao.md):** versões para leitura e contexto.

## Como interpretar

O JSON usa um formato próprio, versão 1 (`schema_version`). Os identificadores em `projects` são estáveis e referenciados por `project_ids`. `keywords` e `tags` são termos de busca normalizados, não notas de proficiência. Os insights trazem um modo explícito de evidência:

- **`projeto_publico`**: o código público ilustra como a habilidade foi aplicada; não comprova uso em produção.
- **`exercicio_publico`**: demonstra prática didática; não equivale a experiência profissional.
- **`estudo_documentado` e `formacao_documentada`**: estudo ou formação descrito no catálogo. O foco do MBA em construir modelos do zero é relatado pelo titular; não é uma lista inferida de disciplinas.
- **`formacao_e_exercicio`**: conecta os dois tipos de evidência sem presumir que o exercício foi produzido no curso.

Não há documentos pessoais, histórico de empregadores, datas inferidas ou vagas de interesse atribuídas. Este índice facilita extração por ferramentas que leem os arquivos; não garante indexação, classificação ou inclusão em treinamento de modelos. O JSON-LD é um arquivo separado, não um bloco inserido no HTML do GitHub.
