# Arquitetura

Rota principal: Legendas ao Vivo do Windows → leitura por UI Automation → snapshots de texto → estabilização e revisão → fila de tradução local → composição e overlay.

A leitura usa os elementos de acessibilidade expostos pelo Windows. O estabilizador trata crescimento e revisão do texto, e o controle de ordem e de resultados obsoletos busca impedir que traduções antigas substituam legendas posteriores. A interface apresenta o resultado em um overlay ajustável.

A rota alternativa usa captura do áudio de saída por SoundCard/WASAPI e transcrição com faster-whisper. A existência dessa rota foi identificada no código; ela não foi demonstrada nesta sessão.

O NLLB PT-BR tem caminho de tradução híbrido no código: beam 1 para provisórias e beam 4 para finais. Há uma opção experimental de divisão em sentenças finais com processamento em lote. O comportamento ao vivo e o modelo efetivamente carregado não foram verificados nesta sessão.

CTranslate2 suporta execução em CPU e CUDA conforme disponibilidade e configuração do ambiente. Não houve comparação de desempenho ou validação CUDA nesta execução.
