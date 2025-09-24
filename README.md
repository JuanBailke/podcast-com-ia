# Podcast com IA: Super Saiyajin JVM

## 📖 Sobre o Projeto

Este projeto é parte da conclusão do bootcamp **Universia - Fundamentos de IA Generativa**, oferecido pela [Digital Innovation One (DIO)](https://web.dio.me/track/universia-fundamentos-de-ia-generativa).

O objetivo foi utilizar uma Inteligência Artificial Generativa, neste caso o Gemini do Google, como uma ferramenta criativa e de roteirização para desenvolver um podcast de tecnologia do zero. O processo envolveu desde a criação do nome e conceito até a geração e refino do roteiro final.

---

## 🛠️ Tecnologias Utilizadas

* **IA Generativa:** [Google Gemini](https://gemini.google.com/) para brainstorming, criação de nomes e roteirização.
* **Conversão de Texto em Fala (TTS):** [Luvvoice](https://luvvoice.com/br) para transformar o roteiro final em um arquivo de áudio.

---

## ⚙️ Processo de Desenvolvimento (Prompts e Resultados)

A seguir, estão detalhados os prompts enviados à IA e os resultados que ela gerou em cada etapa do processo.

### 1. Criação do Nome e Conceito

O primeiro passo foi definir a identidade do podcast.

> **Prompt 1:** "Você é um roteirista de podcast e vamos criar um podcast de tecnologia focado em java, suas curiosidades, atualizações e tecnologias específicas. Me dê 5 sugestões de nomes para esse podcast, com título e subtítulo. Coloque referências ou trocadilhos com nomes de jogos ou animes"

🤖 **Resultado:** A IA gerou 5 sugestões criativas, incluindo:
1.  **Código de Troca Equivalente** (Fullmetal Alchemist)
2.  **Attack on Runtime** (Attack on Titan)
3.  **The Legend of Java: A Link to the Code** (The Legend of Zelda)
4.  **Java Hadouken** (Street Fighter)
5.  **Super Saiyajin JVM** (Dragon Ball)

O nome escolhido para o projeto foi **"Super Saiyajin JVM - Elevando o poder do seu código a mais de oito mil!"**.

### 2. Geração do Roteiro

Com o nome definido, o próximo passo foi criar o roteiro do episódio piloto, com regras claras para a IA.

> **Prompt 2:** "Você é um roteirista de podcast, e vamos criar um roteiro de um podcast de tecnologia, focado em java cujo o nome é "Super Saiyajin JVM..." e tem foco nas atualizações do java, com o público alvo de iniciantes em programação. o formato do roteiro deve ser [INTRODUÇÃO], [CURIOSIDADE 1], [CURIOSIDADE 2], [FINALIZAÇÃO]. Regras: [detalhes sobre a introdução, curiosidades sobre Java 25 e o método main, finalização específica, linguagem fácil, apresentador Juan, até 3 minutos]"

🤖 **Resultado:** A IA entregou um roteiro completo, seguindo perfeitamente a estrutura e todas as regras solicitadas. O texto foi criado no formato ideal para uma locução humana, incluindo sugestões de efeitos sonoros (SFX) para a produção.

### 3. Refinamento para Leitura de IA

Como o objetivo era usar uma ferramenta de Texto-para-Fala, foi necessário um último ajuste no roteiro.

> **Prompt 3:** "Ok, faça algumas mudanças no texto, ele será lido por uma IA, retire as sinalizações de sonoplastia e atualize para uma melhor leitura"

🤖 **Resultado:** A IA reescreveu o roteiro, removendo todas as marcações de sonoplastia e ajustando a pontuação e o fluxo das frases. O resultado foi um texto mais limpo e direto, otimizado para ser lido de forma clara e natural por um sintetizador de voz.

---

## 🎙️ Geração do Áudio

O roteiro final, refinado pela IA na terceira etapa, foi utilizado para gerar o áudio do podcast.

O texto foi inserido na plataforma **Luvvoice** ([https://luvvoice.com/br](https://luvvoice.com/br)) para ser convertido em fala.

O resultado final pode ser ouvido no arquivo `leitura.mp3`, localizado na raíz deste projeto.