Relatório do desafio final - rascunho inicial

O desafio consistiu em executar um modelo de linguagem no Google Colab e criar um chatbot com uma interface simples. O trabalho começou com o modelo stablelm-zephyr-3b, indicado na atividade. Depois, também foram feitos testes com o modelo Qwen2.5-0.5B-Instruct.

Desenvolvimento da solução

1. Primeiro, foi utilizado o notebook ChatBot-V2.ipynb no Google Colab. Nele foram instaladas as bibliotecas necessárias, como Transformers, Accelerate e Gradio. Evidência: Source/ChatBot-V2.ipynb.

2. Em seguida, o tokenizer e o modelo Zephyr 3B foram carregados no notebook. O tokenizer prepara o texto para o modelo, que gera as respostas. Evidência: células de carregamento em Source/ChatBot-V2.ipynb.

3. Foi criada uma classe para receber as perguntas e gerar as respostas. A interface com Gradio permitiu digitar uma pergunta e uma instrução para o chatbot. Evidências: Source/ChatBot-V2.ipynb e Evidencias/Evidencia-stablelm-zephyr-3b/Prompt1.png.

4. O chatbot foi testado com perguntas sobre o significado de LLM e com mudanças nos parâmetros de geração e nas instruções. Algumas respostas do Zephyr interpretaram a sigla de forma incorreta. Evidência: Evidencias/Evidencia-stablelm-zephyr-3b/evidencia.md.

5. Também foram feitos testes no Colab com o Qwen2.5-0.5B-Instruct. Nas respostas registradas, ele identificou LLM como Large Language Model, embora alguns trechos ainda precisem de revisão. Esses testes aparecem nas evidências, mas a versão do notebook salva no repositório ainda contém o código do Zephyr. Evidência: Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/evidencia.md.

Conclusão

O desafio ajudou a praticar o uso do Google Colab, o carregamento de modelos do Hugging Face, a tokenização de texto e a criação de uma interface com Gradio. O principal resultado foi um chatbot funcional e o registro de testes com dois modelos.

A maior dificuldade foi avaliar a qualidade das respostas. O Zephyr apresentou erros na pergunta usada nos testes, e o Qwen respondeu melhor em alguns casos, mas ainda gerou explicações imprecisas ou incompletas. Isso mostrou que a execução do modelo, por si só, não garante uma resposta correta.

Como próximos passos, seria útil salvar uma versão atualizada do notebook com o Qwen, repetir as mesmas perguntas nos dois modelos e comparar as respostas com critérios definidos. Também seria interessante registrar o tempo de resposta e o uso de recursos no Colab.
