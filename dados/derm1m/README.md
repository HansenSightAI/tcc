# Derm1M: imagens de hanseníase confirmadas

Subconjunto das 1.324 imagens candidatas a hanseníase baixadas do Derm1M v2
(`Derm1M-leprosy-candidatas.zip`), com as **371 imagens cujo diagnóstico de
hanseníase está confirmado pela fonte**.

**Licença:** o Derm1M é distribuído sob CC BY-NC 4.0 (uso não comercial, com
atribuição a Yan et al., ICCV 2025, arXiv:2503.14911).

## Nada foi alterado

- **Imagens:** copiadas byte a byte, com a mesma data e as mesmas permissões. O
  SHA-256 de cada cópia confere com o arquivo extraído do zip, e o zip passou no
  teste de integridade (`unzip -t`).
- **Estrutura e nomes:** a estrutura de pastas e os nomes de arquivo são os do
  Derm1M (`imagens/pubmed/...`, `imagens/edu/...` etc.). Por isso a coluna
  `filename` dos CSVs continua valendo, com o prefixo `imagens/`.
- **`Derm1M_v2_pretrain.csv` e `concept.csv`:** trazem só as linhas das 371
  imagens, com o texto original de cada linha. Nenhum campo, aspa, quebra de
  linha ou BOM foi reescrito.
- **`ontology.json`:** cópia idêntica.
- **`triagem_candidatas.csv`:** é o **único arquivo novo**. Ele registra a
  decisão sobre cada uma das 1.324 candidatas.

## O que conta como "confirmada"

O Derm1M não tem um campo de confirmação clínica. O rótulo de cada imagem
(`disease_label`) foi extraído do texto que acompanha a imagem na fonte
original. Por isso, uma imagem foi considerada confirmada quando valem as
quatro regras abaixo.

1. O `disease_label` do Derm1M nomeia hanseníase como diagnóstico único: uma
   forma (TT, BT, BB, BL, LL, indeterminada, histoide, Lúcio...) ou uma reação
   hansênica.
2. O rótulo não tem marcador de incerteza (*probable*, *possible*,
   *suspicious*...).
3. A legenda não tem marcador de incerteza, negação ou diagnóstico diferencial
   (*may be*, *differential*, *mimic*, *mistaken*, *rule out*, "?"...).
4. A fonte tem legenda escrita pelos autores: artigos científicos (`pubmed_*`)
   ou livros-texto de dermatologia (`textbook_*`).

### Fontes que ficaram fora

- **YouTube:** as legendas foram geradas a partir da narração de vídeos.
- **IIYI:** é um fórum chinês, com casos discutidos por usuários.
- **Twitter:** postagens.

| Situação | Imagens |
|---|---|
| Confirmada | 371 |
| A revisar (rótulo de hanseníase, mas falha em alguma regra) | 388 |
| Excluída (o rótulo do Derm1M não é hanseníase) | 565 |

**Por que ficaram em "revisar":** a maioria (367) por vir de fonte não curada,
70 por incerteza ou diferencial na legenda, 64 por combinar hanseníase com outra
condição no rótulo e 7 por rótulo incerto. Uma imagem pode ter mais de um
motivo.

## Conferência visual das 371

Todas as 371 imagens foram olhadas em miniatura. A coluna `modalidade_visual` de
`triagem_candidatas.csv` registra o tipo de imagem:

| Modalidade | Imagens |
|---|---|
| Foto clínica | 343 |
| Dermatoscopia (inclui 4 de unha com dermatoscópio Dino-Lite) | 21 |
| Histopatologia ou esfregaço (microscopia) | 4 |
| Ilustração esquemática | 3 |

Há dois pares de **quase-duplicatas**: a mesma foto em duas fontes ou formatos.
Elas estão marcadas na coluna `quase_duplicata_de`. Não há duplicatas exatas
(mesmo SHA-256).

## Limitações

- **A confirmação é da fonte, não do Derm1M.** O diagnóstico vem da legenda
  escrita pelos autores do artigo ou do livro. Nenhum especialista do grupo
  revisou as imagens.
- **Sem identificação de paciente.** Fotos do mesmo paciente podem aparecer em
  arquivos diferentes; por exemplo, painéis da mesma figura têm sufixos `_0`,
  `_1` etc. Ao dividir os dados, agrupe por figura ou fonte.
- **Tamanho das imagens.** Muitas vêm de figuras de livros e artigos, com
  resolução baixa, letras de painel ("A", "b") e tarjas de anonimização.
