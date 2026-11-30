# Proveniência da curadoria do Derm1M usada no TCC

Esta pasta guarda apenas os metadados da curadoria do subconjunto de hanseníase
do Derm1M (Yan et al., ICCV 2025). As imagens não são versionadas.

## Números citados no Capítulo 4

- Candidatas baixadas do Derm1M v2: 1324 imagens.
- Situação na triagem: {'confirmada': 371, 'revisar': 388, 'excluida': 565}.
- Confirmadas: 371, todas de fontes com legenda escrita pelos autores
  (livros e artigos): {'textbook_english': 178, 'pubmed_english': 116, 'textbook_fail': 31, 'pubmed_fail': 28, 'textbook_chinese': 18}. Vídeos do YouTube, fóruns e redes sociais
  foram excluídos pela regra 4 do README.
- Modalidade visual das confirmadas: {'foto clinica': 343, 'dermatoscopia': 21, 'histopatologia/microscopia': 4, 'ilustracao': 3}. As 343 fotografias
  clínicas são as elegíveis para o treino.

## Arquivos

- `README.md`: regras de confirmação, copiado da pasta de curadoria original.
- `triagem_candidatas.csv`: decisão por candidata (situação, motivos,
  modalidade visual, quase duplicatas, SHA-256 da imagem).
- `Derm1M_v2_pretrain.csv`, `concept.csv`, `ontology.json`: linhas originais do
  Derm1M para as 371 confirmadas, sem alteração.
- `SHA256SUMS`: hashes destes arquivos.

## Pendências

- O script que gerou `triagem_candidatas.csv` não foi preservado; a regra está
  descrita no README e cada decisão está registrada por arquivo.
- Há uma segunda auditoria do Derm1M feita por um dos autores (312 arquivos,
  com vídeos do YouTube), registrada fora deste repositório
  (`outputs/auditoria-derm1m-panderm/RELATORIO.md`). A curadoria oficial do
  TCC é a desta pasta; a outra deve ser versionada aqui ou descartada, com a
  diferença explicada.
