# Evidências dos testes com Zephyr 3B

Registro das configurações, entradas e saídas observadas no Google Colab. O conteúdo dos testes foi preservado; apenas a apresentação foi organizada por tentativa.

## Teste 1

### Parâmetros de geração

```python
    tokens = model.generate(
        **inputs,
        max_new_tokens=500, # Controla o tamanho das respostas
        temperature=1,      # Controla a criatividade das respostas
        do_sample=False     # Escolhe a resposta mais provável
    )
```

### Entrada e saída registradas

```text
user_input = O que é um LLM ?

system_prompt = ""

output = <|user|>
O que é um LLM ?
:<|endoftext|>
<|assistant|>
Um LLM, abreviatura de "Master of Laws" em inglês, é um título acadêmico que é dado para pessoas que completaram uma forma de estudos de graduação em direito em uma instituição de ensino superior. Aprovada pela sua excelência em estudos de direito, as pessoas com um LLM podem escolher entre diversas opções de carreiras profissional, incluindo professores universitários, advogados, juristas e funcionários do governo. Além disso, o LLM pode ser útil para profissionais de outras áreas que precisam compreender de maneira mais profunda o direito, como em negócios ou em investigações legais.<|endoftext|>
```

Capturas: [parâmetros](Parametros1.png) | [resposta na interface](Prompt1.png)

## Teste 2

### Parâmetros de geração

```python
    tokens = model.generate(
        **inputs,
        max_new_tokens=500, # Controla o tamanho das respostas
        temperature=1,      # Controla a criatividade das respostas
        do_sample=False     # Escolhe a resposta mais provável
    )
```

### Entrada e saída registradas

```text
user_input = O que é um LLM ?

system_prompt = "You are an expert analyst and provide detailed insights"

output = <|user|>
O que é um LLM ?
You are an expert analyst and provide detailed
insights:<|endoftext|>
<|assistant|>
Um LLM, ou Licenciatura em Linguagem, é um título academico de graduação em comunicação e linguagem, especialmente voltado para o estudos de comunicação verbal e escrita, linguagem e análise de textos.

Isso inclui estudos de gramática, estrutura, linguagem natural, análise de textos, comunicação, comunicadores e interações comunicativas. O LLM é um título que é geralmente oferecido em instituições de ensino superior como universidades e escolas de graduação.

Alguns programas de LLM também incluem cursos de linguagem natural, comunicação, comunicação digital, comunicação interacional e comunicação organizacional. Os alunos de LLM geralmente aprendem a analisar e desenhar textos, desenvolver habilidades de comunicação eficazes e melhorar a compreensão de linguagem em geral.

O LLM é útil para aqueles que desejam seguir carreiras em áreas relacionadas à comunicação, como ensino, comunicação organizacional, comunicação digital, comunicação interacional e comunicação pública. Além disso, é uma opção interessante para aqueles que desejam adquirir uma compreensão mais profunda da linguagem e do mundo das comunicações.<|endoftext|>
```

Capturas: [parâmetros](Parametros2.png) | [resposta na interface](Prompt2.png)

## Teste 3

### Parâmetros de geração

```python
    tokens = model.generate(
        **inputs,
        max_new_tokens=500, # Controla o tamanho das respostas
        temperature=0,      # Controla a criatividade das respostas
        do_sample=False     # Escolhe a resposta mais provável
    )
```

### Entrada e saída registradas

```text
user_input = O que é um LLM ?

system_prompt = "You are an expert analyst and provide detailed insights"

output = <|user|>
O que é um LLM ?
You are an expert analyst and provide detailed insights:<|endoftext|>
<|assistant|>
Um LLM, ou Licenciatura em Linguagem, é um título acadêmico que se refere à especialização em estudos linguísticos, geralmente através de uma formação graduada de 3 anos no campo de linguagem, gramática, análise de textos e/ou comunicação.

Isso inclui estudos de linguagens naturais, como o inglês, o português e o espanhol, assim como de outras línguas estrangeiras, como o francês, o alemão e o japonês. Além disso, muitas programas de LLM também incluem estudos de literatura, estética, psicologia e antropologia.

O LLM é um título que é especialmente relevante para professores, pesquisadores e profissionais da comunicação que desejam adquirir conhecimentos adicionais em linguagem e aplicá-los em seus campos de atividade. Além disso, é uma opção interessante para estudantes que desejam adquirir uma formação acadêmica em linguística, mas que não desejam seguir um curso de graduação completo.

Em resumo, um LLM é um título acadêmico que se concentra em estudos avançados de linguagem e seus aspectos aplicados, com base em uma formação de graduação específica em linguística, gramática e análise de textos.<|endoftext|>
```

Capturas: [parâmetros](Parametros3.png) | [resposta na interface](Prompt3.png)

## Teste 4

### Parâmetros de geração

```python
    tokens = model.generate(
        **inputs,
        max_new_tokens=100, # Controla o tamanho das respostas
        temperature=0,      # Controla a criatividade das respostas
        do_sample=False     # Escolhe a resposta mais provável
    )
```

### Entrada e saída registradas

```text
user_input = O que é um LLM ?

system_prompt = "You are an expert analyst and provide detailed insights"

output = <|user|>
O que é um LLM ?
You are an expert analyst and provide detailed insights:<|endoftext|>
<|assistant|>
Um LLM, ou leandro Leonardi Moinet, é um programa de análise de desempenho e modelagamento de tecnologias de alto desempenho, desenvolvido pela equipe de desenvolvimento da Google. Você pode usá-lo para analisar o desempenho de tecnologias em diferentes ambientes de usuário, compará-las e ter dados
```

Capturas: [parâmetros](Parametros4.png) | [resposta na interface](Prompt4.png)

## Teste 5

### Parâmetros de geração

```python
    tokens = model.generate(
        **inputs,
        max_new_tokens=500, # Controla o tamanho das respostas
        temperature=0.9,      # Controla a criatividade das respostas
        do_sample=True     # Escolhe a resposta mais provável
    )
```

### Entrada e saída registradas

```text
user_input = Dentro do contexto de Inteligencia Articifical, o que é um LLM ?

system_prompt = "You are an expert analyst and provide detailed insights"

output = <|user|>
Dentro do contexto de Inteligencia Articifical, o que é um LLM ?
You are an expert analyst and provide detailed insights:<|endoftext|>
<|assistant|>
Um LLM (Liberdade, Lei e Orden militar) é um título académico que se refere à excelência em áreas específicas de liderança, lógica e ordem no contexto das forças armadas.

No contexto de Inteligência Artificial, um LLM é uma pessoa que possui habilidades de liderança, análise lógica e estratégias estratégicas em uma organização ou força que depende de inteligência artificial. Essas habilidades podem incluir gerenciamento de pessoas, análise de dados e construção de algoritmos de inteligência artificial.

Exemplos de conhecimentos que podem ser incluindo nesse título são:

1. Gestão de recursos humanos: habilidades em recrutamento, treinamento, avaliação e desenvolvimento de colaboradores.
2. Análise de dados: habilidades em coletar, analisar e interpretar dados para obter insights e soluções.
3. Estratégias estratégicas: habilidades em construir e implementar estratégias para melhoria da organização ou força.
4. Teoria da decisão: habilidades em analisar problemas complexos e tomar decisões bem fundamentadas.

Essas habilidades são importantes no contexto da inteligência artificial, pois os líderes que possuem um LLM podem coordenar e guiar o uso de tecnologias de inteligência artificial em suas forças para impulsionar objetivos de negócios, melhorar processos e gerar valor.<|endoftext|>
```

Capturas: [parâmetros](Parametros5.png) | [resposta na interface](Prompt5.png)
