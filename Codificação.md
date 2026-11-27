# Codificação

** Home** | [ Codigo](Codificação) | [ Fases e Receitas](Fases) | [ Personagens](Personagens) | [ Mecânicas e Sistemas](Mecanicas)

---

##  1. Movimentação e Controles
* **Scripts:** `movimentacao.cs`
* **Como funciona:** O jogador se move livremente pelo cenário usando `W`, `A`, `S`, `D` (ou setas) em relação à direção para onde a câmera está olhando. Usa `CharacterController` para colisões e gravidade manual, além de interpolação suave (`Slerp`) ao girar.
* **Bloqueios:** A movimentação trava automaticamente durante diálogos e no modo cozinha para evitar ações conflitantes.

| Tecla / Comando | Função |
| :--- | :--- |
| `W` `A` `S` `D` / **Setas** | Andar pelo cenário |
| `E` | Falar com NPCs, avançar diálogo e sair da cozinha |
| `R` | Iniciar ou reiniciar o preparo na bancada |
| `L` | Abrir ou fechar o Diário de Tito |
| **Clique Esquerdo** | Selecionar ingredientes 3D na bancada |
| `ESC` | Sair da cozinha / Menu |

---

##  2. Câmeras e Minimapa
* **Scripts:** `MapFollow.cs`, `MiniMissao.cs`, `Billboard.cs` e **Cinemachine**
* **Cinemachine (Câmeras Virtuais):** A `Main Camera` usa o *CinemachineBrain* para alternar entre a câmera do jogador e a câmera da bancada (`cameraBancada.Priority = 20`), fazendo a transição suave até a mesa de receitas.
* **Minimapa (`MapFollow`):** Uma câmera ortográfica posicionada no alto (`altura = 20f`) acompanha o jogador de cima para baixo (`LateUpdate` para não tremer).
* **Radar de Missão (`MiniMissao`):** Calcula a distância entre o jogador e o objetivo no chão (eixos X e Z) e move o ícone na interface (`RectTransform`) apontando a direção certa.
* **Avisos (`Billboard`):** Faz textos flutuantes (como "Aperte E") girarem no eixo horizontal para ficarem sempre de frente para a câmera.

---

##  3. Diálogo e NPCs
* **Scripts:** `DialogueData.cs`, `DialogueManager.cs`, `NPCInteraction.cs`
* **Dados (`DialogueData`):** Arquivo *ScriptableObject* onde são escritas as falas, nomes e retratos fora do código.
* **Caixa de Texto (`DialogueManager`):** Usa o padrão *Singleton* (`DialogueManager.Instance`) e corrotinas para digitar o texto letra por letra (efeito máquina de escrever). Apertar `E` ou `Espaço` completa a frase na hora ou avança para a próxima.
* **Interação (`NPCInteraction`):** Detecta a proximidade do jogador, mostra o aviso "Aperte E" e, se configurado (`abrirCozinhaAposDialogo`), leva o jogador direto para a bancada assim que a conversa termina.

---

##  4. Modo Cozinha (Minigame)
* **Scripts:** `CozinhaManager.cs`, `AnimacaoCozinha.cs`, `Ingrediente.cs`
* **Seleção por Raycast:** Ao clicar com o mouse, a `Main Camera` dispara um raio invisível (`ScreenPointToRay`) para detectar qual ingrediente 3D foi selecionado na bancada.
* **Animação e Troca de Estado:** O ingrediente voa em arco até a panela usando `Lerp` e `SmoothStep`. Uma nuvem de fumaça aparece no meio do caminho para esconder a troca do modelo 3D da panela para a próxima etapa da receita.
* **Regras e Tempo:** Controlado por variáveis de estado (`cozinhando`, `animando`, `terminou`) e um cronômetro regressivo. Ao concluir o prato, salva o próximo país em `ViagemAviao.destino` e chama a cutscene de viagem.

---

##  5. Diário de Tito
* **Scripts:** `DiarioData.cs`, `DiarioProgresso.cs`, `DiarioAtalho.cs`, `DiarioUI.cs`
* **Memória (`DiarioProgresso`):** Classe `static` que guarda qual foi a fase mais avançada alcançada pelo jogador, sobrevivendo às trocas de cena.
* **Abertura em Cena Aditiva (`DiarioAtalho`):** Ao apertar `L`, o jogo pausa (`Time.timeScale = 0`) e carrega a cena do diário por cima da fase atual (`LoadSceneMode.Additive`), sem perder a posição do jogador.
* **Leitura (`DiarioUI`):** Exibe as páginas ilustradas dos países já visitados (evitando spoilers dos próximos) e permite navegar pelas setas. O ícone fica oculto automaticamente durante diálogos e na cozinha.