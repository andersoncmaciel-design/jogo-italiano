# 🏛️ SAPIENZA :: Sabedoria Italiana — Desafio de Italiano

Um jogo educativo interativo desenvolvido em HTML, CSS (Tailwind CSS) e JavaScript puro para aprender italiano através de citações históricas de grandes filósofos, escritores, cientistas e artistas italianos (e pensadores da Roma Antiga).

---

## 📋 Sobre o Projeto

**SAPIENZA** desafia o jogador a reconstruir, na ordem exata, 50 citações célebres da filosofia, arte e literatura italiana a partir de suas traduções em português e de um banco de palavras embaralhadas.

### Principais Funcionalidades
* **50 Citações Clássicas:** Frases originais de autores como Dante Alighieri, Niccolò Machiavelli, Leonardo da Vinci, Galileo Galilei, Giordano Bruno, Umberto Eco, Antonio Gramsci, Giacomo Leopardi, Italo Calvino, Luigi Pirandello, além de pensadores clássicos como Marco Aurélio e Sêneca.
* **Mecânica de Construção de Frases:** Clique nas palavras disponíveis no banco para enviá-las à área de resposta e clique novamente para removê-las ou reorganizá-las.
* **Sistema de Pontuação e Precisão:** Acompanhamento em tempo real do progresso (`1 / 50`), pontuação acumulada (`+100` pontos por acerto) e taxa de precisão percentual.
* **Feedback Imediato:** Validação instantânea com mensagens bilíngues (*Esatto!*, *Errato!*, *Attenzione*), exibição da ordem correta em caso de erro e efeitos comemorativos (`canvas-confetti`) a cada acerto.
* **Títulos de Honra (Ranking Final):** Ao concluir o desafio, o jogador recebe um título honorífico baseado na sua taxa de precisão:
  * **95% ou mais:** *Maestro di Firenze*
  * **80% a 94%:** *Pensatore del Rinascimento*
  * **60% a 79%:** *Studioso di Bologna*
  * **40% a 59%:** *Filosofo della Serenissima*
  * **Abaixo de 40%:** *Discepolo di Sapienza*[cite: 10]

---

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estrutura semântica da aplicação.
* **Tailwind CSS (via CDN):** Estilização responsiva e paleta personalizada (*Venetian Burgundy*, *Terracotta* e *Italian Gold*).
* **JavaScript (ES6+):** Lógica de embaralhamento (*Fisher-Yates*), tokenização de frases, controle de estado e cálculo de métricas.
* **Google Fonts:** Tipografias *Cinzel*, *Playfair Display* e *Raleway*.
* **Font Awesome & Canvas Confetti:** Ícones de interface e animações de celebração[cite: 10].

---

## 🚀 Como Executar

Por ser uma aplicação *single-file* (arquivo único) sem necessidade de servidor ou etapas de compilação:

1. Baixe ou clone este repositório.
2. Abra o arquivo `Sapienza __ Sabedoria Italiana.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).
3. É necessária conexão com a internet apenas para carregar as fontes, ícones e o script do Tailwind CSS via CDN[cite: 10].

---

## 🎮 Como Jogar

1. Leia o nome do autor, o período histórico e a tradução da citação em português.
2. Clique nas palavras no **Banco de Palavras** na ordem correta para formar a frase original em italiano.
3. Caso erre a ordem, clique sobre a palavra na área de resposta para devolvê-la ao banco, ou clique em **Limpar** para reiniciar a frase atual.
4. Clique em **Verifique** para conferir sua resposta.
5. Clique em **Próxima** para avançar até completar as 50 questões e descobrir seu título final[cite: 10].

---

## 👨‍💻 Autor e Apoio

Desenvolvido por **Anderson Carlos Maciel**[cite: 10].

Se este projeto ajudou nos seus estudos, considere apoiar o desenvolvimento:
* **PIX:** `038.870.999-58`[cite: 10]
