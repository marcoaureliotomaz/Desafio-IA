Relatório do desafio final - rascunho inicial

O desafio consistiu em executar um modelo de linguagem no Google Colab e criar um chatbot com uma interface simples. O trabalho começou com o modelo stablelm-zephyr-3b, indicado na atividade. Depois, também foram feitos testes com o modelo Qwen2.5-0.5B-Instruct.

Desenvolvimento da solução

1. Primeiro, foi utilizado o notebook ChatBot-V2.ipynb no Google Colab. Nele foram instaladas as bibliotecas necessárias, como Transformers, Accelerate e Gradio. Evidência: Source/ChatBot-V2.ipynb.

2. Em seguida, o tokenizer e o modelo Zephyr 3B foram carregados no notebook. O tokenizer prepara o texto para o modelo, que gera as respostas. Evidência: células de carregamento em Source/ChatBot-V2.ipynb.

3. Foi criada uma classe para receber as perguntas e gerar as respostas. A interface com Gradio permitiu digitar uma pergunta e uma instrução para o chatbot. Evidências: Source/ChatBot-V2.ipynb e Evidencias/Evidencia-stablelm-zephyr-3b/Prompt1.png.

4. O chatbot foi testado com perguntas sobre o significado de LLM e com mudanças nos parâmetros de geração e nas instruções. Algumas respostas do Zephyr interpretaram a sigla de forma incorreta. Evidência: Evidencias/Evidencia-stablelm-zephyr-3b/evidencia.md.

5. Também foram feitos testes no Colab com o Qwen2.5-0.5B-Instruct. Nas respostas registradas, ele identificou LLM como Large Language Model, embora alguns trechos ainda precisem de revisão. Os testes aparecem nas evidências. Foi preparado um segundo notebook com o código do Qwen para facilitar a reprodução; ele ainda não tem saídas de execução salvas. Evidências: Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/evidencia.md e Source/ChatBot-Qwen2.5-0.5B-Instruct.ipynb.

Como foram feitos os testes

Os registros mostram cinco testes com o Zephyr e três com o Qwen. A pergunta principal foi “O que é um LLM?”, com mudanças nas instruções e nos parâmetros de geração. No Zephyr, uma resposta interpretou LLM como “Master of Laws”, fora do contexto esperado de inteligência artificial. No primeiro teste com Qwen, a resposta identificou a sigla como “Large Language Model”. As capturas mostram a interface em execução no Google Colab com GPU T4. Evidências: Evidencias/Evidencia-stablelm-zephyr-3b/evidencia.md, Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/evidencia.md e as imagens nas mesmas pastas.

Esta ainda é uma avaliação exploratória. Os prompts e os parâmetros variaram entre as tentativas, e não foram registrados tempos ou consumo de memória. Por isso, os exemplos permitem descrever o comportamento observado, mas ainda não sustentam uma comparação geral de qualidade ou desempenho entre os modelos.

Resumo da pergunta “O que é um LLM?” nos primeiros testes:

Zephyr 3B: instrução vazia, até 500 tokens, do_sample=False. A resposta tratou LLM como “Master of Laws”, fora do sentido esperado no desafio. Evidência: Evidencias/Evidencia-stablelm-zephyr-3b/Prompt1.png.

Qwen 2.5 0.5B Instruct: instrução vazia, até 150 tokens, temperature=0.7, do_sample=True. A resposta identificou LLM como “Large Language Model”, embora a explicação ainda tenha pontos a revisar. Evidência: Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/Prompt1.png.

Como os parâmetros de geração foram diferentes, esse resumo registra apenas o que ocorreu nesses exemplos. Uma comparação controlada exigiria repetir as mesmas perguntas com parâmetros equivalentes.

Conclusão

O desafio ajudou a praticar o uso do Google Colab, o carregamento de modelos do Hugging Face, a tokenização de texto e a criação de uma interface com Gradio. O principal resultado foi um chatbot funcional e o registro de testes com dois modelos.

A maior dificuldade foi avaliar a qualidade das respostas. O Zephyr apresentou erros na pergunta usada nos testes. O Qwen identificou corretamente a sigla nessa pergunta, mas também gerou explicações imprecisas ou incompletas. Isso mostrou que a execução do modelo, por si só, não garante uma resposta correta.

Como próximos passos, seria útil executar e salvar as saídas do notebook do Qwen, repetir as mesmas perguntas nos dois modelos e comparar as respostas com critérios definidos. Também seria interessante registrar o tempo de resposta e o uso de recursos no Colab.
