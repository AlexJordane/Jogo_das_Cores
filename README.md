# Jogo das Cores

Aplicação educacional interativa desenvolvida em **Python/Streamlit** (com página inicial em **HTML** publicada no GitHub Pages) para o estudo de **raciocínio lógico**, **paridade**, **aritmética modular ($\mathbb{Z}_2$)** e **sistemas lineares**.

O jogo desafia o participante a transformar todos os quadrados de um tabuleiro $3 \times 3$ — inicialmente sorteado entre azul (🟦) e vermelho (🟥) — em **vermelho** (🟥), investigando os padrões de inversão de cor associados a cada posição do tabuleiro no menor número possível de jogadas.

## Links de Acesso

- **Página do Projeto (GitHub Pages):** https://alexjordane.github.io/Jogo_das_Cores/
- **Aplicação Online (Streamlit):** https://jogodascores.streamlit.app/
- **Repositório no GitHub:** https://github.com/AlexJordane/Jogo_das_Cores/

---

## Regras e Fundamento Matemático

### 1. Regras do Tabuleiro $3 \times 3$

Cada célula do tabuleiro assume uma de duas cores: **azul** (`0`, 🟦) ou **vermelho** (`1`, 🟥). Ao clicar em um quadrado, o padrão de inversão de cores depende da posição clicada:

- **Cantos** — `(0,0)`, `(0,2)`, `(2,0)` e `(2,2)`: inverte a cor do próprio quadrado e de seus **dois vizinhos ortogonais**, formando um **"L"** (3 células).
- **Meios das bordas** — `(0,1)`, `(1,0)`, `(1,2)` e `(2,1)`: inverte a cor de **toda a linha ou coluna da borda** à qual o quadrado pertence (3 células).
- **Centro** — `(1,1)`: inverte a cor do próprio quadrado e de seus **quatro vizinhos ortogonais**, formando uma **cruz** (5 células).

O objetivo é deixar todas as **9 células vermelhas**.

### 2. Modelagem em $\mathbb{Z}_2$ e Propriedades Algébricas

Associando `0` à cor azul e `1` à cor vermelha, inverter a cor de uma célula corresponde à adição de $1$ em **$\mathbb{Z}_2$** (aritmética módulo $2$):

$$c \mapsto (c + 1) \pmod 2$$

Dessa modelagem decorrem propriedades estruturais importantes para a investigação matemática em sala de aula:

- **Comutatividade:** a ordem dos cliques não altera o estado final do tabuleiro.
- **Cancelamento por paridade:** clicar duas vezes no mesmo quadrado anula o efeito ($1 + 1 \equiv 0 \pmod 2$); logo, basta considerar se cada casa é clicada $0$ ou $1$ vez (toda solução mínima exige no máximo **9 jogadas**).
- **Sistema linear sobre $\mathbb{Z}_2$:** se $\mathbf{s}_0 \in \mathbb{Z}_2^9$ representa o tabuleiro inicial e $\mathbf{1} \in \mathbb{Z}_2^9$ o tabuleiro todo vermelho, encontrar uma sequência vencedora equivale a resolver:
  $$M\mathbf{x} \equiv \mathbf{1} - \mathbf{s}_0 \pmod 2$$
  onde cada coluna de $M_{9\times 9}$ descreve o padrão de inversão de uma posição.
- **Existência e unicidade da solução:** como a matriz $M$ é inversível em $\mathbb{Z}_2$ ($\det(M) \equiv 1 \pmod 2$), **qualquer uma das $2^9 = 512$ configurações iniciais possui solução única** (desconsiderando a ordem e cliques repetidos). Em particular, somente o clique central altera a célula `(1,1)`.

---

## Arquivos e Ferramentas do Repositório

### 1. Página Inicial (`index.html`)
Portal de entrada publicado no GitHub Pages que apresenta o desafio, explica as regras do tabuleiro com o apoio do diagrama visual (`regras_jogo.png`) e direciona diretamente para o jogo hospedado no Streamlit Cloud.

### 2. Aplicação Interativa em Streamlit (`jogo2.0_st.py`)
Aplicação web interativa que implementa o Jogo das Cores em um tabuleiro $3 \times 3$:
- Gera automaticamente um tabuleiro inicial aleatório composto por quadrados azuis (🟦) e vermelhos (🟥).
- Contabiliza em tempo real o número de jogadas realizadas (`st.metric`) e quantos quadrados vermelhos já foram conquistados.
- Exibe barra lateral com objetivo, regras detalhadas, diagrama ilustrativo (`regras_jogo.png`) e orientações.
- Inclui botão **Reiniciar Partida** para sortear um novo tabuleiro a qualquer momento e comemoração automática (`st.balloons()`) ao completar os 9 quadrados vermelhos.

**Como executar:**
```bash
streamlit run jogo2.0_st.py
```

### 3. Diagrama Ilustrativo das Regras (`regras_jogo.png`)
Imagem esquemática utilizada tanto na barra lateral da aplicação Streamlit quanto na página inicial (`index.html`), ilustrando os 9 padrões de inversão de cor no tabuleiro $3 \times 3$.

### Pré-requisito para execução local
Para rodar a aplicação Streamlit localmente, é necessário ter Python, Streamlit e Pillow instalados:
```bash
pip install streamlit pillow
```

---

## Autoria

Elaborado por **Alex Jordane**, em colaboração com Inteligência Artificial (Gemini).
