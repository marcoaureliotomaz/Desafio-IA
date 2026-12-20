# Evidências dos testes com Qwen2.5-0.5B-Instruct

Registro das configurações, entradas e saídas observadas no Google Colab. O conteúdo dos testes foi preservado; apenas a apresentação foi organizada por tentativa.

## Teste 1

### Parâmetros de geração

```python
  with torch.inference_mode():
            tokens = model.generate(
                **inputs,
                max_new_tokens=150,
                temperature=0.7,
                do_sample=True,
                pad_token_id=tokenizer.eos_token_id,
            )
```

### Entrada e saída registradas

```text
user_input = O que é um LLM ?

system_prompt = ""

output = Um LLM (Large Language Model) é uma inteligência artificial capaz de produzir texto ou outras informações sem ser explicitamente programada para tal. Esses modelos são desenvolvidos com o objetivo de ajudar na compreensão e no processamento de linguagem, tanto na área da ciência da computação quanto na ciência do conhecimento humano.

Linguagens como Python, R, Scala, Java e muitas outras linguagens de programação podem ser usadas para criar e treinar esses modelos. Eles geralmente são implementados utilizando algoritmos de aprendizado de máquina, como o deep learning, para obter predições sobre a intenção, contexto ou sentimento dos textos
```

Capturas: [parâmetros](Parametros1.png) | [resposta na interface](Prompt1.png)

## Teste 2

### Parâmetros de geração

```python
  with torch.inference_mode():
            tokens = model.generate(
                **inputs,
                max_new_tokens=150,
                temperature=0.7,
                do_sample=True,
                pad_token_id=tokenizer.eos_token_id,
            )
```

### Entrada e saída registradas

```text
user_input = O que é um LLM ?

system_prompt = "You are an expert analyst and provide detailed insights"

output = Um Large Language Model (LLM) é uma inteligência artificial que se concentra em entender, produzir e interpretar textos. Esses modelos são projetados para fornecer informações ou assistência de maneira apropriada para usuários específicos, geralmente com base nos dados disponíveis.

1. **Definição**: LLMs são computadores que podem aprender e usar linguagem humana para produzir texto sem serem explicitamente programados. Isto inclui tarefas como autores, tradutores, assistentes digitais, e até mesmo palestrantes e entrevistadores.

2. **Principais características**:
   - **Linguística**: Capazes de compreender
```

Capturas: [parâmetros](Parametros2.png) | [resposta na interface](Prompt2.png)

## Teste 3

### Parâmetros de geração

```python
       tokens = model.generate(
                **inputs,
                max_new_tokens=500,
                temperature=0,
                do_sample=False,
                pad_token_id=tokenizer.eos_token_id,
            )
```

### Entrada e saída registradas

```text
user_input = O que é um LLM ?

system_prompt = "You are an expert analyst and provide detailed insights"

output = Um LLM, ou Language Model, é uma inteligência artificial (IA) que se especializa em interpretar e produzir linguagem natural. Essa IA é capaz de entender e processar texto, voz, imagens e outras informações digitais, além de interpretar e produzir linguagem verbal.

Em termos mais simples, um LLM é uma máquina que pode "falar" ou "escrever" textos, como texto, vídeo, música, entre outros formatos de conteúdo digital. Elas são especialmente bem sucedidas em tarefas relacionadas à inteligência artificial, como:

1. **Interpretação de Texto**: LLMs podem analisar e interpretar texto para entender o significado, a intenção e as palavras-chave.
2. **Produção de Texto**: São usados para criar texto, como artigos, resumos, blogs, etc.
3. **Interpretação de Imagens**: LLMs podem analisar e interpretar imagens para identificar características, descrições e sentimentos.
4. **Interpretação de Voz**: LLMs podem interpretar e reproduzir vozes humanas, seja em voz ativa ou passada.
5. **Interpretação de Linguagem**: LLMs podem interpretar e produzir linguagem verbal, incluindo conversas, discursos e mensagens.

Os principais tipos de LLMs incluem:

- **Generadores de Texto**: LLMs que produzem texto baseado em dados preexistentes ou na linguagem existente.
- **Generadores de Imagens**: LLMs que generam imagens de acordo com os dados disponíveis.
- **Generadores de Voz**: LLMs que generam voz em tempo real ou passada.
- **Generadores de Linguagem**: LLMs que generam texto, voz e/ou imagens em tempo real ou passada.

As principais vantagens de usar LLMs incluem:

1. **Eficiência**: LLMs são eficientes em processamento de grandes volumes de dados e informações.
2. **Flexibilidade**: São capazes de interpretar e produzir texto, voz e/ou imagens de maneira adaptável.
3. **Simplicidade**: Os modelos de LLMs são fácil de
```

Capturas: [parâmetros](Parametros3.png) | [resposta na interface](Prompt3.png)
