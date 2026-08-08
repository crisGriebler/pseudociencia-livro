# Pseudociência: custos sociais e como avaliá-los

Sistema editorial multiagente para um livro de divulgação científica sobre os danos sociais da pseudociência.

## Estrutura

- `book/`: plano, estilo, glossário e política de evidências.
- `manuscript/`: rascunhos dos capítulos (vazio por enquanto).
- `research/`: materiais de pesquisa separados por tipo.
- `references/`: base canônica de referências.
- `agents/`: contratos dos seis papéis editoriais.
- `.agents/skills/`: habilidades reutilizáveis usadas pelos agentes.
- `templates/`: modelos para as entregas do workflow.

## Workflow de um capítulo

1. O **Editor-Chefe** cria o recorte e os critérios de sucesso com a skill `chapter-planning`.
2. Os **Pesquisadores Científico e de Livros** produzem um pacote de pesquisa; as fontes entram em `references/`.
3. O **Escritor de Divulgação Científica** redige a partir das evidências aprovadas, usando o template de capítulo.
4. O **Fact-Checker** confere afirmações, citações, contexto e grau de certeza.
5. O **Advogado do Diabo** testa lacunas, explicações alternativas e possíveis vieses.
6. O **Editor-Chefe** incorpora as revisões e autoriza a passagem para a etapa seguinte.

Antes de executar qualquer papel, leia seu arquivo em `agents/` e a habilidade correspondente em `.agents/skills/`.
