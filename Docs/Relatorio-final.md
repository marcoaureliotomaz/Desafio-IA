# 🤖 Relatório final — Chatbot com modelos de linguagem no Google Colab

**Pós-graduação em Arquitetura de Software e Soluções com Inteligência Artificial**  
**Desafio:** execução de modelos pré-treinados e criação de um chatbot interativo  
**Modelos avaliados:** `stabilityai/stablelm-zephyr-3b` e `Qwen/Qwen2.5-0.5B-Instruct`

> **Síntese:** foi criado um chatbot funcional com interface Gradio no Google Colab. O modelo Zephyr 3B, previsto no enunciado, foi executado e testado em cinco configurações. Também foram registrados três testes com o Qwen 2.5 0.5B Instruct. A experiência demonstrou que executar o modelo é apenas uma parte da solução: as respostas precisam ser examinadas quanto à precisão e à aderência à pergunta.

## 🎯 1. Objetivo e escopo

O [enunciado do desafio](<Atividade modular - Desafio Final - Bootcamp Arquiteto(a) de Soluções IA Expert (1).pdf>) propõe usar o Google Colab para executar um modelo de linguagem disponível no Hugging Face, transformar texto em tokens com `AutoTokenizer` e criar uma interface gráfica para conversar com o modelo. Também sugere experimentar `temperature`, `max_new_tokens`, `do_sample` e a instrução dada ao chatbot.

Para atender a esse objetivo, o projeto utilizou um notebook Python e uma interface feita com Gradio. O Zephyr 3B foi o modelo inicial, conforme a atividade. O Qwen 2.5 0.5B Instruct foi incluído como experimento adicional para observar como outro modelo responderia às mesmas perguntas gerais. O projeto é um **chatbot de perguntas e respostas sem consulta a documentos externos**; não há busca documental ou mecanismo RAG nesta implementação.

## 🧩 2. Desenvolvimento da solução

### 2.1. Preparação no Colab

O trabalho foi organizado em células no [notebook original](../Source/ChatBot-V2.ipynb). A primeira célula de código instala `gradio`, `transformers` e `accelerate`. Essa organização permite executar e conferir cada etapa separadamente no Colab. As [capturas dos testes com Zephyr](../Evidencias/Evidencia-stablelm-zephyr-3b/Prompt1.png) e [Qwen](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/Prompt1.png) mostram a interface em uma sessão do Colab com GPU T4.

### 2.2. Tokenização e carregamento do modelo

O `AutoTokenizer` recebe as mensagens e as converte em tokens, isto é, unidades numéricas que o modelo consegue processar. O `AutoModelForCausalLM` carrega o modelo de linguagem responsável por gerar os próximos tokens da resposta. No notebook do Zephyr, `device_map="auto"` é usado para distribuir o modelo conforme os recursos disponíveis. Essas etapas estão documentadas nas [células de carregamento](../Source/ChatBot-V2.ipynb).

Foi preparado um [segundo notebook para o Qwen](../Source/ChatBot-Qwen2.5-0.5B-Instruct.ipynb), com o identificador do modelo, seu tokenizer e o mesmo tipo de interface. Ele permite reproduzir o fluxo com Qwen, mas está **sem saídas de execução salvas**. Os resultados observados no Colab estão registrados nas [evidências do Qwen](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/evidencia.md).

### 2.3. Geração da resposta e interface

A classe `ChatBot` recebe a pergunta, aplica o formato de conversa aceito pelo tokenizer, chama `model.generate()` e devolve o texto gerado. O Gradio apresenta campos para a pergunta e para uma instrução adicional, além da área de resposta. O percurso da informação é:

**Pergunta e instrução → tokenizer → modelo de linguagem → resposta → interface Gradio.**

A [implementação original](../Source/ChatBot-V2.ipynb) e a [captura da interface](../Evidencias/Evidencia-stablelm-zephyr-3b/Prompt1.png) documentam esse percurso em funcionamento. O histórico é inicializado na classe original, mas não é usado para compor as mensagens; portanto, os testes registrados correspondem a perguntas isoladas, e não a uma conversa com memória.

## 🧪 3. Como os testes foram feitos

Foram registrados **cinco testes com Zephyr** e **três com Qwen**. A pergunta mais utilizada foi “O que é um LLM?”. As tentativas variaram a instrução de comportamento, o limite de tokens e o modo de geração. Cada pasta de evidências guarda os parâmetros, o texto da resposta e as capturas da tela: [Zephyr](../Evidencias/Evidencia-stablelm-zephyr-3b/evidencia.md) e [Qwen](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/evidencia.md).

`max_new_tokens` limita o tamanho da resposta gerada. `do_sample=False` seleciona a continuação mais provável a cada passo; `do_sample=True` permite amostragem. A temperatura influencia essa amostragem e **não altera o resultado quando `do_sample=False`**. Essa distinção importa porque os registros do Zephyr mostram `temperature=1` ou `0` em execuções sem amostragem: nesses casos, a mudança de temperatura não explica diferenças de resposta.

### Resultados com Zephyr 3B

| Teste | Configuração registrada | Resultado observado | Evidências |
| --- | --- | --- | --- |
| 1 | Instrução vazia; 500 tokens; sem amostragem | Interpretou “LLM” como *Master of Laws*, sentido inadequado para o objetivo do desafio. | [Resposta](../Evidencias/Evidencia-stablelm-zephyr-3b/Prompt1.png) · [Parâmetros](../Evidencias/Evidencia-stablelm-zephyr-3b/Parametros1.png) |
| 2 | Instrução para atuar como analista; 500 tokens; sem amostragem | Descreveu “LLM” como uma formação em linguagem, sem identificar *Large Language Model*. | [Resposta](../Evidencias/Evidencia-stablelm-zephyr-3b/Prompt2.png) · [Parâmetros](../Evidencias/Evidencia-stablelm-zephyr-3b/Parametros2.png) |
| 3 | Mesma pergunta e instrução do teste 2; 500 tokens; sem amostragem | Manteve uma interpretação incorreta ligada a estudos linguísticos. | [Resposta](../Evidencias/Evidencia-stablelm-zephyr-3b/Prompt3.png) · [Parâmetros](../Evidencias/Evidencia-stablelm-zephyr-3b/Parametros3.png) |
| 4 | Mesma pergunta; limite reduzido para 100 tokens; sem amostragem | Produziu uma expansão inventada para “LLM” e a resposta terminou no limite de geração. | [Resposta](../Evidencias/Evidencia-stablelm-zephyr-3b/Prompt4.png) · [Parâmetros](../Evidencias/Evidencia-stablelm-zephyr-3b/Parametros4.png) |
| 5 | Pergunta passou a citar inteligência artificial; 500 tokens; amostragem ativada | Mesmo com o contexto explícito, associou a sigla a um título militar inventado. | [Resposta](../Evidencias/Evidencia-stablelm-zephyr-3b/Prompt5.png) · [Parâmetros](../Evidencias/Evidencia-stablelm-zephyr-3b/Parametros5.png) |

Os cinco registros mostram dificuldades do Zephyr **nessa pergunta específica**. A captura do primeiro teste também mostra que a saída incluía a pergunta e marcadores especiais junto da resposta. Isso ocorre porque a implementação original decodifica a sequência completa de tokens, incluindo a entrada, conforme se vê no [notebook](../Source/ChatBot-V2.ipynb) e na [captura](../Evidencias/Evidencia-stablelm-zephyr-3b/Prompt1.png).

### Resultados com Qwen 2.5 0.5B Instruct

| Teste | Configuração registrada | Resultado observado | Evidências |
| --- | --- | --- | --- |
| 1 | Instrução vazia; 150 tokens; amostragem; temperatura 0,7 | Identificou “LLM” como *Large Language Model* e apresentou uma explicação inicial pertinente. | [Resposta](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/Prompt1.png) · [Parâmetros](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/Parametros1.png) |
| 2 | Instrução para atuar como analista; 150 tokens; amostragem; temperatura 0,7 | Manteve a expansão correta da sigla, mas a explicação ficou incompleta no trecho registrado. | [Resposta](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/Prompt2.png) · [Parâmetros](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/Parametros2.png) |
| 3 | Mesma pergunta e instrução do teste 2; 500 tokens; sem amostragem | Definiu LLM como modelo de linguagem, porém misturou afirmações sobre imagens, voz e geração de outros formatos que não descrevem com precisão o chatbot de texto testado. | [Resposta](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/Prompt3.png) · [Parâmetros](../Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/Parametros3.png) |

Nos dois primeiros registros, o Qwen expandiu a sigla como *Large Language Model*; no terceiro, associou LLM a modelos de linguagem sem apresentar a expansão completa. Ainda assim, suas respostas contêm simplificações, trechos incompletos e afirmações amplas. A observação é específica para as perguntas e configurações registradas; ela não é uma medida geral de precisão do modelo.

## 📊 4. Análise dos resultados e limites

O resultado prático mais importante foi a **execução do chatbot com interface utilizável** e o registro das respostas produzidas por dois modelos. As evidências permitem conferir tanto o que foi digitado quanto o que apareceu na interface. Também permitiram identificar erros de conteúdo que passariam despercebidos se a verificação se limitasse à execução do código.

A comparação entre modelos é **exploratória**. Os testes não mantiveram todos os fatores constantes: o Zephyr e o Qwen usaram limites de tokens e modos de geração diferentes. Os notebooks disponíveis também diferem na montagem das mensagens: o original do Zephyr coloca a instrução junto da pergunta, enquanto o notebook preparado para o Qwen a separa como mensagem de sistema. As evidências do Qwen não registram o código completo executado nessa etapa, portanto essa diferença não pode ser atribuída com certeza às execuções já capturadas. Além disso, há poucas perguntas, não foi definida uma rubrica de avaliação antes dos testes e não foram medidos tempo de resposta nem consumo de memória. Assim, os registros sustentam a descrição dos exemplos observados, mas não uma classificação geral de qual modelo é melhor ou mais rápido.

Outra limitação é a **reprodutibilidade parcial** da etapa adicional: o notebook do Qwen está disponível para execução, porém não contém saídas salvas. As capturas e o arquivo de evidências documentam os testes feitos no Colab. Executar esse notebook novamente, salvar as saídas e registrar a configuração do ambiente fortaleceria a entrega.

## 🧭 5. Conclusão

O desafio permitiu aplicar conceitos de processamento de linguagem e arquitetura de soluções com IA em um fluxo completo: instalar dependências, carregar um modelo pré-treinado, transformar mensagens em tokens, gerar respostas e oferecê-las em uma interface. O uso do Colab facilitou a experimentação, enquanto o Gradio tornou os resultados visíveis e simples de testar.

A maior dificuldade foi avaliar a **qualidade da resposta**, não apenas confirmar que o chatbot funcionava. O Zephyr respondeu de forma inadequada à pergunta central nos cinco registros; o Qwen associou a sigla a modelos de linguagem nos três registros, mas apresentou limitações na explicação. Esse contraste reforçou a necessidade de guardar prompts, parâmetros e respostas como evidências e de interpretar os resultados com cuidado.

Como melhoria futura, o próximo passo é executar os dois modelos com **o mesmo conjunto de perguntas e parâmetros equivalentes**, definir critérios de correção e registrar tempo e uso de memória. Também convém salvar as saídas do notebook do Qwen e aperfeiçoar a apresentação das respostas, mantendo apenas o texto gerado. Esses ajustes tornariam a comparação mais reproduzível e útil para decisões sobre a escolha de modelos.
