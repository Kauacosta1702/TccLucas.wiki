#  Mecânicas e Sistemas de Jogo

** Home** | [ Codigo](Codificação) | [ Fases e Receitas](Fases) | [ Personagens](Personagens) | [ Mecânicas e Sistemas](Mecanicas)

---

##  Controles Básicos

| Tecla / Comando | Ação |
| :--- | :--- |
| `W` `A` `S` `D` ou **Setas** | Movimentação livre do personagem pelo cenário |
| `E` | Interagir com NPCs, entrar em estabelecimentos e sair do modo cozinha |
| `R` | Iniciar / Reiniciar o preparo da receita na bancada |
| `L` | Abrir ou fechar o **Diário de Tito** |
| **Botão Esquerdo do Mouse** | Selecionar ingredientes 3D na bancada durante o minigame de culinária |
| `Espaço` ou `E` (no diálogo) | Acelerar o texto digitado ou avançar para a próxima fala |
| `ESC` | Sair do modo cozinha / Menu |

---

##  Principais Sistemas do Jogo

### 1.  Modo Cozinha (`CozinhaManager`)
O núcleo da jogabilidade. Ao iniciar uma receita, a câmera muda para uma visão superior (*top-down*) da bancada através do **Cinemachine**.
* **Seleção por Raycast:** Quando o jogador clica na tela, um raio invisível detecta o colisor do ingrediente 3D correspondente.
* **Animação Suave:** O ingrediente selecionado faz uma trajetória em arco até a panela/bancada usando interpolação matemática (`Lerp` e `SmoothStep`), acompanhado de um efeito visual de nuvem que realiza a troca de estado do modelo 3D do prato.
* **Tempo Limite:** Cada receita possui um cronômetro regressivo que avalia o desempenho do jogador.

### 2.  Diário de Tito (`DiarioUI` & `DiarioProgresso`)
Funciona como o menu de progresso e enciclopédia cultural do jogo.
* **Cena Aditiva:** Carregado de forma assíncrona (`LoadSceneMode.Additive`) por cima da fase atual sem perder a posição do jogador, pausando o tempo (`Time.timeScale = 0`).
* **Desbloqueio Progressivo:** Conforme Lucas avança pelos países, novas páginas contendo a história do local e a receita aprendida são liberadas automaticamente.

### 3.  Sistema de Diálogos (`DialogueManager`)
* **Arquitetura Modular:** Utiliza `ScriptableObjects` (`DialogueData`) para armazenar falas, nomes e retratos fora do código, permitindo fácil edição pelo Inspector.
* **Efeito Máquina de Escrever:** Corrotinas exibem o texto letra por letra, travando a rotação da câmera e a movimentação do jogador durante a conversa.

### 4.  Minimapa e Indicador de Missão (`MapFollow` & `MiniMissao`)
* Uma câmera ortográfica superior acompanha a posição do jogador em `LateUpdate`.
* O sistema `MiniMissao` converte a distância 3D (eixos X e Z) entre Lucas e o objetivo atual para coordenadas 2D na interface (`RectTransform`), exibindo um ícone guia no minimapa.