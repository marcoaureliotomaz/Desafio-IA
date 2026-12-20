# Desafio Final do Módulo de IA

Este repositório reúne o trabalho desenvolvido para o **Desafio Final do Módulo de Inteligência Artificial** da pós-graduação em **Arquitetura de Software e Soluções com Inteligência Artificial**, da **XP Educação**.

O projeto consiste em um chatbot executado no Google Colab, com modelos de linguagem disponíveis no Hugging Face e interface criada com Gradio. Foram registrados testes com o Zephyr 3B e o Qwen 2.5 0.5B Instruct.

**Pergunta → tokenização → modelo de linguagem → resposta na interface Gradio.**

## Relatório

O desenvolvimento, os testes, os resultados e as conclusões estão no **[relatório final](Docs/Relatorio-final.md)**.

## Como executar no Google Colab

1. Abra o notebook do modelo que deseja testar: [Zephyr 3B](https://colab.research.google.com/github/marcoaureliotomaz/Desafio-IA/blob/main/Source/ChatBot-V2.ipynb) ou [Qwen 2.5 0.5B Instruct](https://colab.research.google.com/github/marcoaureliotomaz/Desafio-IA/blob/main/Source/ChatBot-Qwen2.5-0.5B-Instruct.ipynb).
2. Em **Ambiente de execução → Alterar tipo de ambiente de execução**, selecione uma GPU, se disponível.
3. Escolha **Executar tudo** e aguarde o carregamento do modelo. A interface Gradio aparece após a última célula.
4. Digite uma pergunta e, opcionalmente, uma instrução para orientar a resposta.

Os parâmetros de geração, como `max_new_tokens`, `do_sample` e `temperature`, ficam na chamada a `model.generate()` em cada notebook. A temperatura só influencia a geração quando `do_sample=True`.

## Arquivos principais

- [Notebook original com Zephyr 3B](Source/ChatBot-V2.ipynb)
- [Notebook preparado para Qwen 2.5 0.5B Instruct](Source/ChatBot-Qwen2.5-0.5B-Instruct.ipynb)
- [Evidências dos testes com Zephyr](Evidencias/Evidencia-stablelm-zephyr-3b/evidencia.md)
- [Evidências dos testes com Qwen](Evidencias/Evidencia-Qwen2.5-0.5B-Instruct/evidencia.md)

## Resultados e limites

As evidências registram cinco testes com Zephyr e três com Qwen, incluindo parâmetros, perguntas, respostas e capturas do Colab. A análise está no [relatório final](Docs/Relatorio-final.md). A comparação é exploratória: as configurações variaram entre os testes, e não foram medidos tempo de resposta nem consumo de memória. O notebook preparado para Qwen ainda não contém saídas de execução salvas.
