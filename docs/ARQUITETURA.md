# Arquitetura

Rota principal: Legendas ao Vivo do Windows → leitura por UI Automation → snapshots de texto → estabilização e revisão → fila de tradução local → composição e overlay.

A leitura usa os elementos de acessibilidade expostos pelo Windows. O estabilizador trata crescimento e revisão do texto, e o controle de ordem e de resultados obsoletos busca impedir que traduções antigas substituam legendas posteriores. A interface apresenta o resultado em um overlay ajustável.

A rota alternativa usa captura do áudio de saída por SoundCard/WASAPI e transcrição com faster-whisper. O código inclui essa rota, mas ainda não a demonstrei.

O NLLB PT-BR tem caminho de tradução híbrido no código: beam 1 para provisórias e beam 4 para finais. Há uma opção experimental de divisão em sentenças finais com processamento em lote. Ainda não verifiquei o comportamento ao vivo nem o modelo efetivamente carregado.

CTranslate2 suporta execução em CPU e CUDA conforme disponibilidade e configuração do ambiente. Não houve comparação de desempenho ou validação CUDA nesta execução.
