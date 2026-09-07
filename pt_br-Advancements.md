# 🏆 Progressos e evolução do jogador

O **Agrarian Reform** adota uma filosofia de design limpa e não intrusiva. Ele **não** registra pop-ups de conquistas nem arquivos JSON (`data/agrarian_reform/advancements/`), mantendo o HUD livre de notificações desnecessárias.

---

## 🌾 Interação com progressos padrão de agricultura

Como o Agrarian Reform aprimora a agricultura vanilla usando estados de blocos e tags padrão, todas as conquistas da árvore de **Agricultura** progridem normalmente:

| Conquista vanilla | Condição de ativação | Interação no Agrarian Reform |
| :--- | :--- | :--- |
| **Um lugar para plantar** | Plantar qualquer semente na terra arada. | Funciona normalmente ao semear ou cultivar grama na terra (`seeds_grow_grass`). |
| Uma dieta balanceada | Comer todos os itens comestíveis. | Alimentos colhidos com clique com o botão direito (`right_click_harvest`) contam normalmente. |
| Dedicação séria | Usar uma enxada até quebrar ou obter uma de netherita. | A resiliência do solo e o Passo suave evitam arar a terra repetidamente. |

---

## ⚙️ Verificação técnica com o código-fonte

* **Data Pack Path**: `src/main/resources/data/agrarianreform/`
* **Arquivos JSON de conquistas registrados**: `0` (Nenhum arquivo customizado)
* **Foco de design**: Instant Gratification & Vanilla Outsider Collections (Imersão agrícola)

---

*See also: [[Regras de jogo (GameRules)|pt_br-GameRules]] and [[Policultivo e biodiversidade|pt_br-Polyculture-and-Biodiversity]]*.
