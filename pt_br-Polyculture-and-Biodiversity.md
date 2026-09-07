# 🌽 Policultivo e bônus de biodiversidade

No Minecraft vanilla, jogadores criam grandes monoculturas de trigo sem qualquer penalidade. O **Agrarian Reform** introduz a **biodiversidade por policultura**, recompensando a variedade com crescimento mais rápido.

---

## 📊 Infobox de mecânica

| Parameter | Value |
| :--- | :--- |
| **Feature Class** | `net.instantgratification.agrarianreform.util.GrowthHelper` |
| **Aumento de Velocidade** | $+0.10$ (+10% de probabilidade base extra) |
| **Método de Checagem** | Verificação nas 4 direções cardeais (Norte, Sul, Leste, Oeste) |
| **Target Tag** | `minecraft:crops` |
| **GameRule Toggle** | `agrarian_reform:growth_biodiversity_bonus` (Default: `true`) |

---

## 🧪 Como funciona o bônus de policultivo

```
                           [ Wheat ]
                               │
            [ Carrot ] ─── [ Crop ] ─── [ Potato ]
                               │
                          [ Beetroot ]
```

Se **pelo menos um vizinho cardeal** tiver uma **espécie de cultivo diferente** (ex: trigo ao lado de cenoura ou batata), a velocidade básica $S$ aumenta em **+0.10**:

$$S_{\text{effective}} = S_{\text{vanilla}} + 0.10$$

### Padrões Ideais de Plantio em Policultura
* **Linhas Alternadas**: Plantar em fileiras alternadas (Linha 1: Trigo, Linha 2: Cenoura, Linha 3: Batata) garante que **100% das plantações** recebam o bônus de +10%.
* **Padrão Xadrez**: Organizar em grade 2x2 une beleza visual a máxima velocidade de crescimento.

---

## ⚙️ Desativando o bônus de biodiversidade

```bash
/gamerule agrarian_reform:growth_biodiversity_bonus false
```

---

*See also: [[O Continuum (Crescimento offline)|pt_br-The-Continuum-Offline-Persistence]] and [[Registro de plantas e culturas universais|pt_br-Plant-Registry-and-Crop-Types]]*.
