# Modelos e licenciamento

O código oferece NLLB, M2M100 e Unicamp, além de suporte a um NLLB PT-BR treinado localmente. A captura da interface mostra as opções disponibilizadas, mas não comprova inferência nesta sessão.

O estado local de treinamento registra uma execução NLLB PT-BR concluída, com merge, conversão CTranslate2 e benchmark/quality gate. Isso é evidência documental de trabalho anterior, não um treinamento repetido agora.

O cartão oficial do [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M) indica licença CC BY-NC 4.0 e finalidade de pesquisa. A [página oficial do M2M100 418M](https://huggingface.co/facebook/m2m100_418M) indica MIT. A licença dos artefatos convertidos, da variante ajustada, dos dados de treinamento e do modelo Unicamp precisa de verificação específica antes de redistribuição ou uso comercial.

Não distribuo pesos, datasets ou componentes de terceiros neste pacote. Ainda preciso revisar as licenças do projeto e dos modelos antes de qualquer uso comercial.
