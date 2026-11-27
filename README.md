<p align="center"><img src="assets/banner.svg" alt="Legenda Local — inteligência artificial aplicada" width="100%"></p>

# Legenda Local

Desenvolvi este aplicativo experimental para Windows para acompanhar transmissões em idiomas estrangeiros que não oferecem legendas traduzidas. A proposta é combinar transcrição, tradução local e apresentação do texto em português brasileiro em uma janela sobreposta.

| Estado | Validação local | Demonstração |
| --- | --- | --- |
| **Em desenvolvimento** | **166/166 testes aprovados** | Interface real; tradução ao vivo não revalidada |

Auditoria local de 26/11/2026, no ambiente de desenvolvimento existente. Os testes não comprovam a operação ponta a ponta do overlay.

## Motivação

Comecei este projeto por uma necessidade pessoal: acompanhar transmissões ao vivo sem depender da disponibilidade de legendas traduzidas na plataforma. Exploro o aproveitamento da transcrição do Windows e a execução de modelos de tradução no próprio computador.

## Interface

<table>
<tr><td align="center"><img src="assets/screenshots/painel.png" alt="Painel de controle" width="310"><br>Painel de controle</td><td align="center"><img src="assets/screenshots/tradutores.png" alt="Seleção de tradutores" width="310"><br>Seleção de tradutores</td></tr>
</table>

Capturas reais da aplicação. Na validação, verifiquei a abertura do painel, a seleção de tradutores e o acionamento do controle de execução. Ainda não confirmei o carregamento de um modelo para tradução nessa sessão. Não incluí vídeo, áudio ou demonstração de tradução ao vivo.

## Arquitetura

```mermaid
flowchart TD
    A[Áudio no Windows] --> B[Windows Live Captions]
    A -. Rota alternativa .-> C[WASAPI / faster-whisper]
    B --> D[Leitura por UI Automation]
    D --> E[Snapshots de texto e estabilização]
    C -.-> F[Fila de tradução local]
    E --> F
    F --> G[CTranslate2 / SentencePiece]
    G --> H[Composição e overlay]
```

O fluxo acima representa a arquitetura identificada no código, não uma execução integral comprovada nesta sessão. Ainda não demonstrei a rota alternativa de captura e transcrição.

## Decisões de engenharia

- Leitura da transcrição por UI Automation, a partir dos elementos de acessibilidade do Windows.
- Estabilização do crescimento e das revisões do texto, evitando que resultados antigos substituam legendas posteriores.
- Tradução local com CTranslate2 e SentencePiece, em CPU ou CUDA conforme configuração e disponibilidade.
- Caminho híbrido do NLLB PT-BR: beam 1 para resultados provisórios e beam 4 para finais, identificado no código.
- Opção experimental de divisão de frases finais e processamento em lote.
- Painel para seleção de tradutor, idioma, início e parada e acesso ao treinamento opcional.

[Arquitetura detalhada](docs/ARQUITETURA.md) · [Escopo da demonstração](docs/DEMONSTRACAO.md)

## Ajuste de modelo de tradução

<img src="assets/screenshots/treinamento.png" alt="Histórico de treinamento exibido na aplicação" width="420">

O painel registra uma execução anterior concluída de ajuste por LoRA, com 30 mil pares de textos e 7.500 passos registrados. O relatório técnico também identifica merge, conversão CTranslate2 e etapa de avaliação. Esses registros são históricos; não repeti o treinamento nem a avaliação nesta validação. Ainda não confirmei ganhos de qualidade por meio de uma comparação controlada.

O código prevê NLLB, M2M100, Unicamp e uma variante NLLB PT-BR ajustada localmente. O painel capturado apresenta três opções; a existência de suporte no código não comprova a disponibilidade dos respectivos pesos.

[Modelos e licenciamento](docs/MODELOS.md)

## Validação técnica

| Verificação | Resultado |
| --- | --- |
| Testes locais (`pytest -q`) | 166 aprovados em 14,07 s |
| Painel, seleção e aba de treinamento | Observados |
| Tradução ao vivo no overlay | Não revalidada |
| Rota WASAPI / faster-whisper | Identificada no código, não demonstrada |
| CUDA e latência de tradução | Não avaliadas nesta sessão |

A execução dos testes ocorreu no ambiente local já configurado, com AMD Ryzen 5 5500U e gráficos integrados. Algumas suítes dependem de dados e fixtures não incluídos no repositório. Ainda não confirmei a reprodução dessa contagem em uma instalação limpa. O ambiente atual não dispõe da GPU utilizada anteriormente para o desenvolvimento.

[Relatório de testes](docs/TESTES.md)

## Tecnologias

Python 3.12 · Tkinter · pystray · Windows Live Captions · UI Automation · SoundCard/WASAPI · faster-whisper · CTranslate2 · SentencePiece · NLLB · M2M100 · LoRA · pytest

## Estado atual e próximos passos

O projeto permanece experimental. A portabilidade precisa ser aprimorada, alguns caminhos ainda dependem do ambiente original e os modelos devem ser obtidos ou preparados separadamente. A validação ponta a ponta, as medições de latência e a revisão das licenças dos modelos e dados permanecem pendentes.

[Limitações](docs/LIMITACOES.md)

---

**Sobre este repositório:** compartilho a documentação de um projeto pessoal em desenvolvimento. Mantenho o código-fonte, os pesos dos modelos, os datasets, as gravações e as informações privadas fora do showcase. Ainda não disponibilizo o aplicativo comercialmente nem validei seu desempenho em tempo real.

Desenvolvido por [Guilherme Sampaio](https://github.com/gsampaio-dev).
